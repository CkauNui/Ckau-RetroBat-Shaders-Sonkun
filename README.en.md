# RetroBat Shaders — Sonkun (standalone)

[Русский](README.md) | **English**

A standalone adaptation of the **Sonkun CRT Guest Advanced HD** shader presets for **RetroBat**, with ready-made shader sets that pick the right preset for each system automatically.

The pack does not depend on RetroBat or RetroArch updates: all presets live in `sonkunC`, and every shader they need lives in its own `crtC` folder. RetroBat's stock `crt` folder and other shaders are neither used nor modified.

<img width="1848" height="830" alt="shaders-prew" src="https://github.com/user-attachments/assets/30871712-168c-40ae-90b0-93eeed1cd508" />

*Left: no shader. Right: a Sonkun preset.*

## Versions used

| Component | Version | Source |
|---|---|---|
| Sonkun presets | **12-16-2026** (New Version Release) | [Sonkun's thread on the libretro forums](https://forums.libretro.com/t/new-sonkun-crt-guest-advanced-hd-presets-thread/39091) |
| guest.r shaders (CRT Guest Advanced) | **2026-12-08 r1** (`crt-guest-advanced-2026-12-08-release1`) | [guest.r's thread on the libretro forums](https://forums.libretro.com/t/new-crt-shader-from-guest-crt-guest-advanced-updates/25444) |
| `crt-resswitch-glitch-koko`, `sgenpt-mix`, `uborder` (bezel-reflections shader and two textures) | [libretro/slang-shaders](https://github.com/libretro/slang-shaders), commit `3f4b8a3` (2026-12-13) | [Repository](https://github.com/libretro/slang-shaders) |

> All rights to the presets belong to **Sonkun**, to the CRT Guest Advanced shaders to **guest.r**, and to uborder, `crt-resswitch-glitch-koko` and `sgenpt-mix` to their authors. This repository only changes paths inside the `.slangp` files and adds RetroBat shader sets. See the original sources for the licenses of the original shaders.

## What was changed compared to the originals

- In Sonkun's presets the paths were rewritten from `crt/...`, `dithering/...`, `bezel/...` to `crtC/...`, so they no longer depend on same-named folders in RetroBat/RetroArch.
- `crtC` holds only what the presets need: 43 files (32 from the guest.r 2026-12-08 release, the rest from libretro/slang-shaders, plus uborder's `.inc` includes).
- Presets and shaders are unchanged in content; only the paths differ.
- 9 RetroBat shader sets with per-system preset selection were added.

## Contents

```
emulators/retroarch/shaders/shaders_slang/
├─ sonkunC/
│  ├─ standard-presets/   432 presets (shadow-mask / slot-mask / aperture-grille × curved / flat × 1080p / 1440p / 4k)
│  └─ uborder-presets/    216 presets with a bezel and reflections (× 1080p / 1440p / 4k)
└─ crtC/                  guest.r shaders + koko + sgenpt-mix + uborder (43 files)

system/shaders/configs/
├─ sonkun 1080p auto / sonkun 1080p auto + curved / sonkun 1080p auto + uborder
├─ sonkun 1440p auto / sonkun 1440p auto + curved / sonkun 1440p auto + uborder
└─ sonkun 4K auto    / sonkun 4K auto + curved    / sonkun 4K auto + uborder
```

## Installation

1. If you installed a previous version, delete `shaders_slang\sonkunC` and `shaders_slang\crtC`.
2. Extract the archive into the RetroBat root: the `emulators\` and `system\` folders merge with the existing ones.
3. In RetroBat: **Select → Advanced system/game settings → Shader set** → pick a set.

For the presets use `Vulkan` (or `GLcore`) and set "Output dynamic range" to Full (Sonkun's recommendations).

## Shader sets

The rules are the same in every set; only the resolution and screen type change:

| Preset | Systems |
|---|---|
| **02 composite** (`default`) | default: 8/16-bit consoles, computers, 4th generation and older |
| **04 s-video** | 5th/6th generation and CD-based consoles: PlayStation 1/2, Saturn, N64/64DD, Dreamcast, GameCube, 3DO, their `-jp/hack` variants and others |
| **05 rgb** | arcade: MAME, FBNeo, Neo Geo, CPS1–3, Naomi/Atomiswave, Model 1–3, Namco, System 32, etc.; handhelds: Game Boy/Color/Advance, DS, Game Gear, etc. |

All sets use the `slot-mask` mask and the `u` region. For systems that run in the standalone ares emulator, an `ares:` line with the same preset is added. You can edit the system list and presets by hand in `system\shaders\configs\<set>\rendering-defaults.yml` (the key is the system's `<name>` from `es_systems.cfg`).

| Set | Screen | Presets |
|---|---|---|
| `sonkun 1080p / 1440p / 4K auto` | flat | `standard-presets/slot-mask/flat-screen/...` |
| `... auto + curved` | curved | `standard-presets/slot-mask/curved-screen/...` |
| `... auto + uborder` | bezel with reflections | `uborder-presets/slot-mask/...` |

## `+ uborder` sets

For the `+ uborder` sets you must set in RetroBat: <br/>
**Select → Advanced system/game settings → Game aspect ratio = Full** <br/>
otherwise the bezel gets squeezed into an area with the game's own proportions and the picture is cropped. This is Sonkun's requirement from the 12-16-2026 release notes. It is best to turn integer scaling off as well.


## Credits

- **Sonkun** — the wonderful shader presets.
- **guest.r** — CRT Guest Advanced shaders.
- The authors of `uborder`, `crt-resswitch-glitch-koko` and `sgenpt-mix`, the libretro and RetroBat teams.
