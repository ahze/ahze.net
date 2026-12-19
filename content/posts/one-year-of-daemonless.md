---
title: "One Year of Daemonless"
date: 2026-12-19T17:00:00-05:00
draft: false
tags: ["freebsd", "daemonless", "containers", "podman", "appjail", "fjord", "sylve", "freecore"]
categories: ["Daemonless"]
summary: "A look back at the first year of Daemonless, from a Christmas Eve push of FreeBSD *arr containers to 173 images and stacks."
---

On December 24, 2025, at 4:44 PM EST, I pushed the first container repo (`daemonless/base`) to GitHub. Eight minutes later `radarr`, `sonarr`, `prowlarr`, `lidarr`, and a handful of other apps followed it up. The goal was small: run the containers I actually use in my homelab natively on FreeBSD with Podman, without spinning up a Linux VM.

Five days shy of a year later, the project is a bit bigger than a handful of *arr apps.

<div class="yr-stats" role="region" aria-label="Daemonless year-one headline numbers">
  <div class="yr-stat">
    <div class="yr-stat-num">173</div>
    <div class="yr-stat-label">Container images &amp; stacks</div>
  </div>
  <div class="yr-stat">
    <div class="yr-stat-num">191</div>
    <div class="yr-stat-label">Public repos in the org</div>
  </div>
  <div class="yr-stat">
    <div class="yr-stat-num">5,336</div>
    <div class="yr-stat-label">Code commits (11,770 w/ SBOMs)</div>
  </div>
  <div class="yr-stat">
    <div class="yr-stat-num">6.11M</div>
    <div class="yr-stat-label">Registry pulls (GHCR + Docker Hub)</div>
  </div>
</div>

## How the Fleet Grew

For the first nine months the pace was steady: roughly 7 to 15 new containers a month, mostly whatever I wanted to run or whatever someone asked for on GitHub. Then October hit.

Two things happened at once. First, [dbuild](https://github.com/daemonless/dbuild) and the catalog pipeline matured enough that adding a new image went from an evening of boilerplate to a few minutes of template work. Second, [Fjord](https://github.com/daemonless/fjord) (which started as [the FJORD spec](https://fjord.daemonless.io/spec/) back in February and March) moved from paper into a real repo in September, which suddenly made every missing homelab app feel obvious. October added 35 container repos, and November added 29 more.

<div class="yr-card" role="figure" aria-label="Cumulative Daemonless container and stack repos added per month from December 2025 to December 2026">
  <div class="yr-card-head">
    <span class="yr-card-title">Fleet Growth (Dec 2025 to Dec 2026)</span>
    <span class="yr-card-sub">173 container &amp; stack repos total</span>
  </div>
  <svg class="yr-svg" viewBox="0 0 720 300" xmlns="http://www.w3.org/2000/svg">
    <line class="yr-grid" x1="50" y1="50" x2="695" y2="50" />
    <line class="yr-grid" x1="50" y1="116.7" x2="695" y2="116.7" />
    <line class="yr-grid" x1="50" y1="183.3" x2="695" y2="183.3" />
    <line class="yr-axis" x1="50" y1="250" x2="695" y2="250" />
    <text class="yr-label" x="42" y="54" text-anchor="end">180</text>
    <text class="yr-label" x="42" y="120.7" text-anchor="end">120</text>
    <text class="yr-label" x="42" y="187.3" text-anchor="end">60</text>
    <text class="yr-label" x="42" y="254" text-anchor="end">0</text>
    <rect class="yr-bar-add" x="60" y="163" width="28" height="87" rx="3"><title>Dec 2025: +29 repos (29 total)</title></rect>
    <rect class="yr-bar-add" x="110" y="220" width="28" height="30" rx="3"><title>Jan 2026: +10 repos (39 total)</title></rect>
    <rect class="yr-bar-add" x="160" y="241" width="28" height="9" rx="3"><title>Feb 2026: +3 repos (42 total)</title></rect>
    <rect class="yr-bar-add" x="210" y="226" width="28" height="24" rx="3"><title>Mar 2026: +8 repos (50 total)</title></rect>
    <rect class="yr-bar-add" x="260" y="229" width="28" height="21" rx="3"><title>Apr 2026: +7 repos (57 total)</title></rect>
    <rect class="yr-bar-add" x="310" y="223" width="28" height="27" rx="3"><title>May 2026: +9 repos (66 total)</title></rect>
    <rect class="yr-bar-add" x="360" y="205" width="28" height="45" rx="3"><title>Jun 2026: +15 repos (81 total)</title></rect>
    <rect class="yr-bar-add" x="410" y="226" width="28" height="24" rx="3"><title>Jul 2026: +8 repos (89 total)</title></rect>
    <rect class="yr-bar-add" x="460" y="241" width="28" height="9" rx="3"><title>Aug 2026: +3 repos (92 total)</title></rect>
    <rect class="yr-bar-add" x="510" y="229" width="28" height="21" rx="3"><title>Sep 2026: +7 repos (99 total)</title></rect>
    <rect class="yr-bar-add" x="560" y="145" width="28" height="105" rx="3"><title>Oct 2026: +35 repos (134 total)</title></rect>
    <rect class="yr-bar-add" x="610" y="163" width="28" height="87" rx="3"><title>Nov 2026: +29 repos (163 total)</title></rect>
    <rect class="yr-bar-add" x="660" y="220" width="28" height="30" rx="3"><title>Dec 2026: +10 repos (173 total)</title></rect>
    <path class="yr-area" d="M 74,217.8 L 124,206.7 L 174,203.3 L 224,194.4 L 274,186.7 L 324,176.7 L 374,160.0 L 424,151.1 L 474,147.8 L 524,140.0 L 574,101.1 L 624,68.9 L 674,57.8 L 674,250 L 74,250 Z" />
    <path class="yr-line" d="M 74,217.8 L 124,206.7 L 174,203.3 L 224,194.4 L 274,186.7 L 324,176.7 L 374,160.0 L 424,151.1 L 474,147.8 L 524,140.0 L 574,101.1 L 624,68.9 L 674,57.8" />
    <circle class="yr-dot" cx="74" cy="217.8" r="4" />
    <circle class="yr-dot" cx="124" cy="206.7" r="3.5" />
    <circle class="yr-dot" cx="174" cy="203.3" r="4" />
    <circle class="yr-dot" cx="224" cy="194.4" r="4" />
    <circle class="yr-dot" cx="274" cy="186.7" r="3.5" />
    <circle class="yr-dot" cx="324" cy="176.7" r="3.5" />
    <circle class="yr-dot" cx="374" cy="160.0" r="3.5" />
    <circle class="yr-dot" cx="424" cy="151.1" r="3.5" />
    <circle class="yr-dot" cx="474" cy="147.8" r="3.5" />
    <circle class="yr-dot" cx="524" cy="140.0" r="4" />
    <circle class="yr-dot" cx="574" cy="101.1" r="4" />
    <circle class="yr-dot" cx="624" cy="68.9" r="4" />
    <circle class="yr-dot" cx="674" cy="57.8" r="4" />
    <line class="yr-note-line" x1="174" y1="199" x2="174" y2="164" />
    <text class="yr-note" x="174" y="158" text-anchor="middle">dbuild</text>
    <line class="yr-note-line" x1="224" y1="190" x2="254" y2="136" />
    <text class="yr-note" x="258" y="124" text-anchor="start">AppJail</text>
    <text class="yr-note" x="258" y="137" text-anchor="start">fjord spec</text>
    <line class="yr-note-line" x1="524" y1="136" x2="500" y2="108" />
    <text class="yr-note" x="496" y="103" text-anchor="end">fjord</text>
    <line class="yr-note-line" x1="574" y1="97" x2="546" y2="68" />
    <text class="yr-note" x="542" y="58" text-anchor="end">base-exec &amp; rcd</text>
    <text class="yr-note" x="542" y="71" text-anchor="end">FreeCORE 15.1</text>
    <line class="yr-note-line" x1="624" y1="65" x2="606" y2="33" />
    <text class="yr-note" x="602" y="21" text-anchor="end">pkg-slim</text>
    <text class="yr-note" x="602" y="34" text-anchor="end">Sylve nightly</text>
    <text class="yr-note" x="674" y="45" text-anchor="middle">173</text>
    <text class="yr-label" x="74" y="270" text-anchor="middle">Dec '25</text>
    <text class="yr-label" x="124" y="270" text-anchor="middle">Jan</text>
    <text class="yr-label" x="174" y="270" text-anchor="middle">Feb</text>
    <text class="yr-label" x="224" y="270" text-anchor="middle">Mar</text>
    <text class="yr-label" x="274" y="270" text-anchor="middle">Apr</text>
    <text class="yr-label" x="324" y="270" text-anchor="middle">May</text>
    <text class="yr-label" x="374" y="270" text-anchor="middle">Jun</text>
    <text class="yr-label" x="424" y="270" text-anchor="middle">Jul</text>
    <text class="yr-label" x="474" y="270" text-anchor="middle">Aug</text>
    <text class="yr-label" x="524" y="270" text-anchor="middle">Sep</text>
    <text class="yr-label" x="574" y="270" text-anchor="middle">Oct</text>
    <text class="yr-label" x="624" y="270" text-anchor="middle">Nov</text>
    <text class="yr-label" x="674" y="270" text-anchor="middle">Dec '26</text>
  </svg>
  <div class="yr-legend">
    <span class="yr-legend-item"><span class="yr-swatch yr-swatch-green"></span>Cumulative repos (left axis)</span>
    <span class="yr-legend-item"><span class="yr-swatch yr-swatch-blue-soft"></span>New repos added that month (peak: +35 in Oct)</span>
  </div>
</div>

## The Commit History

Across all 192 local repos in the org, git counts 11,770 commits. More than half of those (6,434) are automated SBOM and generated-file updates pushed by CI after builds. The other 5,336 are actual code, Containerfile, and template commits.

You can see the exact month CI started committing SBOMs in February, and the October spike when `base-exec`, `base-rcd`, `dsu`, and `fjord` all landed back to back.

<div class="yr-card" role="figure" aria-label="Monthly commits across all Daemonless repos split by code commits and automated SBOM commits">
  <div class="yr-card-head">
    <span class="yr-card-title">Monthly Commits Across the Org</span>
    <span class="yr-card-sub">5,336 code commits, 6,434 automated SBOM/CI commits</span>
  </div>
  <svg class="yr-svg" viewBox="0 0 720 265" xmlns="http://www.w3.org/2000/svg">
    <line class="yr-grid" x1="50" y1="40" x2="695" y2="40" />
    <line class="yr-grid" x1="50" y1="85" x2="695" y2="85" />
    <line class="yr-grid" x1="50" y1="130" x2="695" y2="130" />
    <line class="yr-grid" x1="50" y1="175" x2="695" y2="175" />
    <line class="yr-axis" x1="50" y1="220" x2="695" y2="220" />
    <text class="yr-label" x="42" y="44" text-anchor="end">2,400</text>
    <text class="yr-label" x="42" y="89" text-anchor="end">1,800</text>
    <text class="yr-label" x="42" y="134" text-anchor="end">1,200</text>
    <text class="yr-label" x="42" y="179" text-anchor="end">600</text>
    <text class="yr-label" x="42" y="224" text-anchor="end">0</text>
    <rect class="yr-bar-code" x="60" y="186.9" width="28" height="33.1"><title>Dec 2025: 441 code, 4 automated</title></rect>
    <rect class="yr-bar-auto" x="60" y="186.6" width="28" height="0.3" />
    <rect class="yr-bar-code" x="110" y="167.4" width="28" height="52.6"><title>Jan 2026: 701 code, 38 automated</title></rect>
    <rect class="yr-bar-auto" x="110" y="164.5" width="28" height="2.9" />
    <rect class="yr-bar-code" x="160" y="196.4" width="28" height="23.6"><title>Feb 2026: 314 code, 487 automated</title></rect>
    <rect class="yr-bar-auto" x="160" y="159.9" width="28" height="36.5" />
    <rect class="yr-bar-code" x="210" y="195.5" width="28" height="24.5"><title>Mar 2026: 326 code, 412 automated</title></rect>
    <rect class="yr-bar-auto" x="210" y="164.6" width="28" height="30.9" />
    <rect class="yr-bar-code" x="260" y="199.7" width="28" height="20.3"><title>Apr 2026: 270 code, 253 automated</title></rect>
    <rect class="yr-bar-auto" x="260" y="180.7" width="28" height="19.0" />
    <rect class="yr-bar-code" x="310" y="199.1" width="28" height="20.9"><title>May 2026: 279 code, 330 automated</title></rect>
    <rect class="yr-bar-auto" x="310" y="174.3" width="28" height="24.8" />
    <rect class="yr-bar-code" x="360" y="188.8" width="28" height="31.2"><title>Jun 2026: 416 code, 418 automated</title></rect>
    <rect class="yr-bar-auto" x="360" y="157.4" width="28" height="31.4" />
    <rect class="yr-bar-code" x="410" y="198.5" width="28" height="21.5"><title>Jul 2026: 287 code, 382 automated</title></rect>
    <rect class="yr-bar-auto" x="410" y="169.8" width="28" height="28.7" />
    <rect class="yr-bar-code" x="460" y="198.2" width="28" height="21.8"><title>Aug 2026: 290 code, 568 automated</title></rect>
    <rect class="yr-bar-auto" x="460" y="155.6" width="28" height="42.6" />
    <rect class="yr-bar-code" x="510" y="186.2" width="28" height="33.8"><title>Sep 2026: 450 code, 551 automated</title></rect>
    <rect class="yr-bar-auto" x="510" y="144.9" width="28" height="41.3" />
    <rect class="yr-bar-code" x="560" y="159.0" width="28" height="61.0"><title>Oct 2026: 813 code, 1,434 automated (2,247 total)</title></rect>
    <rect class="yr-bar-auto" x="560" y="51.4" width="28" height="107.6" />
    <text class="yr-note" x="574" y="45" text-anchor="middle">2,247</text>
    <rect class="yr-bar-code" x="610" y="177.8" width="28" height="42.2"><title>Nov 2026: 562 code, 1,183 automated (1,745 total)</title></rect>
    <rect class="yr-bar-auto" x="610" y="89.1" width="28" height="88.7" />
    <rect class="yr-bar-code" x="660" y="206.0" width="28" height="14.0"><title>Dec 2026 (through Dec 19): 187 code, 374 automated</title></rect>
    <rect class="yr-bar-auto" x="660" y="177.9" width="28" height="28.1" />
    <text class="yr-label" x="74" y="240" text-anchor="middle">Dec '25</text>
    <text class="yr-label" x="124" y="240" text-anchor="middle">Jan</text>
    <text class="yr-label" x="174" y="240" text-anchor="middle">Feb</text>
    <text class="yr-label" x="224" y="240" text-anchor="middle">Mar</text>
    <text class="yr-label" x="274" y="240" text-anchor="middle">Apr</text>
    <text class="yr-label" x="324" y="240" text-anchor="middle">May</text>
    <text class="yr-label" x="374" y="240" text-anchor="middle">Jun</text>
    <text class="yr-label" x="424" y="240" text-anchor="middle">Jul</text>
    <text class="yr-label" x="474" y="240" text-anchor="middle">Aug</text>
    <text class="yr-label" x="524" y="240" text-anchor="middle">Sep</text>
    <text class="yr-label" x="574" y="240" text-anchor="middle">Oct</text>
    <text class="yr-label" x="624" y="240" text-anchor="middle">Nov</text>
    <text class="yr-label" x="674" y="240" text-anchor="middle">Dec '26</text>
  </svg>
  <div class="yr-legend">
    <span class="yr-legend-item"><span class="yr-swatch yr-swatch-blue"></span>Code &amp; template commits</span>
    <span class="yr-legend-item"><span class="yr-swatch yr-swatch-muted"></span>Automated SBOM &amp; generated-file commits</span>
  </div>
</div>

## Where the Fleet Stands Today

A few architectural bets changed shape over the year:

- **Init system:** We started 100% on s6, then [moved to single-process `base-exec` and `base-rcd`](/posts/moving-on-from-s6/) in October. Today 123 app images run on `base-exec`, 31 appliances run on `base-rcd`, 5 sit directly on `base-core`, and only `booklore` (plus one manifest test fixture) is still on s6.
- **Architectures:** 79 of the 170 images now publish multi-arch manifests for both `amd64` and `arm64`, with the rest `amd64` only (mostly .NET and x86-only upstream binaries).
- **Image size:** [pkg-slim](/posts/pkg-slim/) landed at the end of November and is already wired into 45 images, cutting up to 74% off downloads without breaking `pkg check -s`.

<div class="yr-card" role="figure" aria-label="Daemonless fleet breakdown by init runtime and architecture">
  <div class="ps-bar-group">
    <div class="ps-bar-header">
      <strong>Init / Runtime (161 non-base images)</strong>
      <span>76.4% single-process</span>
    </div>
    <div class="ps-bar-track">
      <div class="ps-seg yr-seg-exec" style="width: 76.4%" title="base-exec: 123 images (76.4%)">base-exec 123</div>
      <div class="ps-seg yr-seg-rcd" style="width: 19.3%" title="base-rcd: 31 images (19.3%)">rcd 31</div>
      <div class="ps-seg yr-seg-core" style="width: 3.1%" title="base-core: 5 images (3.1%)"></div>
      <div class="ps-seg yr-seg-s6" style="width: 1.2%" title="s6 / base: 2 images (1.2%)"></div>
    </div>
  </div>
  <div class="ps-bar-group" style="margin-bottom: 0;">
    <div class="ps-bar-header">
      <strong>Architectures (170 images)</strong>
      <span>46.5% multi-arch</span>
    </div>
    <div class="ps-bar-track">
      <div class="ps-seg yr-seg-arm" style="width: 46.5%" title="amd64 + arm64: 79 images">amd64 + arm64 (79)</div>
      <div class="ps-seg yr-seg-amd" style="width: 53.5%" title="amd64 only: 91 images">amd64 only (91)</div>
    </div>
  </div>
  <div class="yr-legend">
    <span class="yr-legend-item"><span class="yr-swatch yr-swatch-green"></span>base-exec (123)</span>
    <span class="yr-legend-item"><span class="yr-swatch yr-swatch-blue"></span>base-rcd (31)</span>
    <span class="yr-legend-item"><span class="yr-swatch yr-swatch-purple"></span>base-core (5)</span>
    <span class="yr-legend-item"><span class="yr-swatch yr-swatch-red"></span>s6 / base (2)</span>
  </div>
</div>

## What People Actually Run

The project started with media servers and downloaders, and those are still a big chunk of the catalog when you add `Photos & Media`, `Media Servers`, `Media Management`, and `Downloaders` together (43 repos). Over the year, though, everyday self-hosted utilities, productivity tools, and networking/infrastructure services quietly passed them.

<div class="yr-card" role="figure" aria-label="Daemonless catalog breakdown by category">
  <div class="yr-card-head">
    <span class="yr-card-title">Catalog by Category</span>
    <span class="yr-card-sub">176 categorized compose definitions</span>
  </div>
  <div class="yr-cat-list">
    <div class="yr-cat-row"><span class="yr-cat-name">Productivity</span><div class="yr-cat-track"><div class="yr-cat-fill" style="width: 100%"></div></div><span class="yr-cat-count">34</span></div>
    <div class="yr-cat-row"><span class="yr-cat-name">Utilities</span><div class="yr-cat-track"><div class="yr-cat-fill" style="width: 97.1%"></div></div><span class="yr-cat-count">33</span></div>
    <div class="yr-cat-row"><span class="yr-cat-name">Infrastructure</span><div class="yr-cat-track"><div class="yr-cat-fill" style="width: 58.8%"></div></div><span class="yr-cat-count">20</span></div>
    <div class="yr-cat-row"><span class="yr-cat-name">Network</span><div class="yr-cat-track"><div class="yr-cat-fill" style="width: 50.0%"></div></div><span class="yr-cat-count">17</span></div>
    <div class="yr-cat-row"><span class="yr-cat-name">Photos &amp; Media</span><div class="yr-cat-track"><div class="yr-cat-fill" style="width: 50.0%"></div></div><span class="yr-cat-count">17</span></div>
    <div class="yr-cat-row"><span class="yr-cat-name">Media Servers</span><div class="yr-cat-track"><div class="yr-cat-fill" style="width: 35.3%"></div></div><span class="yr-cat-count">12</span></div>
    <div class="yr-cat-row"><span class="yr-cat-name">Media Management</span><div class="yr-cat-track"><div class="yr-cat-fill" style="width: 29.4%"></div></div><span class="yr-cat-count">10</span></div>
    <div class="yr-cat-row"><span class="yr-cat-name">Databases</span><div class="yr-cat-track"><div class="yr-cat-fill" style="width: 26.5%"></div></div><span class="yr-cat-count">9</span></div>
    <div class="yr-cat-row"><span class="yr-cat-name">Base</span><div class="yr-cat-track"><div class="yr-cat-fill" style="width: 26.5%"></div></div><span class="yr-cat-count">9</span></div>
    <div class="yr-cat-row"><span class="yr-cat-name">Monitoring</span><div class="yr-cat-track"><div class="yr-cat-fill" style="width: 17.6%"></div></div><span class="yr-cat-count">6</span></div>
    <div class="yr-cat-row"><span class="yr-cat-name">Downloaders</span><div class="yr-cat-track"><div class="yr-cat-fill" style="width: 11.8%"></div></div><span class="yr-cat-count">4</span></div>
    <div class="yr-cat-row"><span class="yr-cat-name">Dev &amp; Security</span><div class="yr-cat-track"><div class="yr-cat-fill" style="width: 11.8%"></div></div><span class="yr-cat-count">4</span></div>
  </div>
</div>

## 6.1 Million Pulls (With an Asterisk)

Across both registries, Daemonless images have crossed **6,110,818 total pulls**: **5,118,355** on GitHub Container Registry (`ghcr.io`, 83.8%) and **992,463** on Docker Hub (16.2%).

Before anyone reads that as six million people installing FreeBSD containers, it is worth being honest about what a registry "pull" actually counts. It is not unique users, and it is not even full image downloads.

In OCI registries, a pull is a manifest `GET` request. A single `podman pull` or `podman auto-update` check increments the counter even when every layer is already cached locally and zero bytes of image data move over the wire. So does every Watchtower, Diun, or Renovate check, every CI build pulling a base image, every multi-arch manifest inspection, and every third-party mirror or security scanner crawling public registries.

Even with all of that noise baked in, the split is still interesting. GHCR carries the bulk of traffic because it is the default in our compose files and docs, while Docker Hub is sitting just shy of a million pulls on its own. And the top-pulled images are mostly infrastructure (`haproxy`, `redis`, `postgres`, `mariadb`, `seaweedfs`, `caddy`) alongside `forgejo`, `tautulli`, and `unifi`.

{{< daemonless-pulls >}}

## Not Just `podman compose` Anymore

One of the nicest surprises of the last year has been watching the broader FreeBSD ecosystem rally around native OCI containers:

- **[AppJail](https://appjail.readthedocs.io/)**: we became partners back in March 2026 to make AppJail a tier-one supported runtime, with generated AppJail Director bundles, CI testing alongside Podman, and first-class support in Fjord.
- **[FreeCORE](https://freecore.org)** shipped `15.1-RELEASE` in October 2026 (after September RCs) with native Podman and Daemonless container apps wired straight into its NAS web UI.
- **[Sylve](https://sylve.io)** landed Podman container support in its nightly builds in early November 2026, putting OCI containers alongside Bhyve VMs, Jails, and ZFS in one control plane.
- **[Fjord](https://github.com/daemonless/fjord)** covers standalone FreeBSD hosts with a browser catalog and compose stack manager for both Podman and AppJail.

A year ago, running a Daemonless image meant hand-writing `podman run` commands or compose files on the command line. Now you have two tier-one runtimes and three different FreeBSD UIs speaking the same catalog.

The reason that works without everyone duplicating metadata is [the FJORD specification](https://fjord.daemonless.io/spec/) (FreeBSD Jail Orchestration Runtime Descriptor). The idea behind it is simple: FreeBSD does not need another closed, vertical appliance that locks you into a single OS distribution or captive container store. Instead, FJORD adds a small, vendor-neutral layer on top of standard `compose.yaml` for the things upstream Compose cannot express (jail parameters like `allow.mlock` and `allow.sysvipc`, AppJail bundles, typed install variables, and stack choices) while staying 100% compatible with plain `podman compose`. Any UI, NAS platform, or CLI can read the same catalog, and if you ever want to walk away from a UI, you still just have standard Compose files and OCI images underneath.

## What's Next for Year Two

Year one was mostly proving that native FreeBSD OCI containers can feel boring in the best way: pull an image, run `podman compose up -d`, and get on with your day.

Year two is about making the surrounding pieces just as boring:

- Finishing the `pkg-slim` rollout across the rest of the fleet.
- Pushing `arm64` coverage past the halfway mark as more ports and runtimes land cleanly.
- Continuing to build out [Fjord](https://github.com/daemonless/fjord) so installing, configuring, and updating container stacks from a browser takes even less work.
- Closing the remaining non-root and FreeBSD Kubernetes gaps.

Thanks to everyone who filed issues, opened PRs, tested weird jail networking edge cases, and hung out in Discord over the last twelve months. On to year two.
