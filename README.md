# PulseMap

A full-screen **VelaNav-layout** live street-map navigation app in **Google Maps Night Mode** style for **CMF Watch 3 Pro** and **CMF Watch Pro 2**, built for the [fmc.tools](https://fmc.tools/apps) ecosystem and powered by the **Vela `n1` BLE protocol**.

## Features
- **Circular 4-color Google Maps–style pin icon**: white circular badge with faint pastel streets, ground shadow, diagonal red/amber/green/blue teardrop pin, and white inner aperture with blue navigation arrow
- **Full-screen 466×466 live night-mode map**: no solid top or bottom walls blocking the route — slate-blue night streets (`#18202B` / `#384658`), bold 512-point route (`N`/`G`/`O` nearby streets + `B`/`R`/`E` validation) in deep/bright blue (`#153E7E` / `#4C9AFF`) with white forward chevrons, and seamless red teardrop destination pin
- **VelaNav-scale hero turn display in Google Maps colors**: vibrant circular emerald/amber/red turn badge (`r=35`/`30`) with bold SDF arrows, giant **`74 px` RLE Bold turn distance** (`XL`) + `34 px` unit (`L`) with crisp `#0A0E14` outline halo, and compact floating **Then** follow-up pill
- **Floating HUD & controls**: mint-green top ETA · remaining distance (`#6DD58C`), haloed street name clear of the top 30 px status bar, VelaNav-style **mint-green bottom bezel progress arc**, rotating compass FAB with 6 zoom pips + scale caption, and big **`50`/`40` speed limit sign** (`r=29`)
- **Smooth, low-lag rendering**: once-per-frame pre-projected `ScreenCache`, **20-row SRAM `STRIP` compositing** (`Api::pixels`, 24 blits/frame instead of 59), `isqrt`-free 6-step alpha heading beam, crown coalescing, adaptive VelaNav frame pacing (`80–400 ms`), and visual-diff dirty checks (`127,092 B` image, `3,980 B` below the 128 KiB limit)
- **Clean dark launcher & dual-protocol Home/Work shortcuts**: 4-color circular pin emblem (`r=42`), large **Home & Work pills** (`172×68`) supporting both `V-Maps` (`n1H`/`n1W`) and `esp32-vela` / FMC Companion (`n1A` + `P` status) with live feedback (`Starting Home…`, `Open Vela on phone`, `Set in phone app`, `Could not start`, `Tap alert on phone`), and haloed arrived screen with bold **Done** pill

## Download
- **Direct test build (`989f724`, full-screen VelaNav-layout Google Maps UI + lag fixes):** [Download `pulsemap.wp2app`](https://github.com/sahiil95/pulsemap/releases/download/latest-test/pulsemap.wp2app) (128,180 B, SHA-256: `c55620e9c5d09ac13912faf467ec47e1b14418b782c7da2b49140882a49068da`) · [Release notes & icon](https://github.com/sahiil95/pulsemap/releases/tag/latest-test)
- **Upstream PR build (`989f724`):** [PR #242 Checks](https://github.com/fmctools/apps/pull/242/checks) *(awaits maintainer approval)*
- **FMC Store:** [fmc.tools/apps](https://fmc.tools/apps) *(available after [PR #242](https://github.com/fmctools/apps/pull/242) is merged)*

## Store Submission & Source
- **Pull Request:** [fmctools/apps#242](https://github.com/fmctools/apps/pull/242)
- **Fork:** [sahiil95/apps](https://github.com/sahiil95/apps) (`feat/pulsemap` branch, under `apps/pulsemap/`)

## Requirements
- Patched firmware and App Loader from [FMC Firmware](https://fmc.tools/firmware) (Watch 3 Pro builds are currently emulator-only)
- **Vela for Android** — specifically [Abdalrahman's V-Maps Android build](https://github.com/abdalrahmanmamdouh2004-svg/V-Maps/releases/tag/V-Maps) (`N`/`G`/`O` nearby streets and `n1H`/`n1W` Home/Work shortcuts). In Vela: **Settings > Nav device > CMF watch test**, pick the watch, and turn on **Show navigation on the watch**.
