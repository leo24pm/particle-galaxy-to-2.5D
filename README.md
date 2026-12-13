<div align="center">

# ✨ Particle Galaxy to 2.5D — Interactive Image-to-3D WebGL Particle System

**Turn any photo into a 1.2-million-star interactive 2.5D/3D particle galaxy directly in your browser — powered by Three.js, WebGL shaders, and client-side Depth Anything V2 AI.**

[![Try It Live](https://img.shields.io/badge/Try_It_Live-Open_Web_App-00c8ff?style=for-the-badge&logo=googlechrome&logoColor=white)](https://leo24pm.github.io/particle-galaxy-to-2.5D/)
[![Single HTML File](https://img.shields.io/badge/Zero_Build-Single_HTML_File-ff6b9d?style=for-the-badge)](#how-it-works)
[![AI 3D Depth](https://img.shields.io/badge/In--Browser_AI-Depth_Anything_V2-8a63ff?style=for-the-badge)](#how-it-works)
[![License: MIT](https://img.shields.io/badge/License-MIT-2ecc71?style=for-the-badge)](LICENSE)

**[🚀 Launch Live Demo → https://leo24pm.github.io/particle-galaxy-to-2.5D/](https://leo24pm.github.io/particle-galaxy-to-2.5D/)**

</div>

---

## Overview

**Particle Galaxy to 2.5D** is a lightweight, zero-backend **Three.js & WebGL particle visualizer** that morphs up to **1.2 million glowing galaxy stars** into an interactive **2.5D/3D depth-extruded sculpture** of any image you upload.

Using **Depth Anything V2 Base** running locally inside your browser via **Transformers.js v3** (WebGPU with automatic WebAssembly fallback), the app estimates monocular 3D depth on-device — no server, no API keys, and your photos never leave your phone or computer.

---

## Key Features

- **Up to 1,200,000 Interactive WebGL Star Particles** — Switch smoothly between **400,000**, **800,000**, and **1,200,000** stars in real time with zero-clipping GPU split and merge transitions.
- **100% Client-Side AI Depth Estimation (`Depth Anything V2 Base`)** — Runs inside a background **Web Worker** using `q4f16` on WebGPU (or `q8` on WASM) so the 60fps starfield and live countdown never freeze.
- **Calculation-Paced Hermite Morphing** — Stars start gathering from the spiral galaxy immediately on upload and seamlessly lock into the AI depth map with continuous speed and acceleration.
- **Instant `2.5D` vs. `Original` Mode** — Toggle smoothly between a sculpted 2.5D/3D volumetric star relief and a crisp flat 2D star photo.
- **Realistic Starfield Scintillation** — 30%–70% of stars independently dim (0%–100% brightness) over random `0.1–5.0s` durations and fade curves on the GPU.
- **Desktop & Mobile Friendly** — Drag & drop or tap **Upload**, orbit freely without resetting your viewing angle, **pinch-to-zoom** on phones, and toggle **Pause / Play Spin** anytime.

---

## Controls

| Action | Desktop | Mobile |
|---|---|---|
| **Upload Photo** | Click **Upload** or Drag & Drop | Tap **Upload** |
| **Rotate 3D View** | Click & Drag | 1-Finger Drag |
| **Zoom In / Out** | Mouse Scroll | 2-Finger Pinch |
| **Change Density** | `400,000` / `800,000` / `1,200,000` | `400,000` / `800,000` / `1,200,000` |
| **Switch Depth Mode** | `2.5D` / `Original` | `2.5D` / `Original` |
| **Toggle Galaxy Spin** | `Pause Spin` / `Play Spin` | `Pause Spin` / `Play Spin` |

---

## How It Works (Tech Stack)

The entire application is contained in a single [index.html](index.html) (~55 KB) with no build step:

- **Three.js & Custom GLSL Shaders:** Pre-allocates `1,200,000` vertices once and uses `geometry.setDrawRange()` + `updateRange` for lag-free particle count switching and GPU-side morph interpolation.
- **3-Tier Isotropic Shuffle:** Distributes image pixels into three 400k tiers via a deterministic Fisher-Yates shuffle so `400k`, `800k`, and `1.2M` densities stay isotropic with zero zebra or Moiré patterns.
- **Unquantized 32-Bit Depth (`predicted_depth`):** Samples the raw `Float32Array` depth tensor from `onnx-community/depth-anything-v2-base` with gentle native smoothing and bilinear jittered lookup to eliminate 8-bit contour banding.
- **Privacy-First Local Execution:** Works offline-capable once cached on HTTPS/`localhost`, with an automatic main-thread fallback if opened directly via `file://`.

---

## Run Locally

### Option 1: Local HTTP Server (Recommended — enables Web Worker & model caching)
```bash
git clone https://github.com/leo24pm/particle-galaxy-to-2.5D.git
cd particle-galaxy-to-2.5D
python3 -m http.server 8080
```
Open **http://localhost:8080** in your browser.

### Option 2: Double-Click `index.html`
Download and double-click `index.html` directly (requires internet access to fetch Three.js, TWEEN.js, and the Depth Anything V2 weights from CDN/Hugging Face).

---

## FAQ

- **Are my uploaded photos sent to a server?** No — all image processing and AI depth estimation run 100% locally in your browser.
- **Does it work on iPhone and Android?** Yes — it automatically adapts inference resolution (`384px` on mobile, `518px` on desktop) and supports touch orbit and pinch-to-zoom.
- **Can I use this in my own project?** Yes, it is open-source under the [MIT License](LICENSE).

---

## Related Projects

- **[16-Color QR Code](https://github.com/leo24pm/16-color-qr-code)** — Pack up to **16 links** into a single colorful, phone-scannable QR code ([Live Demo](https://leo24pm.github.io/16-color-qr-code/)).

## License

Released under the [MIT License](LICENSE).
