---
title: "PerchFrame: How a Christmas Gift Turned Into a Living Bird Frame (and 468 Cut-Paper Birds)"
date: 2026-12-18T05:45:00-05:00
draft: false
tags: ["freebsd", "perchframe", "paperbirb", "daemonless", "fjord", "openvino", "birdnet-go", "homelab"]
categories: ["FreeBSD", "Projects"]
summary: "Building a zero-maintenance backyard bird frame for my sister: retail Frameo Android picture frames flashed over WebUSB, 468 cut-paper SVG birds in PaperBIRB, Google Nest camera mics via go2rtc, and Intel N95 iGPU inference in FreeBSD 15 containers."
---

My sister loves watching the birds in her yard, so for Christmas I wanted to build something for her: a quiet little box that listens to the birds outside her house through her existing outdoor camera microphones and puts whatever visits up on a dedicated display inside. No cloud subscription, no monthly fee, and zero maintenance once it is plugged in.

Originally, I planned to build a Raspberry Pi and color e-paper setup. I wanted to build two identical units, one for her house and one for mine, so if anything ever went sideways on hers I could reproduce and debug it locally instead of guessing over the phone. The problem was that one of the components was perpetually out of stock.

While looking around for alternatives, I stumbled across a cheap [Frameo](https://frameo.net/) digital picture frame, specifically the [Walmart Onn 10.1" Wi-Fi Digital Photo Frame](https://www.walmart.com/ip/Onn-10-1-WiFi-Digital-Photo-Frame-with-16GB-Storage-with-App-Android-11-Photo-Video-Sharing-Ambient-Lighting-White/19914116282) (around $59 new at Walmart, or $25 to $45 [open-box on eBay](https://www.ebay.com/sch/i.html?_nkw=onn+10.1+frameo+digital+photo+frame)). It turns out most retail Frameo displays sold around the world are just inexpensive Android 11 or Android 13 tablets sitting inside a picture frame with a USB port on the back. I bought one to poke at, realized you can talk to it over USB right from a browser and turn it into a dedicated kiosk display, and went way down the rabbit hole from there: **[PerchFrame](https://perchframe.org)** ([live demo](https://perchframe.org/demo/)).

<div class="pf-figure">
  <img src="/images/perchframe/frame-gallery.webp" alt="Retail Frameo Android picture frame running PerchFrame, showing a House Finch with a live Just Heard American Robin notification pill" loading="eager">
  <div class="pf-caption">A retail Frameo Android picture frame flashed with PerchFrame over WebUSB, catching a live American Robin call on the garage mic while displaying an earlier House Finch</div>
</div>

## What Lives on the Frame

When a bird calls outside, [BirdNET-Go](https://github.com/tphakala/birdnet-go) identifies the species in real time and PerchFrame updates every frame in the house over Server-Sent Events. Because the frame is still a touchscreen underneath, you can leave it hands-off on the counter or tap straight into **Shadowbox** (every species heard today perched together on one oak tree) and the interactive **Field Log** to replay recorded calls:

<div class="pf-shot-pair">
  <div>
    <img src="/images/perchframe/frame-shadowbox.webp" alt="Frameo display showing PerchFrame Shadowbox view with seven cut-paper bird species perched on an illustrated oak tree" loading="lazy">
    <div class="pf-caption">Shadowbox view on the frame: seven morning species perched together in seasonal PaperBIRB props</div>
  </div>
  <div>
    <img src="/images/perchframe/frame-journal.webp" alt="Frameo touchscreen display showing PerchFrame Field Log Journal for an American Robin" loading="lazy">
    <div class="pf-caption">Tapping into Field Log right on the frame to inspect detections and play back recorded calls</div>
  </div>
</div>

Each room can follow a shared household reel or run its own color palette, artwork mix, audio chimes, and solar night schedule:

<div class="pf-shot-pair">
  <div>
    <img src="/images/perchframe/gallery.png" alt="PerchFrame Gallery view in Forest Dark theme showing a Fish Crow in a winter scarf with weather and call playback" loading="lazy">
    <div class="pf-caption">Forest Dark theme (40°F morning, so the Fish Crow gets a winter scarf)</div>
  </div>
  <div>
    <img src="/images/perchframe/gallery-light.png" alt="PerchFrame Gallery view in Museum Paper theme" loading="lazy">
    <div class="pf-caption">Museum Paper theme on a bright daytime wall frame</div>
  </div>
</div>

To get a retail Android picture frame onto the wall without asking anyone to install `adb` or touch a terminal, I wrote a tiny ~97 KB MIT-licensed Android kiosk APK (`org.perchframe.kiosk`) and a browser-based WebUSB flasher at **[perchframe.org/flash](https://perchframe.org/flash/)** (built on [ya-webadb](https://github.com/yume-chan/ya-webadb)). Plug the frame into a laptop in Chrome or Edge with a real USB data cable (the cable bundled in the frame box is almost always charge-only), click flash, and it auto-discovers PerchFrame on the LAN over `_perchframe._tcp` mDNS, registers itself, and exposes native hardware brightness, volume, screen sleep/wake, and local Wi-Fi app updates to the server.

If you go shopping for a frame yourself, check the **[PerchFrame Hardware Guide](https://perchframe.org/hardware-guide/)** first. Known Android 11+ models like the Walmart Onn 10.1", the matte anti-glare [Pexar by Lexar Frameo frame at Target](https://www.target.com/p/pexar-by-lexar-wifi-digital-frame-fhd-anti-glare-touch-display-share-photos-videos-via-app-perfect-for-gifting/-/A-1006183861), or a docked tablet like the Pixel Tablet ship with a modern built-in WebView out of the box. White-label Frameo options like the [Elime 10.1" aluminum Frameo at Target](https://www.target.com/p/elime-10-1-inch-wifi-frameo-digital-photo-frame-aluminum-frame/-/A-1000408724) or [Akimart / Aeezo frames on Amazon](https://www.amazon.com/s?k=frameo+digital+picture+frame+android+11) work well too (just check `Settings -> About` for Android 10+ before peeling the screen film, since older clearance batches occasionally ship Android 6/8), while locked cloud-only frames like Aura or Skylight should be skipped. Shout-out to **[ImmichFrame](https://github.com/immichFrame/ImmichFrame)** as well if you want to turn the same cheap Android frames into a self-hosted family photo display for [Immich](https://immich.app/).

If you do want actual e-paper, PerchFrame still supports that too: it includes a pure-Go 1-bit and 7-color dithered PNG/BMP renderer (`/api/render.png` and `/api/render.bmp`), native **[TRMNL](https://usetrmnl.com/)** BYOS endpoints for battery-powered 7.5" e-ink panels, and a one-line Raspberry Pi + **[Pimoroni Inky Impression](https://shop.pimoroni.com/products/inky-impression-7-3)** cron installer.

## PaperBIRB: When a Logo Snowballs Into 468 Birds

PaperBIRB started completely by accident. I was just trying to design a cut-paper Northern Cardinal logo for PerchFrame, fell in love with the layered cardstock look and the idea of **[PaperBIRB](https://paperbirb.perchframe.org)** (*Paper Botanical & Illustrated Repository of Birds*, [GitHub](https://github.com/ahze/PaperBIRB)), and it snowballed from there into a full MIT-licensed SVG bird pack that Antigravity (`agy`) and I built out to 468 species.

Every bird in PaperBIRB is a 1.5 to 3 KB transparent `512x512` cutout built from overlapping matte paper shapes with cut-edge drop shadows. Props live as separate `back` and `front` SVG layers anchored to each species' crown, eye, neck, and feet coordinates in `catalog.json`, so PerchFrame can layer habitat branches, musical call notes, umbrellas in the rain, or winter scarves in freezing weather without touching the base bird illustration.

PerchFrame is not locked to one art style either. You can mix, pin per slide, or auto-rotate across four built-in packs (or drop in your own custom `pack.json`):

<div class="pf-specimens">
  <div class="pf-specimen-card">
    <div class="pf-specimen-stage">
      <img src="/images/perchframe/paper-northern-cardinal.svg" alt="Northern Cardinal in PaperBIRB cut-paper SVG style" loading="lazy">
    </div>
    <div class="pf-specimen-meta">
      <div class="pf-specimen-title">PaperBIRB</div>
      <div class="pf-specimen-sub">468 layered cut-paper SVGs + props</div>
    </div>
  </div>
  <div class="pf-specimen-card">
    <div class="pf-specimen-stage is-paper">
      <img src="/images/perchframe/classic-northern-cardinal.webp" alt="Northern Cardinal in Classic Cuts vintage botanical style" loading="lazy">
    </div>
    <div class="pf-specimen-meta">
      <div class="pf-specimen-title">Classic Cuts</div>
      <div class="pf-specimen-sub">1,500+ 1800s cutouts (<a href="https://arnegiacomo.dev/fugleramme/">Fugleramme</a>)</div>
    </div>
  </div>
  <div class="pf-specimen-card">
    <div class="pf-specimen-stage is-paper">
      <img src="/images/perchframe/inky-northern-cardinal.webp" alt="Northern Cardinal in Inky Plates field guide style" loading="lazy">
    </div>
    <div class="pf-specimen-meta">
      <div class="pf-specimen-title">Inky Plates</div>
      <div class="pf-specimen-sub">205 naturalist plates (<a href="https://github.com/veteranbv/inky-bird">Inky-Bird</a>)</div>
    </div>
  </div>
  <div class="pf-specimen-card">
    <div class="pf-specimen-stage is-photo">
      <img src="/images/perchframe/photo-northern-cardinal.jpg" alt="Northern Cardinal wildlife photograph" loading="lazy">
    </div>
    <div class="pf-specimen-meta">
      <div class="pf-specimen-title">HD Photos</div>
      <div class="pf-specimen-sub">iNaturalist, Wikimedia &amp; Frigate</div>
    </div>
  </div>
</div>

Whenever an illustrated pack does not cover a local species yet, PerchFrame falls back automatically to cached wildlife photography from [iNaturalist](https://www.inaturalist.org/) and [Wikimedia Commons](https://commons.wikimedia.org/) (or live feeder camera snapshots from [Frigate NVR](https://frigate.video/)).

## Studio, Field Log, and Trying It Without a Yard

Different screens in a house want different rhythms. A hallway frame just wants clean full-bleed bird art, while a kitchen counter frame might alternate between the latest visitor, a field-guide plate, and a four-bird recent grid. PerchFrame's **Frame Studio** edits those multi-slide reels on a `12x8` grid with per-slide artwork overrides, hold durations, and repeat intervals:

<div class="pf-figure">
  <img src="/images/perchframe/studio.png" alt="PerchFrame 12x8 Frame Studio editing a Field Guide slide for Dark-eyed Junco" loading="lazy">
  <div class="pf-caption">12x8 Frame Studio combining full-screen views with custom Field Guide and dashboard slides</div>
</div>

On a phone, tablet, or desktop browser, **Journal** and **Species** turn the same stream into a searchable backyard field log with playable call audio, camera labels, Verify/Dismiss controls, life-list milestones, [Home Assistant](https://www.home-assistant.io/) REST sensors (`/api/summary`), [ntfy](https://ntfy.sh/) / Discord life-bird alerts, and one-click [eBird](https://ebird.org/) CSV export:

<div class="pf-shot-pair">
  <div>
    <img src="/images/perchframe/journal.png" alt="PerchFrame Field Log Journal with recorded call playback and camera source labels" loading="lazy">
    <div class="pf-caption">Journal view with recorded call audio and per-camera tags</div>
  </div>
  <div>
    <img src="/images/perchframe/species.png" alt="PerchFrame Yard Life List showing species counts and badges" loading="lazy">
    <div class="pf-caption">Yard Life List with visit counts, peak confidence, and eBird export</div>
  </div>
</div>

You do not even need a backyard, a microphone, or a physical frame to run it. In the 60-second setup wizard you can connect an existing [BirdNET-Pi](https://github.com/Nachtzuster/BirdNET-Pi), pick **Demo Yard**, or pick **[BirdWeather](https://www.birdweather.com/)** and drop in any public community station ID from the [BirdWeather map](https://app.birdweather.com/) (for example [`18711`](https://app.birdweather.com/stations/18711) in Nelson, New Zealand) to follow live detections and local weather from across the world in an apartment.

## Under the Hood: FreeBSD 15, Nest Cameras, and Intel iGPU Jails

My own production stack runs on `pluto`, a retired Intel N95 mini PC (4 cores, Alder Lake-N Gen12 Xe iGPU, 16 GB RAM) running FreeBSD 15 on ZFS.

At first, BirdNET-Go looked like a Linux-only project because upstream ships Linux containers built around ONNX Runtime and Intel OpenVINO. Checking FreeBSD's package repository killed any reason to wipe the box: `devel/openvino`, `misc/onnxruntime`, `multimedia/ffmpeg`, and `lang/intel-compute-runtime` were all already in ports. Staying on FreeBSD meant keeping ZFS datasets, `pf`, and `bectl` boot environments on an appliance I also plan to ship out of state.

### Bridging Wired Google Nest Cameras with `go2rtc`

My sister already has wired Google Nest outdoor cameras around her house. Google Nest cameras do not expose local RTSP; they stream WebRTC exclusively through Google's Smart Device Management (SDM) API. Running [go2rtc](https://github.com/AlexxIT/go2rtc) alongside BirdNET-Go bridges those SDM WebRTC feeds into local RTSP URLs (`rtsp://go2rtc:8554/nest_<camera>?audio=all`) at roughly `0.2%` to `3%` CPU and `36 MB` of RAM across three cameras.

Two Google Cloud OAuth traps will bite you if you set this up yourself:

1. **Enable the Smart Device Management API** explicitly in Google Cloud Console, or `/devices` returns `403 Forbidden` even after OAuth succeeds.
2. **Publish your OAuth app from Testing to In production** (under Google Auth Platform -> Audience). If you leave a personal project in Testing mode, Google silently expires your `refresh_token` every 7 days to the exact minute, and `go2rtc` wakes up throwing `400 Bad Request` (`invalid_grant`).

One bandwidth note: Google's SDM WebRTC stream always bundles `h264` video with `opus` audio even though BirdNET-Go discards the video track. Three 24/7 Nest streams pull roughly `320 KB/s` (~2.5 Mbps, or ~800 GB/month). On uncapped fiber it is invisible; on a metered cable plan, use local RTSP/USB mics or overnight quiet hours.

### Two FreeBSD Bugs on the Way to Intel iGPU Inference

Getting OpenVINO running on the N95's integrated GPU inside an unprivileged FreeBSD container jail turned up two fun bugs.

**1. The `/nonexistent` GPU probe failure.** When I first tested BirdNET-Go as an unprivileged service user, OpenVINO refused to list the GPU:

```text
WARN [birdnet] OpenVINO device probe failed; treating GPU as unavailable error="openvino probe: child failed: exit status 1 (stderr: )"
```

`clinfo -l` and direct calls into `libopenvino_c.so` worked fine. Running BirdNET-Go's out-of-process GPU probe by hand showed the real culprit:

```text
ERROR [config] Cannot load settings error="mkdir /nonexistent: permission denied"
```

BirdNET-Go spawns a `birdnet-go support openvino-probe` child process to enumerate GPUs safely, and its config loader tries to create `$HOME/.config` before touching OpenVINO. Give the container user a writable `HOME` (`/config`) plus `/dev/dri` and `/dev/drm/*` in `/etc/devfs.rules`, and both `BirdNET v2.4` and `BirdNET+ v3.0` compile straight onto `Intel(R) UHD Graphics (iGPU)`.

**2. Silencing `I915_GEM_USERPTR` log spam in `lang/intel-compute-runtime`.** Once GPU inference started running inside a non-root container (`bsd`, UID 1000), stderr filled with this line every three seconds on every audio chunk:

```text
ioctl(I915_GEM_USERPTR) failed. Try running as root but expect poor stability.
```

FreeBSD's `i915kms` driver returns `ENODEV` for synchronized `I915_GEM_USERPTR`, so the FreeBSD port's `patch-userptr` fell back to `I915_USERPTR_UNSYNCHRONIZED`, which the kernel rightly restricts to root (unsynchronized userptr can corrupt memory when pages move). When that second `ioctl` failed for non-root users, NEO printed that warning unconditionally before falling back to normal GEM buffer copies. Guarding the `I915_USERPTR_UNSYNCHRONIZED` retry with `geteuid() == 0` in `lang/intel-compute-runtime` ([D63147](https://reviews.freebsd.org/D63147)) lets non-root OpenVINO and OpenCL jails fall back to standard GEM buffers cleanly with zero log spam.

## Running It Yourself (FreeBSD and Linux)

Everything is open source (MIT) and packaged as native multi-arch containers for both **FreeBSD** (`freebsd/amd64`, `freebsd/arm64`) and **Linux** (`linux/amd64`, `linux/arm64`):

- **PerchFrame:** [perchframe.org](https://perchframe.org) · [GitHub](https://github.com/ahze/perchframe) · [`ghcr.io/daemonless/perchframe`](https://daemonless.io/images/perchframe)
- **PaperBIRB:** [paperbirb.perchframe.org](https://paperbirb.perchframe.org) · [GitHub](https://github.com/ahze/PaperBIRB)
- **BirdNET-Go (FreeBSD + OpenVINO iGPU):** [`ghcr.io/daemonless/birdnet-go`](https://daemonless.io/images/birdnet-go)

If you use **[fjord](https://fjord.daemonless.io)**, **[Sylve](https://sylve.io)**, or **[FreeCORE](https://freecore.org)**, **PerchFrame** is in the catalog today (with toggle switches in fjord to bundle `BirdNET-Go` and `go2rtc` alongside it or run PerchFrame solo against BirdWeather, BirdNET-Pi, an existing BirdNET-Go server, or Demo Yard). Or spin it up directly with **Podman** (or Docker):

```sh
podman run -d --name perchframe \
  --restart always \
  -p 8082:8082 \
  -v perchframe-data:/data \
  ghcr.io/daemonless/perchframe:latest
```

Or on FreeBSD with **[AppJail](https://github.com/DtxdF/AppJail)**:

```sh
mkdir -p /containers/perchframe/data
appjail oci run -Pd -u root \
  -o overwrite=force \
  -o virtualnet=":<random> default" \
  -o nat \
  -o expose="8082:8082" \
  -o container="boot args:--pull" \
  -o fstab="/containers/perchframe/data /data" \
  -e PUID=1000 -e PGID=1000 \
  ghcr.io/daemonless/perchframe:latest perchframe
```

Open `http://<your-host>:8082`, walk through the four-step setup wizard, and see what is singing outside.
