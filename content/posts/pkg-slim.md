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

<div class="ps-chart" role="figure" aria-label="PostgreSQL 18 uncompressed image breakdown before and after pkg-slim">
  <div class="ps-bar-group">
    <div class="ps-bar-header">
      <strong>Before pkg-slim</strong>
      <span>2.63 GB uncompressed (703 MB download)</span>
    </div>
    <div class="ps-bar-track">
      <div class="ps-seg ps-seg-kept" style="width: 23.3%" title="Kept at runtime: 586 MB">23%</div>
      <div class="ps-seg ps-seg-dev" style="width: 43.3%" title="dev tier stripped: 1.09 GB">dev 43%</div>
      <div class="ps-seg ps-seg-tc" style="width: 30.2%" title="toolchain tier stripped: 762 MB">toolchain 30%</div>
      <div class="ps-seg ps-seg-docs" style="width: 3.2%" title="docs tier stripped: 82 MB"></div>
    </div>
  </div>
  <div class="ps-bar-group">
    <div class="ps-bar-header">
      <strong>After pkg-slim</strong>
      <span>586 MB uncompressed (185 MB download)</span>
    </div>
    <div class="ps-bar-track ps-bar-track-after">
      <div class="ps-seg ps-seg-kept" style="width: 23.3%">586 MB</div>
      <div class="ps-seg ps-seg-saved">-77.7% removed at pkg extraction time</div>
    </div>
  </div>
  <div class="ps-legend">
    <div class="ps-row">
      <span class="ps-dot ps-seg-kept"></span>
      <span class="ps-tier">Kept</span>
      <span class="ps-size">586 MB</span>
      <span class="ps-desc">FreeBSD base, Postgres, ICU, and <code>libLLVM.so.19.1</code> (118 MB) for runtime JIT</span>
    </div>
    <div class="ps-row">
      <span class="ps-dot ps-seg-dev"></span>
      <span class="ps-tier">dev tier</span>
      <span class="ps-size">1,090 MB</span>
      <span class="ps-desc">946 MB static <code>.a</code> archives, 130 MB Python <code>test/</code> and <code>idlelib</code>, 14 MB headers and <code>pkgconfig</code></span>
    </div>
    <div class="ps-row">
      <span class="ps-dot ps-seg-tc"></span>
      <span class="ps-tier">toolchain tier</span>
      <span class="ps-size">762 MB</span>
      <span class="ps-desc">412 MB <code>clang</code>/<code>lld</code>/<code>opt</code> binaries, 350 MB <code>libclang</code>/MLIR/LLDB and LLVM headers</span>
    </div>
    <div class="ps-row">
      <span class="ps-dot ps-seg-docs"></span>
      <span class="ps-tier">docs tier</span>
      <span class="ps-size">82 MB</span>
      <span class="ps-desc"><code>share/doc</code>, man pages, info pages, and examples</span>
    </div>
  </div>
</div>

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
