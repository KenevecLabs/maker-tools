<p align="center"><img src="docs/img/banner.png" alt="Kenevec Maker Tools" width="100%"></p>

<p align="center">
<b>Free, offline 3D-printing utilities.</b> Small, fast, no account, no ads, nothing uploaded.<br>
<a href="https://github.com/KenevecLabs/maker-tools/releases/latest"><b>Download v1.0</b></a> ·
<a href="https://keneveclabs.github.io/maker-tools/"><b>Use them in your browser</b></a> ·
<a href="https://payhip.com/b/XJxLk"><b>Get Toolkit Pro</b></a>
</p>

---

## Standalone Pro utilities

For makers who need a deeper workflow than the free calculators, we now offer two independent offline tools.

| Tool | What it adds |
|---|---|
| **[Print Pricing Pro v2 — $9](https://payhip.com/b/EB7nt)** | Multi-unit batch estimates, quantity discounts, saved fee profiles, quote comparisons, CSV export, and an editable Excel workbook. |
| **[FitLab Pro — $9](https://payhip.com/b/fdaGg)** | Multi-point measured hole/shaft calibration, clearance risk estimates, batch planning, and exportable fit reports. Experimental calibration STLs are digitally checked, not physically print-tested. |

Both are separate commercial downloads; the free tools in this repository remain MIT-licensed and unchanged. See the product pages for screenshots and complete feature details. Pricing results are estimates, and all planned fits require real-world verification for non-safety-critical workshop use.

## The tools

| | Tool | What it does |
|---|---|---|
| <img src="docs/img/bed-mesh-heatmap.gif" width="300"> | **[Bed Mesh Heatmap](https://keneveclabs.github.io/maker-tools/bed-mesh-heatmap.html)** | Paste the mesh from Klipper (`BED_MESH_OUTPUT`) or Marlin (`G29 T` / `M420 V`). See where the bed is high and low as a heatmap plus a 3D view, and get plain advice: which corner screw to turn, which way, and by how much. |
| <img src="docs/img/filament-drying-guide.gif" width="300"> | **[Filament Drying Guide](https://keneveclabs.github.io/maker-tools/filament-drying-guide.html)** | Pick a material, your room humidity and how long the spool has been out. You get a straight answer on whether to dry it, plus the dryer temperature and time, based on Prusa's and Bambu Lab's published tables. |
| <img src="docs/img/fit-calculator.gif" width="300"> | **[Tolerance & Fit Calculator](https://keneveclabs.github.io/maker-tools/fit-calculator.html)** | Press, snug, slip, running, print-in-place or bearing fits. Enter a size and get the exact hole or shaft to model, adjusted for nozzle, layer height, material and your printer's offset. |
| <img src="docs/cycloidal-drive-designer-1.png" width="300"> | **[Cycloidal Drive Designer](https://keneveclabs.github.io/maker-tools/cycloidal-drive-designer.html)** | New. Pick the ring pin count, pin circle, pin size and eccentricity. Get the reduction ratio, checks for undercut and crowded pins, an animated preview, and the disc outline (with output holes and bore) as SVG or DXF. Browser only for now. |
| <img src="docs/img/spool-estimator.gif" width="300"> | **[Filament Spool Estimator](https://keneveclabs.github.io/maker-tools/spool-estimator.html)** | Weigh the spool on a kitchen scale and pick the spool type. It tells you grams and metres left, and whether that's enough for your next print. |
| <img src="docs/img/print-seller-price-1.png" width="300"> | **[Print Seller Price](https://keneveclabs.github.io/maker-tools/print-seller-price.html)** | New in v1.1. Enter grams and print time from your slicer, pick where you sell (Etsy, eBay, Payhip, direct) and your target margin. You get the price to charge and the profit per sale after filament, power, failed prints, packaging and fees. |

## Download

| Tool | Windows | Mac | Linux |
|---|---|---|---|
| Bed Mesh Heatmap | [download](https://github.com/KenevecLabs/maker-tools/releases/download/v1.0.1/Kenevec-Bed-Mesh-Heatmap-Lite-Windows.zip) | [download](https://github.com/KenevecLabs/maker-tools/releases/download/v1.0.1/Kenevec-Bed-Mesh-Heatmap-Lite-Mac.zip) | [download](https://github.com/KenevecLabs/maker-tools/releases/download/v1.0.1/Kenevec-Bed-Mesh-Heatmap-Lite-Linux.zip) |
| Filament Drying Guide | [download](https://github.com/KenevecLabs/maker-tools/releases/download/v1.0.1/Kenevec-Filament-Drying-Guide-Lite-Windows.zip) | [download](https://github.com/KenevecLabs/maker-tools/releases/download/v1.0.1/Kenevec-Filament-Drying-Guide-Lite-Mac.zip) | [download](https://github.com/KenevecLabs/maker-tools/releases/download/v1.0.1/Kenevec-Filament-Drying-Guide-Lite-Linux.zip) |
| Tolerance & Fit Calculator (v1.0.2) | [download](https://github.com/KenevecLabs/maker-tools/releases/download/v1.0.1/Kenevec-Fit-Calculator-Lite-Windows.zip) | [download](https://github.com/KenevecLabs/maker-tools/releases/download/v1.0.1/Kenevec-Fit-Calculator-Lite-Mac.zip) | [download](https://github.com/KenevecLabs/maker-tools/releases/download/v1.0.1/Kenevec-Fit-Calculator-Lite-Linux.zip) |
| Filament Spool Estimator | [download](https://github.com/KenevecLabs/maker-tools/releases/download/v1.0.1/Kenevec-Spool-Estimator-Lite-Windows.zip) | [download](https://github.com/KenevecLabs/maker-tools/releases/download/v1.0.1/Kenevec-Spool-Estimator-Lite-Mac.zip) | [download](https://github.com/KenevecLabs/maker-tools/releases/download/v1.0.1/Kenevec-Spool-Estimator-Lite-Linux.zip) |
| Print Seller Price | [download](https://github.com/KenevecLabs/maker-tools/releases/latest/download/Kenevec-Print-Seller-Price-Lite-Windows.zip) | [download](https://github.com/KenevecLabs/maker-tools/releases/latest/download/Kenevec-Print-Seller-Price-Lite-Mac.zip) | [download](https://github.com/KenevecLabs/maker-tools/releases/latest/download/Kenevec-Print-Seller-Price-Lite-Linux.zip) |

Each download is a small zip (about 1.5–2.5 MB) holding one app file. There's no installer.

- **Windows:** unzip and run the `.exe`. The apps are new and not code-signed yet, so SmartScreen may show *"Windows protected your PC"*. Click **More info → Run anyway**.
- **Mac:** unzip, then right-click the `-mac_universal` file → **Open** (first time only). It runs on Intel and Apple Silicon.
- **Linux:** unzip, `chmod +x` the `-linux_x64` file, and run it.
- **No install at all:** use the [browser versions](https://keneveclabs.github.io/maker-tools/).

## Lite vs Pro

These Lite tools are free forever under the MIT licence. **Kenevec Maker Toolkit Pro** puts everything in one app and adds the features that save you time every week:

| | Lite (free) | Toolkit Pro |
|---|:---:|:---:|
| Bed Mesh Heatmap: heatmap, 3D view, screw advice | ✅ | ✅ |
| Saved mesh history, before/after compare, levelling walkthrough, printable report | | ✅ |
| Filament Drying Guide: core materials | ✅ | ✅ |
| Extra materials, your own presets, built-in drying timer | | ✅ |
| Fit Calculator: all fit types | ✅ | ✅ |
| Gear Train Finder: 1-2 stages, top 10, copy | ✅ | ✅ + 3 stages, CSV, history |
| Calibration wizard (learns your printer's offset), exportable fit table | | ✅ |
| Cycloidal Drive Designer: ratio, checks, preview, SVG + DXF | ✅ | ✅ |
| Spool Estimator: grams/metres left | ✅ | ✅ |
| Spool inventory, low-filament alerts, cost per print job | | ✅ |
| Print Seller Price: price + profit for one platform | ✅ | ✅ |
| Every platform side by side, saved product catalog, CSV + printable price list | | ✅ |
| 3D Print Price Calculator | | ✅ |
| All tools in one window, data saved on your computer | | ✅ |
| Free updates as new tools are added | ✅ | ✅ |

<p align="center"><a href="https://payhip.com/b/XJxLk"><b>→ Get Kenevec Maker Toolkit Pro</b></a></p>

## Screenshots

<img src="docs/img/bed-mesh-heatmap-1.png" width="49%"> <img src="docs/img/filament-drying-guide-1.png" width="49%">
<img src="docs/img/fit-calculator-1.png" width="49%"> <img src="docs/img/spool-estimator-1.png" width="49%">

## Notes

- Everything runs locally. Nothing you paste or type leaves your computer.
- The numbers are practical FDM starting points. Always confirm with one test print.
- Desktop apps are built with [Neutralinojs](https://neutralino.js.org) (MIT).
- Made by **Kenevec Labs** with an AI-assisted workflow, checked by a human.

## More from Kenevec

[Payhip store](https://payhip.com/Kenevec) · [Toolkit Pro on itch.io](https://keneveclabs.itch.io/maker-toolkit-pro) · [Kenevec Arcade on itch.io](https://keneveclabs.itch.io) · [@KenevecLabs on GitHub](https://github.com/KenevecLabs)

## Licence

[MIT](LICENSE) © 2026 Kenevec Labs
