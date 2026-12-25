<div align="center">
  <img src="assets/kinarium-icon.png" alt="Kinarium Emblem" width="88" />
  <h1>Kinarium</h1>
  <p><strong>Zero-Framework Browser Companion Engine &amp; 3-Pane Sprite Studio (Chromium MV3)</strong></p>

  <p>
    <img alt="Platform" src="https://img.shields.io/badge/Platform-Chromium%20MV3-243a31?style=flat-square" />
    <img alt="Frontend" src="https://img.shields.io/badge/Frontend-Vanilla%20ES%20Modules-4a7052?style=flat-square" />
    <img alt="Backend" src="https://img.shields.io/badge/Backend-Node.js%20%2B%20SQLite%20%2B%20SSE-385c45?style=flat-square" />
    <img alt="Status" src="https://img.shields.io/badge/Status-v0.9.11--dev%20(Pre--release)-b58a2d?style=flat-square" />
  </p>

  <p>
    <a href="https://fierur.github.io/kinarium-showcase/">Live Landing Page</a> ·
    <a href="#devlog--roadmap">YouTube Devlog</a> ·
    <a href="#architecture">Architecture</a> ·
    <a href="#tech-stack--metrics">Tech Stack</a>
  </p>
</div>

> **Closed-Source Notice:** Kinarium is a commercial Chromium extension in active development (`v0.9.11-dev`). Source code is kept in a private repository. This public repository serves as an engineering case study and product showcase. A technical walkthrough and live demo are available during interviews.

*Tóm tắt nhanh: Kinarium là tiện ích mở rộng Chromium (MV3) mang nhân vật hoạt hình tương tác lên mọi trang web, đi kèm Studio tạo Sprite Sheet 3 vùng ngay trên trình duyệt. Toàn bộ mã nguồn được giữ ở repo riêng tư, đây là trang giới thiệu kỹ thuật dành cho nhà tuyển dụng và cộng đồng theo dõi devlog.*

---

## What is Kinarium?

**Kinarium** brings expressive, interactive 2D companions directly onto everyday websites without bloated frameworks or heavy runtimes. Users can adopt community pets or craft full multi-action characters inside a browser-native **3-pane Sprite Studio** inspired by Aseprite and PixelLab.

---

## Key Engineering Highlights

### 1. Isolated 2D Canvas Companion Engine (Shadow DOM)
- Runs inside a **closed Shadow DOM** to guarantee zero CSS leakage with host websites.
- Automatically detects major content `div` containers as walkable surfaces, supporting **walk, look-at-cursor (5-dir / 9-dir), mouse-grab, climb, fall, land**, and head-pat reactions.
- Includes **mid-animation Teleport** (origin frame to destination frame on a fixed or random coordinate) and a **synchronized VFX overlay canvas** with safe cancellation on interactive interrupts.
- Driven by a declarative **interaction rule engine** (hold-grab, rapid clicks, head-pat hold, chained transitions, random idle triggers, cooldowns).

### 2. Zero-Framework 3-Pane Sprite Studio
- Built with **pure Vanilla ES Modules** (no bundler, no React/Vue overhead) for instant loading and low memory footprint across Chrome and Edge.
- **Left Pane:** Grouped action sidebar with mini-thumbnails, frame counts, trigger badges, and `FX` / `TP` indicators.
- **Center Pane:** Persistent 60fps Live Sandbox (`Light / Dark` checkerboard, `X/Y` center axes, Idle scale ghost, Red/Blue `Onion Skin`), playback controls, and a horizontally scrollable **Timeline** with wheel-scroll support.
- **Right Pane (4-Tab Inspector):** Visual crop grid & margins, CIELAB + Sobel background removal, server-side AI background cleanup (`ISNet-Anime`), manual Erase/Heal/Keep brush, pixel-level X/Y offset + slow 4-way joystick, custom loop ranges, and a **16:9 screen simulator map** for Teleport & VFX placement.
- Ships with **Warm Cream / Forest Dark** themes and lightweight **VI / EN** bilingual switching synced across Studio and Popup.

### 3. Full-Stack Backend, Security & Admin Console
- **Node.js 24 + SQLite** API supporting accounts, Google OAuth, community publishing, reporting, notifications, and **SSE realtime sync**.
- **Isolated Admin Web Console** hardened with **TOTP 2FA**, CSRF protection, strict CSP headers, brute-force rate limiting, and time-limited suspension appeals.
- **Server-side Pro gating** prevents client-side DevTools bypasses on advanced Studio features (`loopRange`, per-frame VFX sync, AI tools).

### 4. Automated Cross-Browser E2E Testing
- Automated **Chrome & Edge** runtime smoke tests via **Chrome DevTools Protocol (CDP)** covering extension loading, auth, Studio workflows, companion physics, VFX/Teleport lifecycles, Dark Mode, and i18n.

---

## Architecture

```mermaid
flowchart LR
    Web["Host Webpage (DOM / div layout)"] --> Engine["Shadow DOM Companion Engine (2D Canvas + VFX)"]
    Popup["Extension Popup (Theme & VI/EN Sync)"] --> Store["chrome.storage.local"]
    Studio["3-Pane Sprite Studio (Vanilla ES Modules)"] --> Store
    Store --> Engine
    Studio --> API["Node.js 24 API + SQLite + SSE Realtime"]
    API --> AI["AI Services (ISNet-Anime / Generation)"]
    Admin["Isolated Admin Console (TOTP 2FA + CSRF)"] --> API
    CDP["Automated CDP E2E Suite (Chrome & Edge)"] --> Studio
```

---

## Tech Stack & Metrics

| Layer | Technology / Approach | Highlight |
| --- | --- | --- |
| Extension Runtime | Chromium MV3, Vanilla ES Modules | 0 frontend frameworks, 0 build step |
| Rendering & Physics | HTML5 2D Canvas, Closed Shadow DOM | 60fps sprite loop, VFX layer, `div` ledge climbing |
| Image Processing | CIELAB + Sobel Edge Guard, WebP/PNG export | Client-side cleanup + optional server ISNet-Anime |
| UI / UX | Semantic CSS Tokens, Inline SVG Icons | Forest Dark Mode + VI/EN `WeakMap` i18n |
| Backend | Node.js 24, SQLite, Server-Sent Events | Server-side Pro validation & realtime sync |
| Security & Admin | Separate Admin Console, TOTP 2FA, CSP | CSRF tokens, rate limiting, appeal workflow |
| Verification | `node --test` + Headless Chrome/Edge CDP | Automated unit & cross-browser runtime checks |

---

## Media & Screenshots

| Live Companion (`div` Grab / Fall / Land) | Mid-Clip Teleport & VFX Overlay |
| --- | --- |
| ![Live Companion Demo](assets/hero-demo.gif) | ![VFX and Teleport Demo](assets/vfx-teleport.gif) |

| 3-Pane Studio (Warm Cream Light) | 3-Pane Studio (Forest Dark) |
| --- | --- |
| ![3-Pane Studio Light](assets/studio-light.png) | ![3-Pane Studio Dark](assets/studio-dark.png) |

*All showcase media uses Kinarium's original **Mầm (Sprout)** mascot.*

---

## Devlog & Roadmap

- **Devlog #1:** First companion prototype, basic animation states, and webpage surface walking *(YouTube link placeholder)*
- **Devlog #2:** Multi-Action Studio, VFX overlay, mid-animation Teleport, and 3-pane redesign *(YouTube link placeholder)*

### Upcoming Milestones
- [x] **v0.9.x Core Engine:** Multi-action actor runtime, `div` climb/fall/land, interaction rules, VFX 16:9 map, Teleport
- [x] **v0.9.11-dev Studio Polish:** Aseprite-inspired 3-pane workspace, Forest Dark Mode, concise copy tooltips, VI/EN i18n
- [ ] **AI Pipeline Phase:** Style presets (**Multi-Action Chibi** & **2-Action Padoru Mini**), character reference locking, direct Studio import
- [ ] **v1.0.0 Launch:** Cloud deployment, production billing, community moderation pipeline, and Chrome Web Store release

---

## Contact

- **Author:** Fierur
- **GitHub:** [github.com/Fierur](https://github.com/Fierur)
- **Live Showcase:** [fierur.github.io/kinarium-showcase](https://fierur.github.io/kinarium-showcase/)
- **Email / LinkedIn:** *(update before sending CV)*
