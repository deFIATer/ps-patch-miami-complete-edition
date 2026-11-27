# ps-patch-miami-complete-edition

A single merged XML patch file (`PPSA38500.xml`) for **PS Patch System** that combines community patches for **Grand Theft Auto VI (GTA 6)** into one convenient file.

- **Supported Title IDs:** `PPSA01547`, `PPSA29660`, `PPSA38500`
- **Target ELF:** `eboot.bin`
- **App Version:** `01.002.001` & `mask` (version-agnostic pattern patches)

## Included Patches (19 total)

### By @Criminal (`01.002.001`)
- **60 FPS** (`v1.0`) — Requires a 120 Hz display and 120 Hz forced on in the PS Patch System/Manager settings menu.
- **PS5 Pro uses PS5 preset** (`v2.0`) — Improves FPS for PS5 Pro users.

### By [ZiZc3](https://github.com/ZiZc3/VI-Patch/) (`01.002.001`)
- **No Vignette** (`v1.0`) — Removes the dark corners when driving fast or aiming.
- **No depth of field** (`v1.0`) — Turns off the depth of field blur, so the background stays sharp.
- **Skip intro logos** (`v1.0`) — Skips the Rockstar logo movie at startup.
- **Weather fix** (`v1.0`) — Fixes weather getting stuck on sunny days in `01.002.001` (restores rain, storms, fog, and seasons).
- **No clothing** (`v1.0`) — Hold D-pad Down + press R3 to toggle clothes off/on.
- **No clothing (Nearby NPCs)** (`v2.0`, *by deFIATer / ZiZc3*) — Hold D-pad Left + press R3 to toggle clothes off/on for nearby NPCs (within 25m using true world coordinates, up to 16 NPCs). Works standalone and alongside `No clothing`.
- **Mandy replaces Lucia** (`v1.0`) — Play as Mandy instead of Lucia, with her own face and default outfit (works with new games and loaded saves).

### By [emporeoo](https://github.com/emporeoo/miami) (`mask`)
- **60 FPS Unlock** (`v1.0`) — Experimental. Targets 60 FPS (16.67 ms min timestep).
- **1080p Internal Resolution** (`v1.0`) — 1920x1080 internal at 4K output.
- **900p Internal Resolution** (`v1.0`) — 1600x900 internal at 4K output.
- **720p Internal Resolution** (`v1.0`) — 1280x720 internal at 4K output.
- **First Person Toggle (Triangle + Circle)** (`v1.1`) — Experimental. Press Triangle + Circle in-game to toggle first/third person (keep Touchpad bound to Map).
- **Low Screen-Space Shadow Samples** (`v1.0`) — Experimental. Forces minimum screen-space shadow samples.
- **Reduced Moving Traffic (75% Multiplier)** (`v1.0`) — Experimental. Reduces moving traffic to 75% (parked cars unchanged).
- **Disable Vignette** (`v1.0`) — Removes dark screen edges by zeroing vignette intensity.
- **Low Local Shadows** (`v1.0`) — Experimental. Forces lowest local-shadow quality tier.
- **Low Volumetric Lighting** (`v1.0`) — Experimental. Forces lowest volumetric-lighting preset.

## Repository Structure

- `PPSA38500.xml` — Complete merged patch file with all 19 patches.
- `Criminal/Criminal_PPS.xml` — Original patches by @Criminal.
- `ZiZc3/ZiZc3_PPS.xml` — Original patches by ZiZc3.
- `emporeoo/emporeoo_PPS.xml` — Original patches by emporeoo.

## Usage

1. Download `PPSA38500.xml` from the root of this repository.
2. Place it in your **PS Patch System** patches directory.
3. Enable only the patches you want in the patch manager.

> **Note on conflicting patches:** Do **not** enable conflicting patches at the same time:
> - Choose **only one** 60 FPS patch (`60 FPS` *or* `60 FPS Unlock`).
> - Choose **only one** vignette patch (`No Vignette` *or* `Disable Vignette`).
> - Choose **only one** internal resolution preset (`1080p`, `900p`, *or* `720p`).

## Credits

All credit for creating the individual patches goes to their respective authors:

- **ZiZc3** — https://github.com/ZiZc3/VI-Patch/
- **@Criminal**
- **emporeoo** — https://github.com/emporeoo/miami
