# PulseMap

A Samsung Galaxy Watch (Wear OS Google Maps)–inspired live street-map navigation app for **CMF Watch 3 Pro** and **CMF Watch Pro 2**, built for the [fmc.tools](https://fmc.tools/apps) ecosystem and powered by the **Vela `n1` BLE protocol**.

## Features
- **Circular Wear OS–style app icon** with dark-mode streets, park/water blocks, blue route ribbon, red teardrop pin, and white/blue puck
- **Full-bleed curved top maneuver header** (green, amber `< 100 m`, red off-route) with crisp SDF vector turn icons, baked Liberation Sans fonts, road name, and attached **Then** follow-up turn badge (when Vela sends `after`/`after_m`)
- **Matte dark-mode streets & glowing blue 512-point route** (`N`/`G`/`O` nearby streets + `B`/`R`/`E` validation) with seamless sealed Bézier bends and red teardrop destination pin
- **Signature white circular navigation puck** with solid blue arrow and soft curved forward heading beam
- **Floating Material dark controls**: rotating red/white compass FAB (`H` / `N`), speed limit sign, and compact scale bracket
- **Curved dark bottom ETA sheet** with mint-green route-progress bar, grab handle, ETA · remaining distance, and live orientation label
- **Flicker-free zoom**: 8-row SRAM `STRIP` compositing via `Api::pixels`, crown coalescing, and `50 ms` frame pacing (`121,316 B` image, ~9.5 KiB below the 128 KiB limit)
- **`n1H` / `n1W` Home & Work shortcuts** on the dark launcher screen

## Download
- **Direct test build (`2043746`, circular icon + Galaxy Watch Maps UI):** [Download `pulsemap.wp2app`](https://github.com/sahiil95/pulsemap/releases/download/latest-test/pulsemap.wp2app) (122,404 B) · [Release notes & icon](https://github.com/sahiil95/pulsemap/releases/tag/latest-test)
- **Upstream PR build (`2043746`):** [PR #242 Checks](https://github.com/fmctools/apps/pull/242/checks) *(awaits maintainer approval)*
- **FMC Store:** [fmc.tools/apps](https://fmc.tools/apps) *(available after [PR #242](https://github.com/fmctools/apps/pull/242) is merged)*

## Store Submission & Source
- **Pull Request:** [fmctools/apps#242](https://github.com/fmctools/apps/pull/242)
- **Fork:** [sahiil95/apps](https://github.com/sahiil95/apps) (`feat/pulsemap` branch, under `apps/pulsemap/`)

## Requirements
- Patched firmware and App Loader from [FMC Firmware](https://fmc.tools/firmware) (Watch 3 Pro builds are currently emulator-only)
- **Vela for Android** — specifically [Abdalrahman's V-Maps Android build](https://github.com/abdalrahmanmamdouh2004-svg/V-Maps/releases/tag/V-Maps) (`N`/`G`/`O` nearby streets and `n1H`/`n1W` Home/Work shortcuts). In Vela: **Settings > Nav device > CMF watch test**, pick the watch, and turn on **Show navigation on the watch**.
