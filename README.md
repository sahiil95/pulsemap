# PulseMap

A Samsung Galaxy Watch-inspired, anti-aliased live street-map navigation app for **CMF Watch 3 Pro** and **CMF Watch Pro 2**, built for the [fmc.tools](https://fmc.tools/apps) ecosystem and powered by the **Vela `n1` BLE protocol**.

## Features
- **Anti-aliased Samsung Galaxy Watch UI** built on `cmf-wp2-ui` (no chunky pixel-grid edges)
- **Baked Liberation Sans typography** (4-bit antialiased `L`, `MB`, `M`, `S` fonts) + **single-pass SDF vector maneuver signs**
- **Seamless curved roads & glowing dual-layer route** using Vela Android / `v-maps` `N`/`G`/`O` nearby street geometry and **512-point** `B`/`R`/`E` route validation with destination pin
- **Outer route-progress arc** wrapping the circular AMOLED bezel rim
- True **Heading-Up (`H`) / North-Up (`N`)** rotation with orbiting north marker and 3D two-tone directional chevron puck
- Color-coded floating **next-turn pill** (emerald / amber / red off-route / blue arrived), **speed limit badge**, auto-sized **scale bar**, and centered **ETA pill**
- Rotating **crown zoom** (6 scales: 1–12 m/px) and **`n1H` / `n1W` Home & Work shortcuts**
- Stack-safe embedded design: `MODEL`, `BUF`, and 12-row `STRIP` live in `static mut` off the 8 KiB watch stack (`122,540 B` image, ~8.5 KiB below the 128 KiB limit) with flicker-free single-write `Api::pixels` compositing and crown coalescing

## Download
- **Direct test build (`0caee6a`, zoom flicker fix):** [Download `pulsemap.wp2app`](https://github.com/sahiil95/pulsemap/releases/download/latest-test/pulsemap.wp2app) (123,628 B) · [Release notes & icon](https://github.com/sahiil95/pulsemap/releases/tag/latest-test)
- **Upstream PR build (`0caee6a`):** [PR #242 Checks](https://github.com/fmctools/apps/pull/242/checks) *(awaits maintainer approval)*
- **FMC Store:** [fmc.tools/apps](https://fmc.tools/apps) *(available after [PR #242](https://github.com/fmctools/apps/pull/242) is merged)*

## Store Submission & Source
- **Pull Request:** [fmctools/apps#242](https://github.com/fmctools/apps/pull/242)
- **Fork:** [sahiil95/apps](https://github.com/sahiil95/apps) (`feat/pulsemap` branch, under `apps/pulsemap/`)

## Requirements
- Patched firmware and App Loader from [FMC Firmware](https://fmc.tools/firmware) (Watch 3 Pro builds are currently emulator-only)
- **Vela for Android** with the CMF Watch link enabled
