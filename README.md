# 🌈 ChromaLab — The Color Universe

> **The only color tool you'll ever need.** Pick, convert, contrast-check, simulate vision deficiencies, audit palettes, build gradients, and more — all in one dark, modern, single-file HTML app.

---

## ✨ Features

ChromaLab packs **11 full-featured color tools** into a single, dependency-free HTML file.

### 🎨 Color Picker
- Native color input with live preview
- Opacity, hue, saturation, and lightness sliders
- Instant output in **12 formats**: HEX, HEX8, RGB, RGBA, HSL, HSLA, HSV, CMYK, LAB, HWB, Android, Decimal
- Click any value to copy it instantly

### 🖌️ Palette Generator
- Generate palettes from any base color using 7 harmony modes:
  **Analogous**, **Complementary**, **Triadic**, **Tetradic**, **Split Complementary**, **Monochromatic**, **Random**
- One-click CSS variables export
- 6 hand-curated palettes included (Cosmic Night, Golden Hour, Minted, Ocean Depth, Desert Sand, Neon Pulse)

### 🌅 Gradient Studio
- Build **Linear**, **Radial**, and **Conic** gradients
- Dynamic color stops (add/remove up to 8 stops)
- Angle control for linear/conic gradients
- Live CSS output — copy with one click
- 12 hand-picked gradient presets

### 🔄 Color Converter
- Type any color in **any format** — it converts everything simultaneously
- Accepts: HEX, HEX8, RGB, RGBA, HSL, HSLA, HSV, raw RGB numbers
- Outputs 14 formats including **LAB**, **LCH**, **Swift UIColor**, **Android hex**, **float values**

### ♿ Contrast Checker
- WCAG 2.1 compliance checker — AA and AAA levels
- Checks: Normal Text, Large Text, UI Components
- Live preview showing exactly how the text appears
- Instant pass/fail badges for all 5 WCAG criteria

### 👁️ Color Blindness Simulator *(new)*
- Simulate any palette through **8 types** of color vision deficiency:
  Deuteranopia, Protanopia, Tritanopia, Deuteranomaly, Protanomaly, Tritanomaly, Achromatopsia, Achromatomaly
- Uses real **CVD transformation matrices** (not a cheap greyscale filter)
- Add up to 10 custom colors, or load a sample palette
- Side-by-side grid view of all simulations at once

### 🔧 Accessible Color Finder *(new)*
- Pick any background color and get **8 pre-vetted accessible foreground suggestions**, ranked by contrast ratio
- Shows WCAG level (AA / AAA) for each suggestion
- **Auto-Fix button** — instantly picks the highest-contrast accessible foreground
- Displays relative luminance for both colors
- One-click color swap

### 🔬 UI Color Audit Matrix *(new)*
- Add up to 12 brand/UI colors and generate a **full N×N contrast matrix**
- Every foreground × background combination is checked and color-coded:
  - 🟢 AAA (≥7.0), 🟣 AA (≥4.5), 🟡 AA Large (≥3.0), 🔴 Fail (<3.0)
- Summary stats: total pairs, pass counts, AA pass rate
- Click any cell to copy its contrast ratio

### 🎡 Color Wheel & Harmonies
- Interactive color wheel — click to pick any hue
- Renders **Complementary**, **Analogous**, **Triadic**, **Tetradic**, **Split** harmonics
- Click any harmonic swatch to copy its hex value

### 🌓 Tints, Shades & Scales
- Full **tint**, **shade**, and **tone** ladders (10 steps each) from any base color
- **Tailwind-style numbered scale** (50–950) generated from your color
- Click any swatch to copy

### 🏷️ Named CSS Colors
- All **148 CSS named colors** in a searchable, scrollable grid
- Filter by name or hex value
- Click any chip to copy the hex code

---

## 🚀 Getting Started

ChromaLab is a **zero-dependency, single HTML file**. No npm install, no build step, no server.

```bash
# Option 1 — just open it
open chromalab.html

# Option 2 — serve it locally
npx serve .
# or
python -m http.server 8080
```

Then visit `http://localhost:8080/chromalab.html` in your browser.

---

## 🗂️ File Structure

```
chromalab/
├── chromalab.html        # The entire app — HTML + CSS + JS, single file
└── README.md             # This file
```

---

## 🛠️ Tech Stack

| Layer | Tech |
|-------|------|
| Structure | HTML5 |
| Styling | CSS3 (custom properties, grid, flexbox, animations) |
| Logic | Vanilla JavaScript (ES6+) |
| Fonts | [Syne](https://fonts.google.com/specimen/Syne), [DM Mono](https://fonts.google.com/specimen/DM+Mono), [Instrument Serif](https://fonts.google.com/specimen/Instrument+Serif) via Google Fonts |
| Dependencies | **None** |

All color math (HEX↔RGB↔HSL↔LAB↔CMYK, CVD matrices, luminance, contrast ratios) is implemented from scratch in vanilla JS.

---

## 🔢 Color Formats Supported

| Format | Example |
|--------|---------|
| HEX | `#7c6af7` |
| HEX8 (with alpha) | `#7c6af7ff` |
| RGB / RGBA | `rgb(124, 106, 247)` |
| HSL / HSLA | `hsl(249, 88%, 69%)` |
| HSV | `hsv(249, 57%, 97%)` |
| CMYK | `cmyk(50%, 57%, 0%, 3%)` |
| LAB | `lab(50, 33, -63)` |
| LCH | `lch(50, 71, 297)` |
| CSS HWB | `hwb(249 40% 3%)` |
| Android | `0xFF7C6AF7` |
| Swift UIColor | `UIColor(red:0.486, green:0.416, blue:0.969, alpha:1)` |
| Float | `(0.4863, 0.4157, 0.9686)` |
| Decimal | `8154871` |

---

## ♿ Accessibility Notes

ChromaLab was built with a focus on **helping you design accessibly**. The Contrast Checker, A11y Finder, Color Blindness Simulator, and Color Audit tools are all aligned with [WCAG 2.1 guidelines](https://www.w3.org/TR/WCAG21/):

- **AA Normal Text** — contrast ratio ≥ 4.5:1
- **AA Large Text** — contrast ratio ≥ 3.0:1 (18pt or 14pt bold)
- **AAA Normal Text** — contrast ratio ≥ 7.0:1
- **AAA Large Text** — contrast ratio ≥ 4.5:1
- **UI Components / Graphical Objects** — contrast ratio ≥ 3.0:1

---

## 📋 Keyboard & UX Tips

- **Click any color value** to copy it to your clipboard
- **Click any swatch** in grids and matrices to copy its hex
- **Hover palette swatches** to expand them and see the color code
- **Load presets** in the Blindness Simulator and Audit tools to get started quickly
- The nav bar is **horizontally scrollable** on smaller screens

---

## 🙌 Credits

Built as a portfolio project. All color science implementations are based on:
- [IEC 61966-2-1 (sRGB standard)](https://www.color.org/sRGB.xalter) for linearization
- [WCAG 2.1 relative luminance formula](https://www.w3.org/TR/WCAG21/#dfn-relative-luminance)
- [Machado et al. CVD simulation matrices](https://www.inf.ufrgs.br/~oliveira/pubs_files/CVD_Simulation/CVD_Simulation.html) for color blindness
- [CIE 1976 L\*a\*b\* color space](https://en.wikipedia.org/wiki/CIELAB_color_space) for LAB conversion

---

## 📄 License

MIT — use it, fork it, build on it.

---

<p align="center">Made with 🎨 by a developer who got tired of switching between 11 different color websites.</p>
