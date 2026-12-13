<div align="center">

# ✨ Particle Galaxy to 2.5D

**Turn any photo into a 1.2-million-star interactive 2.5D/3D galaxy — 100% in your browser.**

[![Try It Live](https://img.shields.io/badge/Try_It_Live-Open_App-00c8ff?style=for-the-badge&logo=googlechrome&logoColor=white)](https://leo24pm.github.io/particle-galaxy-to-2.5D/)
[![Single File HTML](https://img.shields.io/badge/Architecture-Single_HTML_File-ff6b9d?style=for-the-badge)](#how-it-works)
[![Client-Side AI](https://img.shields.io/badge/3D_Depth-Depth_Anything_V2-8a63ff?style=for-the-badge)](#how-it-works)
[![License: MIT](https://img.shields.io/badge/License-MIT-2ecc71?style=for-the-badge)](LICENSE)

**[🚀 Launch Live Demo → https://leo24pm.github.io/particle-galaxy-to-2.5D/](https://leo24pm.github.io/particle-galaxy-to-2.5D/)**

</div>

---

## Features

- **Up to 1,200,000 Twinkling Star Particles** — Switch smoothly between **400,000**, **800,000**, and **1,200,000** stars on the fly with zero-clipping local split & merge animations.
- **In-Browser AI 3D Depth (`Depth Anything V2 Base`)** — Automatically estimates 3D depth locally via **Transformers.js v3** (WebGPU `q4f16` with automatic WASM `q8` fallback) inside a background Web Worker. Your photos never leave your device.
- **Calculation-Paced Morphing** — Stars begin swirling and coalescing the instant you upload an image, then seamlessly lock into true 3D depth with continuous velocity once AI depth completes.
- **Instant `3D` / `Original` Toggle** — Morph smoothly between full 3D depth relief and a crisp flat 2D star photo.
- **Realistic Starfield Scintillation** — 30%–70% of particles independently dim and recover at random durations (`0.1–5.0s`) and curves on the GPU.
- **Desktop & Phone Ready** — Drag & drop or tap **Upload**, orbit freely (viewing angle never resets), pinch-to-zoom on mobile, and **Pause / Play Spin** anytime.

---

## How It Works

Everything lives inside a single [index.html](index.html) (~55 KB) with no build step or backend:

1. **GPU-Interpolated BufferGeometry:** Pre-allocates `1,200,000` vertices once and uses `setDrawRange` + `updateRange` so particle count switches never reallocate or drop frames.
2. **3-Tier Isotropic Shuffle:** Uploaded images are distributed into 3 spatially isotropic 400k tiers via a deterministic Fisher-Yates shuffle, avoiding grid/Moire/zebra artifacts while letting Tier 1 & 2 stars split directly from adjacent Tier 0 parents.
3. **Unquantized 32-Bit Depth:** Reads the raw `Float32Array` `predicted_depth` tensor from Depth Anything V2 in a Web Worker (with automatic main-thread fallback on `file://`), smoothed cleanly to eliminate 8-bit contour banding.
4. **Custom Additive Star Shader:** Renders each particle with a luminous white-hot core and soft radial halo, dynamically scaled to camera FOV and `devicePixelRatio`.

---

## Run Locally

### Option 1: Local Server (Recommended — enables Web Worker & model caching)
```bash
python3 -m http.server 8080
```
Open **http://localhost:8080** in your browser.

### Option 2: Double-Click
Double-click `index.html` directly — works standalone with automatic main-thread fallback (requires internet access to fetch Three.js, TWEEN.js, and the AI depth model).

---

## More Interactive Web Experiments

- **[16-Color QR Code](https://github.com/leo24pm/16-color-qr-code)** — Pack up to **16 links** into a single colorful, phone-scannable QR code ([Live Demo](https://leo24pm.github.io/16-color-qr-code/)).
