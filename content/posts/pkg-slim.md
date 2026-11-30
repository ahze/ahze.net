---
title: "Shrinking FreeBSD Containers With pkg-slim"
date: 2026-11-30T06:40:00-05:00
draft: false
tags: ["freebsd", "daemonless", "containers", "pkg", "pkg-slim", "podman"]
categories: ["Daemonless"]
summary: "How a freebsd-pkgbase thread about a pkg plugin turned into pkg-slim, cutting up to 74% off FreeBSD container downloads using pkg's native FILES_IGNORE_GLOB."
---

A couple of weeks ago I saw [mozgan's thread on freebsd-pkgbase](https://mail-archive.freebsd.org/cgi/getmsg.cgi?fetch=0+0+archive/2026/freebsd-pkgbase/20261116.freebsd-pkgbase) about `pkg-be`, a pkg plugin that snapshots a ZFS boot environment before upgrades. It finally got me off my butt to fix something I had been putting off in [Daemonless](https://daemonless.io): our FreeBSD container images were huge, and the only cleanup we had was a pile of `rm -rf` lines scattered across Containerfiles.

Post-install `rm -rf` is a bad habit. Delete headers or docs after installing packages and `pkg check -s` immediately complains about missing files. Run `pkg upgrade` later and everything comes right back. Worse, most of the weight sits inside compiler packages that the app still depends on at runtime.

## Where the Size Actually Comes From

The `postgres` binary itself is 9.4 MB. Yet installing `postgresql18-server` on top of a 195 MB FreeBSD base image produced a **2.63 GB** container (703 MB compressed download).

FreeBSD binary packages are built with general-purpose default options. Because Postgres enables LLVM JIT, `pkg` pulls in the entire `llvm19` package, even though Postgres only links one shared library (`libLLVM.so.19.1`) at runtime:

```mermaid
flowchart TD
    pg["postgresql18-server (25 MB)"] --> llvm["llvm19 (1.7 GB total)"]
    llvm --> keep["libLLVM.so.19.1 (118 MB)<br/>Kept for runtime JIT"]
    llvm --> bin["clang / lld / opt binaries (412 MB)<br/>Stripped"]
    llvm --> libs["static .a + libclang / MLIR / LLDB (1.05 GB)<br/>Stripped"]
    llvm --> hdr["headers & docs (186 MB)<br/>Stripped"]
    llvm --> py["python312 (178 MB)"]
    py --> pytest["stdlib test/ & idlelib (130 MB)<br/>Stripped"]
    llvm --> perl["perl5 (57 MB)"]

    style pg fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    style llvm fill:#f1f5f9,stroke:#64748b,color:#0f172a,stroke-width:1.5px
    style py fill:#f1f5f9,stroke:#64748b,color:#0f172a,stroke-width:1.5px
    style perl fill:#f1f5f9,stroke:#64748b,color:#0f172a,stroke-width:1.5px
    style keep fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px
    style bin fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:1.5px,stroke-dasharray: 4 3
    style libs fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:1.5px,stroke-dasharray: 4 3
    style hdr fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:1.5px,stroke-dasharray: 4 3
    style pytest fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:1.5px,stroke-dasharray: 4 3
```

The same fan-out hits media and web apps: `ffmpeg` and `libvips` pull in `mesa-libs` and `llvm19`, plus `openblas`, `gcc14`, and GNU `binutils`. That single dependency chain is why ONLYOFFICE started as a 2.8 GB download and Emby was 2.2 GB.

## Why I Stopped Writing a pkg Plugin

With the `pkg-be` thread fresh in my head, I started scoping a C pkg plugin to filter files during extraction. Halfway through sketching the hooks, I stopped.

pkg already does this. Setting `FILES_IGNORE_GLOB` in `pkg.conf` tells pkg to skip matching paths at extraction time. Because pkg knows those files were intentionally excluded, `pkg check -s -a` stays clean, the files never land in an OCI layer, and the rules survive future upgrades. Even better, `pkg.conf` is UCL and merges drop-in files natively:

```ucl
AUTOCLEAN = true;
.include(try=true, glob=true, duplicate=merge) "/usr/local/etc/pkg/daemonless-slim.d/*.conf"
```

Writing a C plugin meant coupling to libpkg's ABI and building binaries for every FreeBSD release and architecture. A small POSIX shell wrapper around UCL drop-ins did the exact same job with none of that overhead.

## Meet pkg-slim

[pkg-slim](https://github.com/daemonless/pkg-slim) is a small package baked into [base-core](https://github.com/daemonless/base-core). It ships three tier templates under `/usr/local/etc/pkg/daemonless-slim.available/`:

- **docs** (`10-docs.conf`): `/usr/local/share/doc`, man pages, examples, and info pages.
- **dev** (`20-dev.conf`): `/usr/local/include`, pkgconfig files, static `.a` archives, Python's `test/`, `idlelib/`, and `turtledemo/`, `gir-1.0`, and OpenJDK dev files (`jmods`, `src.zip`, `ct.sym`, `demo`, `include`).
- **toolchain** (`30-toolchain.conf`): LLVM/Clang, GCC (including `libgccjit`), and GNU binutils (`ld`, `as`, `objdump`, `libopcodes`, `libbfd`), while keeping runtime shared libraries like `libLLVM*.so*` and `/usr/local/lib/gcc*/lib*.so*`.

`base-core` enables only the docs tier by default so multi-stage builder stages keep their compilers and headers intact. Runtime images opt into all three tiers with one line:

```dockerfile
RUN pkg-slim enable && \
    pkg update && \
    pkg install -y ${PACKAGES} && \
    pkg clean -ay && \
    rm -rf /var/cache/pkg/* /var/db/pkg/repos/*
```

For app-specific weight that does not belong in a generic tier, `--ignore` and `--ignore-dir` write rules into a managed `90-local.conf`. In ONLYOFFICE, skipping the in-app HTML help files alone saved 566 MB:

```dockerfile
RUN pkg-slim enable \
        --ignore '/usr/local/www/onlyoffice/documentserver/web-apps/apps/*/main/resources/help/*' && \
    pkg update && \
    pkg install -y ${PACKAGES}
```

If a downstream image builds `FROM` a slimmed image (like `cnpg-postgres` or `immich-postgres` compiling extensions from source), getting headers back is two lines:

```dockerfile
RUN pkg-slim disable && \
    pkg update && \
    pkg install -fy postgresql17-client postgresql17-server gettext-runtime icu llvm19
```

The `-f` matters: pkg already considers those packages installed, so `-fy` tells it to re-extract the skipped headers and static libraries.

## The Results

Postgres 18 was the first canary. With pgvector and forced LLVM JIT (`jit_above_cost = 0`) passing, `pkg check -s -a` clean, and a full `/usr/local` ELF `ldd` scan showing zero missing libraries:

- **Compressed download:** 703 MB -> **185 MB** (-73.7%)
- **Uncompressed image:** 2.63 GB -> **586 MB** (-77.7%)
- **On ZFS (`du -sh /`):** 1.1 GB -> **282 MB** (-74%)

**Before (703 MB download, 2.63 GB uncompressed):**

![Install PostgreSQL in fjord showing 703 MB download before pkg-slim](/images/pkg-slim-postgres-before.png)

**After pkg-slim (185 MB download, 586 MB uncompressed):**

![Install PostgreSQL in fjord showing 185 MB download after pkg-slim](/images/pkg-slim-postgres-after.png)

Across the first 20 images pushed to GHCR, pkg-slim cut **7.63 GB** of compressed downloads (exact `amd64` layer sums via `skopeo inspect --raw`):

| Image | Before | After | Saved |
| :--- | ---: | ---: | ---: |
| onlyoffice | 2,800 MB | **1,254 MB** | -1,546 MB (-55.2%) |
| nocodb | 1,756 MB | **905 MB** | -850 MB (-48.4%) |
| dispatcharr | 1,382 MB | **541 MB** | -841 MB (-60.8%) |
| readmeabook | 1,401 MB | **613 MB** | -789 MB (-56.3%) |
| qbittorrent | 945 MB | **340 MB** | -605 MB (-64.1%) |
| postgres | 703 MB | **185 MB** | -518 MB (-73.7%) |
| ffmpeg | 649 MB | **287 MB** | -362 MB (-55.7%) |
| grimmory | 880 MB | **519 MB** | -361 MB (-41.0%) |
| bazarr | 658 MB | **298 MB** | -360 MB (-54.7%) |
| audiobookshelf | 652 MB | **297 MB** | -355 MB (-54.4%) |
| smokeping | 283 MB | **167 MB** | -116 MB (-40.9%) |
| sabnzbd | 190 MB | **130 MB** | -60 MB (-31.7%) |

Downstream `cnpg-postgres` picked up the reduction automatically on rebuild and dropped to a 187 MB download.

## What's Next

Our image audit tool (`dbuild analyze`) now reads active pkg-slim drop-ins and measures actual on-disk compiler payloads instead of flagging `libLLVM.so` as bloat. Next up is rolling pkg-slim across the rest of the fleet and cleaning up per-image layer duplication (like `COPY` followed by `chown -R` doubling `node_modules`) that became obvious once the compiler fat was gone.

If you build FreeBSD containers or jails and want to take a look, the whole thing is a couple hundred lines of POSIX `sh` and UCL at [github.com/daemonless/pkg-slim](https://github.com/daemonless/pkg-slim).
