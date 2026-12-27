# PulseMap

A Samsung Galaxy Watch-inspired live street-map navigation UI for **CMF Watch 3 Pro** and **CMF Watch Pro 2**, built for the [fmc.tools](https://fmc.tools/apps) ecosystem and powered by the **Vela `n1` BLE protocol**.

## Features
- Dark AMOLED street map using Vela Android / `v-maps` `N`/`G`/`O` nearby street geometry
- **512-point** active route polyline (`B`/`R`/`E`) with received-point bitmask validation
- True **Heading-Up (`H`) / North-Up (`N`)** rotation with rotating directional puck tip
- Rotating crown zoom control across multiple metre-per-pixel scales
- Top floating next-turn banner with distance countdown, UTF-8 safe road name, and arrival/warning colors
- Bottom ETA pill and `n1H` / `n1W` Home and Work shortcuts
- Stack-safe embedded design: `MODEL` and `BUF` allocated in `static mut` to stay off the 8 KiB watch stack

## Download
- **Latest build (crash fix `8cec79f`):** [Store workflow run #651](https://github.com/fmctools/apps/actions/runs/52166679243) *(awaiting maintainer approval — once green, download `store-apps.zip`, unzip, and extract `pulsemap.wp2app`)*
- **FMC Store:** [fmc.tools/apps](https://fmc.tools/apps) *(available after [PR #242](https://github.com/fmctools/apps/pull/242) is merged)*

## Store Submission & Source
- **Pull Request:** [fmctools/apps#242](https://github.com/fmctools/apps/pull/242)
- **Fork:** [sahiil95/apps](https://github.com/sahiil95/apps) (`feat/pulsemap` branch, under `apps/pulsemap/`)

## Requirements
- Patched firmware and App Loader from [FMC Firmware](https://fmc.tools/firmware) (Watch 3 Pro builds are currently emulator-only)
- **Vela for Android** with the CMF Watch link enabled
