# Kinarium

<img src="assets/kinarium-icon.png" alt="Kinarium" width="56" />

Kinarium is a Chromium extension (MV3) that puts interactive 2D companions on webpages, paired with a built-in 3-pane Sprite Studio for creating and editing multi-action pets. The main source repo is private while it is in development, so demos, screenshots, and progress notes live here.

Live page: https://fierur.github.io/kinarium-showcase/

## Demos & Screenshots

| Companion drag, drop & land | Click to Teleport + VFX |
| --- | --- |
| ![Companion demo](assets/hero-demo.gif) | ![VFX and Teleport demo](assets/vfx-teleport.gif) |

| Studio (Light) | Studio (Forest Dark) |
| --- | --- |
| ![Studio Light](assets/studio-light.png) | ![Studio Dark](assets/studio-dark.png) |

| Collection (6 built-in & shop pets) | Popup (Forest Dark) |
| --- | --- |
| ![Collection pets](assets/collection-pets.png) | ![Popup Dark](assets/popup-dark.png) |

## What it does

- **Webpage companion:** Runs inside a closed Shadow DOM with 2D Canvas rendering so it stays isolated from site styles. Detects major `div` blocks to stand on and climb, supports walk, cursor tracking (5-dir / 9-dir), grab, fall to land, head-pat reactions, and click triggers.
- **3-pane Sprite Studio:** Written in plain ES Modules with no frontend framework or build step. Includes visual grid slicing, background cleanup, Red/Blue Onion Skin, pixel X/Y controls with a slow 4-way stick, mouse-wheel horizontal Timeline scrolling, a 16:9 screen map for Teleport and VFX offsets, Forest Dark mode, and VI / EN switching.
- **Custom rules & bundles:** Export/import `.kinarium` pet files, chain animations with simple trigger rules (hold-grab, rapid clicks, random idle), sync across accounts, and share pets in the community tab.

## Roadmap

- [x] **Early Prototype:** Corner companion pet, popup toggle, per-site hide list, collection view, and part-based builder.
- [x] **Multi-Action & Surface Interaction:** Sprite Sheet Studio (`Idle`, `Walk`, `Looking`, `Grab`, `Climb`), automatic `div` surface climbing, background removal and manual cleanup, `.kinarium` export/import, and account/community sharing.
- [x] **Effects & Advanced Animation:** `Fall -> Land` chaining, head-pat reaction, Onion Skin, multi-file frame merge/insert, custom loop ranges (`X-Y`), interaction rules, VFX layer with 16:9 screen map, and mid-clip Teleport.
- [x] **3-Pane Studio, Dark Mode & VI/EN *(Current)*:** Redesigned 3-pane workspace, Forest Dark theme synced with Popup, mouse-wheel horizontal Timeline scrolling, and VI/EN language switch.
- [ ] **AI Generation *(Next)*:** Multi-action sprite generation presets (Chibi and Padoru) flowing straight into Studio.
- [ ] **v1.0.0 Launch**

## Links

- Live page: https://fierur.github.io/kinarium-showcase/
- GitHub: https://github.com/Fierur
