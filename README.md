# XCD Lens FOV Comparator

**Live tool → [jlnevill.github.io/XCD-Lens-FOV-Comparator-tool](https://jlnevill.github.io/XCD-Lens-FOV-Comparator-tool/)**

A browser-based field-of-view comparator for the **Hasselblad XCD** lens lineup on the **X2D / X2D II** (43.8 × 32.9 mm sensor, 0.79× crop factor).

Pick any combination of the 19 current XCD lenses. The tool shows how their framing compares as a top-down angle wedge, as nested frames at a chosen subject distance, or as framelines drawn on your own photo. It also gives a table of horizontal, vertical and diagonal FOV for each lens. Zooms can be set to any point in their range, and every view recalculates for six sensor crop ratios.

The tool is a single self-contained HTML file. There's nothing to install and no account, and once the page has loaded it works offline, so you can check a kit's coverage in the field without signal.

---

## Features

- **All 19 current XCD lenses**, grouped by series (V, P, E and the original generation), each with its own colour.
- **Zoom sliders** for the 20-35E, 35-100E and 35-75: every view follows the exact focal length you set.
- **Six crop ratios**: 4:3 native, 3:2, XPan 65:24, 1:1, 5:4 and 16:9. All are fitted inside the native sensor area, as the in-camera and Phocus crop guides are.
- **Three views:**
  - **Angle Wedge**: a top-down fan of each lens's horizontal FOV, labelled in degrees.
  - **Scene Overlay**: each lens's frame at a subject distance from 1 to 50 m, with its width × height in metres and an optional 1.75 m human figure for scale.
  - **Image Overlay**: upload or drag in your own photo, enter the focal length it was shot at, and framelines for every selected lens are drawn on it. A mask option darkens everything outside the tightest frame. A sample photo is preloaded.
- **Computed optics table**: focal length, full-frame equivalent, maximum aperture, filter thread, and H / V / D FOV for the active crop.
- **Kit presets**: Japan Trio (25V / 38V / 90V), Zoom Core (25V / 35-100E), Full V-Series and Wide Compare (21 / 25V / 28P / 20-35E), plus Clear All.

## Using it

1. Open the [live site](https://jlnevill.github.io/XCD-Lens-FOV-Comparator-tool/), or download `index.html` and open it in any modern desktop or mobile browser.
2. Tick lenses in the **Lens Select** panel, or tap a preset.
3. Choose a **crop ratio** from the dropdown at the top of the panel.
4. Switch between **Angle Wedge**, **Scene Overlay** and **Image Overlay**. Your lens selection is kept across all three views.

The included [User Guide (PDF)](XCD_FOV_Comparator_User_Guide.pdf) walks through every control.

## Method

Field of view is calculated as

```
FOV = 2 · atan( crop_dimension / (2 × focal_length) )
```

using the active crop's width, height or diagonal. Full-frame equivalents use the 0.79× crop factor.

Where Hasselblad's measured effective focal length differs from the marketing name, the tool uses the measured value: for example, the 45P is 46.2 mm, the 65E is 64.7 mm and the 35-100E is 36–97 mm. These were cross-checked against Hasselblad's published FOV table and match it to within rounding. In the Image Overlay, framelines are scaled by *shot-at focal length ÷ lens focal length* and then fitted to the active crop. This means a longer lens's frame always sits exactly inside a wider lens's frame.

### Lens data used

| Lens | Series | Focal length used | FF equiv | Aperture | Filter |
|---|---|---|---|---|---|
| XCD 3.2-4.5/20-35E | E | 20–35 mm | 16–28 mm | f/3.2–4.5 | 77 mm |
| XCD 2.8-4/35-100E | E | 36–97 mm | 28–77 mm | f/2.8–4 | 86 mm |
| XCD 1.7/65E | E | 64.7 mm | 51 mm | f/1.7 | 82 mm |
| XCD 2.5/25V | V | 25 mm | 20 mm | f/2.5 | 72 mm |
| XCD 2.5/38V | V | 38 mm | 30 mm | f/2.5 | 72 mm |
| XCD 2.5/55V | V | 55 mm | 43 mm | f/2.5 | 72 mm |
| XCD 2.5/90V | V | 90 mm | 71 mm | f/2.5 | 72 mm |
| XCD 4/28P | P | 28 mm | 22 mm | f/4 | 72 mm |
| XCD 4/45P | P | 46.2 mm | 36 mm | f/4 | 62 mm |
| XCD 3.4/75P | P | 75 mm | 59 mm | f/3.4 | 72 mm |
| XCD 4/21 | Original | 21.8 mm | 17 mm | f/4 | 77 mm |
| XCD 3.5/30 | Original | 31 mm | 24 mm | f/3.5 | 77 mm |
| XCD 3.5/45 | Original | 45 mm | 36 mm | f/3.5 | 67 mm |
| XCD 2.8/65 | Original | 65 mm | 51 mm | f/2.8 | 67 mm |
| XCD 1.9/80 | Original | 80.5 mm | 64 mm | f/1.9 | 77 mm |
| XCD 3.2/90 | Original | 90 mm | 71 mm | f/3.2 | 67 mm |
| XCD 3.5/120 Macro | Original | 120 mm | 95 mm | f/3.5 | 77 mm |
| XCD 2.8/135 | Original | 133 mm | 105 mm | f/2.8 | 77 mm |
| XCD 3.5-4.5/35-75 | Original | 35.9–73.1 mm | 28–58 mm | f/3.5–4.5 | 77 mm |

### Limitations

These figures are geometric approximations. Real lenses have field curvature, distortion and focus breathing, which the simulator does not model, so treat the results as a framing guide rather than a measurement.

## Repository contents

| File | Purpose |
|---|---|
| `index.html` | The complete tool: HTML, CSS, JavaScript and the embedded sample photo, in one file |
| `XCD_FOV_Comparator_User_Guide.pdf` | Six-page user guide |
| `LICENSE` | Apache License 2.0 |

## Running locally

No build step is needed:

```bash
git clone https://github.com/jlnevill/XCD-Lens-FOV-Comparator-tool.git
open XCD-Lens-FOV-Comparator-tool/index.html
```

The page loads the Space Grotesk and JetBrains Mono fonts from Google Fonts. Offline it falls back to system fonts and everything else still works.

## License

Released under the [Apache License 2.0](LICENSE). The tool is offered as-is. I hope you find it useful!

*This is an independent project, not affiliated with or endorsed by Hasselblad. Hasselblad, XCD and X2D are trademarks of their respective owner.*
