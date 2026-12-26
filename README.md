# MedEnhance Dashboard

Interactive web dashboard implementing the 5-step **MedEnhance** medical image enhancement and linear algebra workflow:

1. **Upload Medical Image** — Drag & drop any MRI, CT, or X-ray image (PNG/JPG/WebP/BMP), or pick from built-in synthetic scans (**Chest X-Ray**, **Brain MRI**, **Abdomen CT**).
2. **Matrix Representation** — Interactive `8×8` pixel intensity heatmap (`A`, `B`, or `B − A`) with NumPy-style array preview; click anywhere on the scan to inspect that region.
3. **Mathematical Transformation** — Real-time contrast (`α`), brightness (`β`), gamma (`γ`), invert toggle, rank pivot tolerance (`ε`), quick presets, active formula display, and copyable equivalent NumPy code.
4. **Matrix Properties & Rank–Nullity Theorem** — Exact Gaussian elimination with partial pivoting on a resampled `16×16` to `48×48` matrix showing `rank(M)`, `nullity(M)`, stacked bars, and live verification of `rank(M) + nullity(M) = n`.
5. **Display, Compare & Export** — Interactive **Split Slider**, **Side-by-Side**, and **`|B − A|` Difference Map** views, dual intensity histogram with hover tooltips, and **PNG / CSV / JSON** downloads.

## Run Locally

```bash
node server.js
```

Then open `http://localhost:8765`.
(Or simply open `index.html` directly in any modern browser — all processing runs locally in the browser with no backend required.)

## Live Demo (GitHub Pages)

Once GitHub Pages is enabled in **Settings → Pages** (`main` / `/ (root)`), the dashboard is served at:
- https://basireddydurgakoushikreddy-coder.github.io/med-/
