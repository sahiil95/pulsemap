# PulseMap

A Google Maps Night Mode–inspired live street-map navigation app for **CMF Watch 3 Pro** and **CMF Watch Pro 2**, built for the [fmc.tools](https://fmc.tools/apps) ecosystem and powered by the **Vela `n1` BLE protocol**.

## Features
- **Circular 4-color Google Maps–style pin icon**: white circular badge with faint pastel streets, ground shadow, diagonal red/amber/green/blue teardrop pin, and white inner aperture with blue navigation arrow
- **Google Maps Night Mode map & route**: slate-blue night canvas (`#212B38`), dark streets (`#141B24` / `#3C4A5D`), 512-point route (`N`/`G`/`O` nearby streets + `B`/`R`/`E` validation) in deep/bright blue (`#153E7E` / `#4C9AFF`) with stamped forward white chevrons ahead of the puck, and seamless red teardrop destination pin
- **True alpha-blended heading beam & drop shadows**: read-modify-write `AlphaSurface` blending on both the SRAM strip compositor and full-frame test renderer for the translucent blue heading beam, curved header/sheet shadows, and floating controls
- **Full-bleed curved top maneuver header** (emerald `#0E8149`, amber `#C26401` `< 100 m`, red `#D93025` off-route) with bolder stroke-6 SDF vector turn icons kept clear of the top 30 px status bar, baked Liberation Sans fonts, road name, and attached **Then** follow-up turn pill (when Vela sends `after`/`after_m`)
- **Floating controls & zoom indicator**: rotating red/white compass FAB (`H` / `N`), speed limit sign, compact scale bracket, and 6 zoom pips (`0..=5`, active `#4C9AFF`)
- **Curved dark bottom ETA sheet** (`#1E2329`) with mint-green route-progress bar, grab handle, hero 34 px mint-green ETA (`#6DD58C`) · remaining distance, and live orientation caption
- **Flicker-free zoom**: 8-row SRAM `STRIP` compositing via `Api::pixels`, crown coalescing, and `50 ms` frame pacing (`123,804 B` image, ~7.1 KiB below the 128 KiB limit)
- **Clean dark launcher & arrived state**: 4-color circular pin emblem with **`n1H` / `n1W` Home & Work shortcuts**, and haloed arrived destination pin with **Done** pill

## Download
- **Direct test build (`46903bb`, Google Maps Night Mode UI + circular 4-color pin icon):** [Download `pulsemap.wp2app`](https://github.com/sahiil95/pulsemap/releases/download/latest-test/pulsemap.wp2app) (124,924 B, SHA-256: `ea08b3bac869beb888ba93e7e173d3bdfe0f1152d928fc2a1d19df6dca1cde63`) · [Release notes & icon](https://github.com/sahiil95/pulsemap/releases/tag/latest-test)
- **Upstream PR build (`46903bb`):** [PR #242 Checks](https://github.com/fmctools/apps/pull/242/checks) *(awaits maintainer approval)*
- **FMC Store:** [fmc.tools/apps](https://fmc.tools/apps) *(available after [PR #242](https://github.com/fmctools/apps/pull/242) is merged)*

## Store Submission & Source
- **Pull Request:** [fmctools/apps#242](https://github.com/fmctools/apps/pull/242)
- **Fork:** [sahiil95/apps](https://github.com/sahiil95/apps) (`feat/pulsemap` branch, under `apps/pulsemap/`)

## Requirements
- Patched firmware and App Loader from [FMC Firmware](https://fmc.tools/firmware) (Watch 3 Pro builds are currently emulator-only)
- **Vela for Android** — specifically [Abdalrahman's V-Maps Android build](https://github.com/abdalrahmanmamdouh2004-svg/V-Maps/releases/tag/V-Maps) (`N`/`G`/`O` nearby streets and `n1H`/`n1W` Home/Work shortcuts). In Vela: **Settings > Nav device > CMF watch test**, pick the watch, and turn on **Show navigation on the watch**.
