# Materials Plot｜材料數據繪圖工具

A browser tool for turning materials characterization data into journal-ready figures: XRD, Raman, UV–Vis, PL, and gas-sensing curves, or any XY data. It runs entirely in your browser and works offline, so your data never leaves your computer.

把 XRD、Raman、UV–Vis、PL、氣體感測等 XY 數據，直接畫成可投稿的圖。整個工具在瀏覽器裡執行、可離線使用，數據不會上傳。

**Live demo:** https://1109toro-prog.github.io/materials-plot/

![screenshot](screenshot.png)

## Features

**Import**
- Drag in `.csv`, `.txt`, `.xy`, `.xye`, `.dat`, `.ras` files, or paste columns straight from Excel / Origin
- Files with several Y columns become one series per column (headers are used as names)
- Decimal commas and semicolon-separated files are detected automatically

**Processing**
- Background removal: SNIP (good for peaks on an amorphous hump), linear, or subtract minimum
- Savitzky–Golay smoothing
- Normalization (max, min–max, area) and stacked offsets for comparing samples

**XRD tools**
- X axis as 2θ, d-spacing, or Q, with Cu / Mo / Co / Fe Kα or a synchrotron wavelength
- Automatic peak finding with a prominence threshold, or click a peak to label it with (hkl)
- Peak labels shift up automatically when they would overlap
- Reference stick patterns below the plot; type in peak lists or generate cubic P / I / F reflections from a lattice parameter
- Hover readout of 2θ and d-spacing; copy the peak table as TSV

**Figure output**
- Figure width set to journal sizes (8.5 cm single column, 11.5 cm, 17.5 cm double column); font size and line width in points, so what you see matches print
- Export SVG, PNG at 150 / 300 / 600 dpi, and the processed data as CSV
- Sub- and superscripts in names and labels: `CsPbBr_3`, `cm^{−1}`
- Presets for XRD, Raman, UV–Vis, PL, and gas sensing (R_g/R_a vs time)
- Box zoom, double-click to reset, undo / redo, settings remembered in the browser

## Usage

Open `index.html` (or the live demo) and drop in your data files. The demo patterns that load first are **synthetic**, generated in the page.

| Action | How |
|---|---|
| Zoom | Drag a box on the plot; double-click to reset |
| Label a peak | Switch to **Add label**, click near the peak (snaps to the local maximum) |
| Pick the series for labels and readout | Click its row in **Series** |
| Undo / redo | Buttons, or Ctrl/Cmd + Z, Ctrl/Cmd + Shift + Z |

## Quality checks

Tested with Playwright (import, zoom, labels, exports, mobile layout), axe-core (no accessibility violations in light and dark mode), Lighthouse (Performance 100, Accessibility 100, SEO 100), and the Impeccable design detector (no findings). Fonts (IBM Plex Sans, Spectral via Fontsource) are embedded, so no network requests are needed.

## Notes
- Built with help from Claude (Anthropic). Icons from [Lucide](https://lucide.dev) (ISC).
- Peak finding and background removal are quick visual tools, not a replacement for Rietveld refinement or profile fitting.

MIT License
