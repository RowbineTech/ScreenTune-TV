<p align="center">
  <img src="screenshots/tv_feature_1280x720.png" alt="ScreenTune — TV Picture Calibration" width="760" />
</p>

# ScreenTune for Android TV & Google TV

**ScreenTune** is a guided, offline TV picture calibration app for **Android TV, Google TV, and Fire TV**. It replaces confusing YouTube test videos with plain-English instructions, brand-adapted TV menu names, and side-by-side **"What Good Looks Like"** visual examples on every screen.

> **[Download Latest Release (v1.0.0 APK)](https://github.com/RowbineTech/ScreenTune-TV/releases/latest)** &nbsp;|&nbsp; [![Support on Ko-fi](https://img.shields.io/badge/Support%20on-Ko--fi-FF5E5B?style=flat&logo=ko-fi&logoColor=white)](https://ko-fi.com/rowbine)

---

## Features

- **Brand-Specific TV Menu Names:** Pick **TCL, LG, Samsung, Sony, Hisense, or Generic** so every step tells you the exact slider to adjust (and warns you before touching the wrong one—like *Brightness* vs. *Black Level / Shadow Detail*).
- **SDR — Standard TV (12 Guided Steps):**
  - Pre-Flight Baseline Checklist
  - 1-Pixel Overscan & Aspect Ratio Check
  - Black Level / Near-Black PLUGE Bars (Pulsing, Steady & APL-Anchor variants)
  - Contrast / White Clipping (25% OLED-safe window + Full-Screen White)
  - Sharpness 1px & 2px Edge-Halo Grids
  - Colour & Tint (SMPTE Blue-Only Bars, RGB Saturation Clipping without a filter, and Skin-Tone Swatches)
  - 21-Step Greyscale Ramp & Gamma 1.8–2.6 Visual Match Tiles
  - Colour Temperature Neutral Grey Fields
  - Screen Uniformity & Dirty Screen Effect (5%–50% grey)
  - Smooth Gradients & Dead/Stuck Pixel Screens
  - 24p vs. 60p Motion Judder & Stutter Test
  - Audio Lip-Sync Flash/Beep & Left/Right Stereo Speaker Check
- **HDR10 — 10-bit PQ / BT.2020 (7 Guided Steps):** Bundled 10-bit HEVC test clips that switch your TV into its native **HDR10** picture mode (Near-Black Floor, 1000-nit & 4000-nit Highlight Clipping, HDR Sharpness, BT.2020 Colour Saturation, 21-Step PQ Greyscale, and 10-bit Gradients).
- **Dolby Vision — Profile 8.1 (5 Guided Steps):** Bundled Profile 8.1 clips that trigger your TV's native **Dolby Vision** picture mode, scoped to the adjustments Dolby Vision lets you tune (Picture Mode, Black Level, Sharpness, Colour Sanity Check, and Colour Temperature).
- **1-Button Clean View:** Press **OK** to hide the guide card completely so nothing interferes with dark patterns or your TV's picture menu. Press **▼** to move the guide card to any edge of the screen.
- **4 Studio Themes:** *Studio Dark*, *Midnight Slate*, *Warm Cinema*, and *High Contrast* (live test patterns always remain neutral dark for accurate eye adaptation).
- **100% Offline & Private:** Zero ads, zero tracking, zero network permissions. [Privacy Policy](https://rowbinetech.github.io/screentune-privacy/).

---

## Screenshots

| Home Screen | Pre-Flight Checklist |
| :---: | :---: |
| ![Home](screenshots/01_home_screentune.png) | ![Pre-Flight](screenshots/02_preflight_checklist.png) |

| 1:1 Overscan Check | Contrast Clipping |
| :---: | :---: |
| ![Overscan](screenshots/03_overscan_1to1.png) | ![Contrast](screenshots/04_contrast_clipping.png) |

| Sharpness Grid | Colour & Tint (SMPTE) |
| :---: | :---: |
| ![Sharpness](screenshots/05_sharpness_grid.png) | ![Colour](screenshots/06_color_smpte_bars.png) |

| Native HDR10 Trigger | Native Dolby Vision Trigger |
| :---: | :---: |
| ![HDR10](screenshots/07_hdr10_mode.png) | ![Dolby Vision](screenshots/08_dolby_vision_mode.png) |

---

## Installation

1. Download **ScreenTune-v1.0.0.apk** from the [Releases](https://github.com/RowbineTech/ScreenTune-TV/releases/latest) page.
2. **On Android TV / Google TV / Fire TV:** Sideload via **Downloader**, a USB drive, or **ADB**:
   ``bash
   adb install -r ScreenTune-v1.0.0.apk
   ``
3. Launch **ScreenTune** from your TV's Apps row.

### Remote Controls
- **OK / Select** — Hide or show the guide card
- **◀ / ▶** — Previous or next calibration step
- **▲** — Switch pattern variant (e.g., 1000-nit vs. 4000-nit, SMPTE vs. RGB Clipping)
- **▼** — Move the guide card (Bottom → Top → Left → Right)
- **BACK** — Return to Home

*Note: HDR10 and Dolby Vision modes require a TV or streaming device with hardware HDR10 / Dolby Vision decoding support.*

---

## Support ScreenTune

ScreenTune is free, offline, and ad-free. If it helped you dial in your TV picture, consider leaving a tip:

[![Support on Ko-fi](https://img.shields.io/badge/Buy%20me%20a%20coffee%20on-Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/rowbine)
