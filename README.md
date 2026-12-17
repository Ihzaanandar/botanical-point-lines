# 🌸 Botanical Point Lines

> **Interactive 3D generative flower gallery built with Three.js, custom GLSL shaders, and 125,000+ luminous point-line particles.**

[![Three.js](https://img.shields.io/badge/Three.js-r164-000000?style=flat-square&logo=threedotjs)](https://threejs.org/)
[![WebGL](https://img.shields.io/badge/WebGL-GLSL%20Shaders-990000?style=flat-square&logo=webgl)](https://www.khronos.org/webgl/)
[![Zero Dependencies](https://img.shields.io/badge/Build-Zero%20Build%20Step-2ea44f?style=flat-square)](#quick-start)
[![Responsive](https://img.shields.io/badge/Mobile%20%26%20Desktop-Adaptive%20FPS-blue?style=flat-square)](#performance--responsiveness)

**Botanical Point Lines** is a zero-dependency, single-file WebGL generative art experience. Starting from floating cosmic dust and an intimate opening message, each bloom weaves itself out of tens of thousands of glowing fiber-like line segments—complete with fuzzy petal edges, botanical gradients, thread-like motion streaks, and gentle wind sway.

---

## ✨ Features

- **8 Procedural 3D Flower Generators** (pure mathematics, zero external images or 3D models):
  - **Lily** — 6 recurved pointed petals, dark base spots, arching stamens, and unopened buds
  - **Rose** — Fibonacci spiral layers with cupped petals and velvet crimson-to-blush gradients
  - **Spider Lily** — Narrow ruffled scarlet petals with sweeping, extra-long stamens
  - **Sunflower** — Two-layer golden petals and a Fibonacci golden-angle (`137.5°`) seed disk
  - **Tulip** — Semi-closed goblet cup petals in warm coral-apricot tones
  - **Lavender** — Upright stems topped with dense whorls of violet florets
  - **Hydrangea** — Lush spherical clusters of four-petal florets shifting from cobalt blue to purple
  - **Mixed Bouquet** — Curated 3D arrangement combining multiple species on converging stems
- **GPU-Accelerated Morphing & Streak Trails** — Vertex shader `easeInOutCubic` interpolation, curl-like thread swirl, and lagged tail vertices for luminous silk-thread streaks.
- **Seamless Interruption** — Switch flowers rapidly mid-transition; particles morph smoothly from their exact in-flight positions.
- **Interactive Controls** — Orbit, zoom, subtle 3D mouse repulsion, auto-rotate toggle, and one-click **PNG screenshot export**.
- **Accessible & Motion-Aware** — Full keyboard navigation (`1`–`8`, `←` / `→`) and automatic support for `prefers-reduced-motion`.

---

## 🚀 Quick Start

No bundler, no `npm install`, and no build step required.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Ihzaanandar/botanical-point-lines.git
   cd botanical-point-lines
   ```
2. **Run locally:**
   - Open `index.html` with **VS Code Live Server**, **or**
   - Start any static server:
     ```bash
     npx serve .
     # or
     python -m http.server 5500
     ```
3. Open `http://localhost:5500` in your browser.

---

## 🎮 Controls

| Input | Action |
| --- | --- |
| **Click / Tap pill buttons** | Morph particles into the selected flower |
| **Drag / Touch drag** | Orbit around the 3D bouquet |
| **Scroll / Pinch** | Zoom in and out |
| **Keys `1` – `8`** | Jump directly to a flower |
| **`←` / `→` Arrow keys** | Previous / next flower |
| **Mouse hover** | Gently repels nearby particles |
| **Bottom-right buttons** | Toggle auto-rotation & save PNG |

---

## ⚡ Performance & Responsiveness

Designed to run smoothly at 60 FPS across phones, tablets, laptops, and ultrawide monitors:

- **Smart Device Tiering**: Automatically scales particle count (`48k` / `76k` / `125k`) and pixel ratio based on hardware concurrency, memory, and screen size.
- **Zero-GC Procedural Generation**: Reusable `Matrix4`, `Vector3`, and typed-array buffers with idle background pre-warming (`requestIdleCallback`) and an in-memory buffer cache.
- **Adaptive FPS Guard**: Monitors frame pacing and gracefully lowers pixel ratio if FPS dips on lower-end GPUs.
- **Mobile-First Ergonomics**: Adaptive camera framing on portrait/landscape orientation changes, safe-area inset support, and horizontal swipeable controls.

---

## 🛠️ Tech Stack

- **Three.js (`r164`)** via ES Module `importmap` & `OrbitControls`
- **Custom GLSL Vertex & Fragment Shaders** (`THREE.LineSegments` with `AdditiveBlending`)
- **Vanilla HTML5 / CSS3 / ES2022** in a single portable `index.html`

---

## 🎨 Customization

Want to personalize the opening message? Edit the `.welcome-text` block in `index.html`:

```html
<p class="welcome-text">
  “Hello, these flowers are for you.<br />
  Maybe another day, I can give you real flowers again.”
</p>
```

---

## 📄 License

Distributed under the **MIT License**. Feel free to fork, customize, and share!
