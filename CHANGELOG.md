# Changelog

All notable releases and features of **Leica LUX for Android (`LUX Optic`)**.

**Author:** `sama@darKonsole` · [underdarkosole.blogspot.com](https://underdarkosole.blogspot.com)

---

## [1.15.0] - 2026-12-20 — Initial Public Release

**APK:** `lux-optic-v1.15.0-public.apk` (`arm64-v8a`, Android 8.0+ / API 26+)

### Color Science & Leica Looks
- **21 Authentic Leica Looks** powered by **28 embedded `17³` 3D LUTs**:
  - **Color (14):** Standard, Vivid, Natural, Bleach, Chrome, Cine, Classic, Contemporary, Eternal, Brass, Pure, Silver, Teal, 1960s
  - **Monochrome (5):** Monochrome Natural, B&W High Contrast, Blue, Selenium, Sepia — all supporting **Yellow, Orange, Red, Green, and Blue Color Filters**
  - **Artist Looks (2):** **Greg Williams** (*Contrast / Sepia* dual-LUT blend) and **Steve McCurry** (*Soft / Classic* dual-LUT blend)
- **Look Fine-Tuning:** Per-Look remembered adjustments for **Intensity**, **Contrast (`-50..+50`)**, **Film Grain**, **Optical Bloom**, **Film Halation**, and **Monochrome Color Filters**.

### Optical Lens Simulations & Multi-Camera Engine
- **13 Leica Optical Lens Simulations** in **Aperture Mode** (`26mm`–`135mm`) including `i-Solaris 26`, `Summilux-M 28`, `Summilux-M 35`, `i-Solaris 40`, `Noctilux-M 50`, `Leica I Model A 50`, `Noctilux-M 75`, `Summilux-M 90`, `Thambar-M 90`, `i-Summilux-M 100`, `i-Summicron-M 120`, `i-Thambar-M 120`, and `APO-Telyt-M 135`.
- **Multi-Lens Camera2 Discovery:** Automatic detection of physical **UltraWide / Main / Telephoto + Front** cameras and device profile (`Build.MODEL`) across ARM64 Android devices.
- **Smooth Lens Transitions & 120Hz Viewfinder:** Hardware zoom glide on the same sensor, 120Hz GPU optical crossfade across physical sensors, and 4-core parallel live 3D LUT preview.
- **High-Resolution Still & RAW Pipeline:** Full-resolution Hardware ISP capture for Aperture & HEIF/JPEG/50MP modes, plus **4–6 frame RAW MFNR burst** with **Directional Hamilton-Adams demosaic**, sky-safe micro-contrast, and **10-bit DNG export** in RAW mode.
- **Full Manual Controls:** ISO, Shutter Speed, Kelvin White Balance, Manual Focus with red **Focus Peaking**, EV Compensation, AE/AF Lock, Horizon Level, Perspective Control, Aspect Ratios (`4:3`, `3:2`, `16:9`, `5:4`, `1:1`, `XPan`), Self-Timer, and live RGB/Luminance Histogram.

### Leica Frames, EXIF & Persistent Gallery
- **Orientation-Aware Portrait & Landscape Capture:** Automatic physical orientation detection so portrait and landscape photos, aspect ratios, and Leica Frames align upright.
- **Authentic Leica Frames:** `White`, `Black`, `Clear`, and 35mm `Film` (with horizontal top/bottom sprockets on landscape shots) rendered with anti-aliased `LG1056` typography, Leica Red Dot logo, and full **EXIF metadata** (`Make`, `Model`, `LensModel`, `FNumber`, `ExposureTime`, `ISO`, `FocalLengthIn35mmFilm`).
- **Persistent In-App Gallery:** Captured photos stay available in the in-app Gallery across restarts with non-destructive **Recompose**, **Leica Frame** editing, and press-and-hold **Before/After Original** compare.
