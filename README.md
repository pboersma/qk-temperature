# Temperature Visualizer

A **browser-based tool** for mapping temperatures onto thermal (or similar) images. Define reference points along a horizontal axis, place vertical temperature lines where you need them, crop to the region of interest, and export a clean image for reports or sharing.

No install, no build step—open the HTML file and go.

---

## Features

| | |
|---|---|
| **Reference temperatures (A, B, C)** | Yellow dashed lines with editable temperatures; positions can follow real-world distances (cm) and total width. |
| **Temperature lines** | Add/remove vertical red lines; drag horizontally or type a temperature to snap position along the interpolated scale. |
| **Interpolation** | Temperatures between references are computed with linear interpolation (including edges outside A–C). |
| **Crop & frame** | Blue border shows the active region; drag corner handles to resize, drag the **inside** of the selection to **pan** it, or use pixel inputs. |
| **Aspect ratio** | Optional lock when resizing the crop with the corner handles. |
| **Image tools** | Rotate 90°, resize by width/height (with optional aspect lock). |
| **Export** | Download a PNG of the cropped area with visible temperature lines and **whole-number °C** labels. |
| **Offline-friendly** | Save `index.html` locally and open it in a browser; use the in-page link to download a copy for sharing. |

---

## Quick start

1. Clone or download this repo (or grab `index.html` only).
2. Open **`index.html`** in a modern browser (Chrome, Firefox, Safari, Edge).
3. **Upload** an image.
4. Set **A / B / C** temperatures and distances, adjust **borders** and **lines** as needed.
5. **Export** the result when you’re happy.

---

## How to use

### Reference line (yellow)

- **Drag** the line (not the label) to move it horizontally.
- **Click the label** (A, B, or C) to type a temperature.
- Use **Total width** and **Distance to A/B/C** so positions match a physical scale.

### Temperature lines (red)

- **Add Line** / **Remove** per line in the control panel.
- **Drag** a line or **edit its temperature** to move it along the interpolated temperature curve.
- Hover for a tooltip with precise values.

### Selection (crop)

- **Corner handles** resize the visible rectangle (optionally with **Lock aspect ratio**).
- **Drag inside** the blue selection (empty area, not on a line) to **move** the whole crop without changing size.
- **Border (px)** inputs fine-tune the crop from each edge.

### Export

- **Export Image with Lines** saves a PNG of the **cropped** region with red lines and temperature labels.

---

## Local & offline use

- The app is a **single static file** (`index.html`).
- Fonts/icons load from a CDN (Font Awesome); for **fully offline** use, you’d need to bundle the font CSS locally or remove icons.
- Use the **Download This Tool** link at the bottom of the page to save a copy for others or for use without a network share.

---

## Requirements

- A **current** desktop or mobile browser with JavaScript enabled.
- **Optional:** network access for the Font Awesome stylesheet on first load (see above).

---

## Project layout

```
sabrina/
├── index.html    # Full app (styles + logic)
├── LICENSE       # The Unlicense (public domain)
└── README.md     # This file
```

---

## Tips

- Place reference points **A–C** so they match known temperature locations on your image for the most accurate interpolation.
- If lines feel crowded, remove temperature lines you don’t need and rely on export for the final layout.
- After rotating the image, recheck borders and line positions if the composition shifts.

---

## License

This project is dedicated to the **public domain** under [The Unlicense](https://unlicense.org/). You may use, copy, modify, and distribute it for any purpose with no conditions. See [`LICENSE`](LICENSE) for the full text.
