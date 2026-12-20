<div align="center">

<img src="assets/leica_logo.png" alt="Leica LUX" width="84" />

# Leica LUX for Android (`LUX Optic`)

**Authentic Leica Color Science · 21 Leica Looks · 13 Optical Lens Simulations · Native Rust + Camera2 Engine**

[![Version](https://img.shields.io/badge/Version-v1.15.0-E20613?style=for-the-badge)](CHANGELOG.md)
[![Android](https://img.shields.io/badge/Android-8.0%2B%20(API%2026)-1B1B1E?style=for-the-badge&logo=android&logoColor=white)](#installation)
[![Architecture](https://img.shields.io/badge/ABI-arm64--v8a-1B1B1E?style=for-the-badge)](#requirements)
[![LUTs](https://img.shields.io/badge/3D%20LUTs-28%20Authentic%2017%C2%B3-1B1B1E?style=for-the-badge)](#leica-looks-21-presets)
[![Website](https://img.shields.io/badge/Blog-underdarkosole.blogspot.com-E20613?style=for-the-badge)](https://underdarkosole.blogspot.com)

<br />

[**Download Latest APK (`v1.15.0`)**](lux-optic-v1.15.0-public.apk) · [**Full Changelog**](CHANGELOG.md) · [**Installation Guide**](#installation) · [**Author Blog**](https://underdarkosole.blogspot.com)

</div>

---

## Overview

**Leica LUX for Android (`LUX Optic`)** brings the signature Leica shooting experience, authentic 3D LUT color grading, optical lens simulations, manual exposure controls, and classic Leica Frames to Android smartphones — engineered natively in **Rust** with direct **Android Camera2** multi-lens hardware access and a fluid **120Hz** viewfinder.

> **Note:** This repository distributes **official compiled public APK releases**, documentation, and changelogs only.

---

## Preview

<div align="center">

<img src="assets/lenses_banner.png" alt="Leica Lenses Digitally Reinterpreted" width="100%" />

<br /><br />

<table>
  <tr>
    <td align="center">
      <img src="assets/ui_preview.png" alt="Leica LUX Viewfinder UI" width="300" /><br />
      <sub><strong>120Hz Viewfinder &amp; Manual Controls</strong></sub>
    </td>
    <td align="center">
      <img src="assets/sample_leica_frame.jpg" alt="Captured with Leica LUX Frame" width="300" /><br />
      <sub><strong>Sample Shot · Leica Brass + Black Leica Frame</strong></sub>
    </td>
  </tr>
</table>

</div>

---

## Key Features

| Category | Capabilities |
| :--- | :--- |
| **Color Science** | **21 Leica Looks** powered by **28 embedded `17³` 3D LUTs** (Color, Monochrome, and Artist Looks) with per-Look remembered **Intensity**, **Contrast (`-50..+50`)**, **Grain**, **Bloom**, **Halation**, and **Monochrome Color Filters** (Yellow, Orange, Red, Green, Blue). |
| **Leica Lenses** | **13 optical lens simulations** in **Aperture Mode** (`26mm` to `135mm`) with variable f-stop depth-of-field bokeh, optical character, highlight bloom, and vignetting. |
| **Camera2 Engine** | Automatic multi-lens discovery (**UltraWide / Main / Telephoto + Front**), **smooth hardware zoom glide**, **120Hz GPU crossfade** across physical sensors, Hardware ISP 12.5MP/50MP capture, plus **4–6 frame RAW MFNR burst** with **Directional Hamilton-Adams demosaic** & **10-bit DNG export**. |
| **Manual Controls** | Full **ISO**, **Shutter Speed**, **Manual Focus** (with red Focus Peaking), **White Balance (Kelvin)**, **EV Compensation**, **AE/AF Lock**, **Horizon Level**, **Perspective Control**, and live **RGB/Luminance Histogram**. |
| **Frames & Gallery** | Orientation-aware **Portrait & Landscape** capture with authentic **Leica Frames** (`White`, `Black`, `Clear`, and 35mm `Film` with horizontal top/bottom sprockets on landscape shots), `LG1056` anti-aliased typography, full **EXIF metadata**, **Persistent In-App Gallery**, non-destructive **Recompose**, and press-and-hold **Before/After Original** compare. |

---

## Leica Looks (21 Presets)

<details open>
<summary><strong>Click to expand full list of 21 Leica Looks</strong></summary>

### Color (14)
`Leica Standard` · `Leica Vivid` · `Leica Natural` · `Leica Bleach` · `Leica Chrome` · `Leica Cine` · `Leica Classic` · `Leica Contemporary` · `Leica Eternal` · `Leica Brass` · `Leica Pure` · `Leica Silver` · `Leica Teal` · `Leica 1960s`

### Monochrome (5 — Supports Yellow / Orange / Red / Green / Blue Color Filters)
`Leica Monochrome Natural` · `Leica B&W High Contrast` · `Leica Blue` · `Leica Selenium` · `Leica Sepia`

### Artist Looks (2 — Dual-LUT Blend Controls)
- **Greg Williams** — Filmic Tri-X 400 monochrome grade with **Contrast / Sepia** slider
- **Steve McCurry** — Expressive documentary color palette with **Soft / Classic** slider

</details>

---

## Leica Lenses (13 Optical Simulations)

<details>
<summary><strong>Click to expand all 13 Aperture Mode Lenses</strong></summary>

| Group | Lenses |
| :--- | :--- |
| **Wide** | `i-Solaris 26 f/1.5` · `Summilux-M 28 f/1.4 ASPH.` · `Summilux-M 35 f/1.4 ASPH.` |
| **Standard** | `i-Solaris 40 f/1.5` · `Noctilux-M 50 f/0.95 ASPH.` · `Leica I Model A 50 f/3.5` |
| **Tele** | `Noctilux-M 75 f/1.25 ASPH.` · `Summilux-M 90 f/1.5 ASPH.` · `Thambar-M 90 f/2.2` · `i-Summilux-M 100 f/1.5 ASPH.` · `i-Summicron-M 120 f/2.0 ASPH.` · `i-Thambar-M 120 f/2.8` · `APO-Telyt-M 135 f/3.4` |

</details>

---

## Requirements

- **OS:** Android **8.0 (API 26)** or newer (tested up to Android 15 / HyperOS)
- **CPU:** **64-bit ARM (`arm64-v8a`)**
- **Graphics:** OpenGL ES **3.0+**
- **Camera:** Android Camera2 API (multi-camera UW/Tele auto-detected where permitted by device vendor)

---

## Installation

1. Download **`lux-optic-v1.15.0-public.apk`** from this repository or the [Releases](../../releases) page.
2. Open the APK on your Android phone (enable *Install unknown apps* if prompted).
3. Launch **Leica LUX** and grant **Camera** permission.
4. All captured photos are permanently saved to **`DCIM/Leica LUX/`** and also stay accessible in the in-app **Gallery** for post-shot **Recompose** and **Leica Frame** editing.

---

## Changelog

Every release and improvement is documented in [**CHANGELOG.md**](CHANGELOG.md).

---

## Privacy & Local Processing

- **100% On-Device Photo Processing:** All image processing, 3D LUT grading, RAW MFNR, Leica Frames, and EXIF injection run locally on your device — your photos are never uploaded anywhere.
- Visit **[underdarkosole.blogspot.com](https://underdarkosole.blogspot.com)** for photography guides, updates, and feedback.

---

## Show your support

Please ⭐️ this repository if this project helped you!

---

<div align="center">

Crafted by **sama@darKonsole**
[underdarkosole.blogspot.com](https://underdarkosole.blogspot.com)

</div>
