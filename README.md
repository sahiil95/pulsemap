# PulseMap

A Google Maps Night Mode–inspired live street-map navigation app for **CMF Watch 3 Pro** and **CMF Watch Pro 2**, built for the [fmc.tools](https://fmc.tools/apps) ecosystem and powered by the **Vela `n1` BLE protocol**.

## Features
- **Circular 4-color Google Maps–style pin icon**: white circular badge with faint pastel streets, ground shadow, diagonal red/amber/green/blue teardrop pin, and white inner aperture with blue navigation arrow
- **Google Maps Night Mode map & route**: slate-blue night canvas (`#212B38`), dark streets (`#141B24` / `#3C4A5D`), bold 512-point route (`N`/`G`/`O` nearby streets + `B`/`R`/`E` validation) in deep/bright blue (`#153E7E` / `#4C9AFF`) with larger white forward chevrons ahead of the puck, and seamless red teardrop destination pin
- **True alpha-blended heading beam & drop shadows**: read-modify-write `AlphaSurface` blending on both the SRAM strip compositor and full-frame test renderer for the larger translucent blue heading beam (`r=62`), curved header/sheet shadows, enlarged puck (`r=23`), and floating controls
- **Larger full-bleed curved top maneuver header** (`136 px` tall; emerald `#0E8149`, amber `#C26401` `< 100 m`, red `#D93025` off-route) with large stroke-9 SDF vector turn arrows clear of the top 30 px status bar, `46 px` Bold distance / `28 px` unit, `24 px` road name, and bold attached **Then** follow-up turn pill
- **Larger floating controls & zoom indicator**: rotating red/white compass FAB (`r=30`), speed limit sign (`r=26`, `21 px` Bold), larger scale bracket (`h=40`), and 6 clear zoom pips (`0..=5`, active `#4C9AFF`)
- **Larger curved dark bottom ETA sheet** (`#1E2329`, `y=330`) with `4 px` mint-green route-progress bar, grab handle, hero `46 px` mint-green ETA (`#6DD58C`) · `28 px` remaining distance, and `24 px` orientation caption
- **Flicker-free zoom**: 8-row SRAM `STRIP` compositing via `Api::pixels`, crown coalescing, and `50 ms` frame pacing (`130,052 B` image, `1,020 B` below the 128 KiB limit)
- **Clean dark launcher & arrived state**: larger 4-color circular pin emblem (`r=42`) with big **`n1H` / `n1W` Home & Work pills** (`172×68`), and haloed arrived destination pin with bold **Done** pill

## Download
- **Direct test build (`a8c761a`, enlarged Google Maps Night Mode UI):** [Download `pulsemap.wp2app`](https://github.com/sahiil95/pulsemap/releases/download/latest-test/pulsemap.wp2app) (131,176 B, SHA-256: `11be36c7c6750885b53fd444cf7da6f570bed81e4aa8097f9b95bacd032ddd57`) · [Release notes & icon](https://github.com/sahiil95/pulsemap/releases/tag/latest-test)
- **Upstream PR build (`a8c761a`):** [PR #242 Checks](https://github.com/fmctools/apps/pull/242/checks) *(awaits maintainer approval)*
- **FMC Store:** [fmc.tools/apps](https://fmc.tools/apps) *(available after [PR #242](https://github.com/fmctools/apps/pull/242) is merged)*

## Store Submission & Source
- **Pull Request:** [fmctools/apps#242](https://github.com/fmctools/apps/pull/242)
- **Fork:** [sahiil95/apps](https://github.com/sahiil95/apps) (`feat/pulsemap` branch, under `apps/pulsemap/`)

## Requirements
- Patched firmware and App Loader from [FMC Firmware](https://fmc.tools/firmware) (Watch 3 Pro builds are currently emulator-only)
- **Vela for Android** — specifically [Abdalrahman's V-Maps Android build](https://github.com/abdalrahmanmamdouh2004-svg/V-Maps/releases/tag/V-Maps) (`N`/`G`/`O` nearby streets and `n1H`/`n1W` Home/Work shortcuts). In Vela: **Settings > Nav device > CMF watch test**, pick the watch, and turn on **Show navigation on the watch**.
