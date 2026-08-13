# Image Editor

The image editor lets you apply non-destructive adjustments to any downloaded artwork and export the result as a PNG.

## Opening the editor

Right-click any artwork card → **Edit image**, or click the edit icon in the inline side panel viewer.

---

## Basic Adjustments

All sliders update the preview in real time at up to 60 fps.

| Adjustment | Range | Notes |
|---|---|---|
| Brightness | -100 – +100 | |
| Contrast | -100 – +100 | |
| Saturation | -100 – +100 | |
| Hue | -180 – +180 | Rotates hue wheel |
| Temperature | -100 – +100 | Cool (blue) to Warm (orange) |
| Tint | -100 – +100 | Green to Magenta |
| Highlights | -100 – +100 | |
| Shadows | -100 – +100 | |
| **Opacity** | 0 – 100% | Makes the entire image transparent; alpha is preserved on PNG export |

All color-matrix adjustments (brightness, contrast, saturation, hue, temperature, tint, highlights, shadows) are composed into a **single GPU filter pass** for minimal latency.

---

## Blur & Sharpen

| Adjustment | Range | Notes |
|---|---|---|
| Blur | 0 – 100 | Uses downscale, blur, upscale for large radii (~4x faster than naive blur) |
| Sharpness | 0 – 100 | Unsharp mask |

---

## Color Overlay

Overlays a solid color on top of the image at a specified opacity.

- **Color** — click the color swatch button to open the color picker flyout. Defaults to black if opacity is set before a color is chosen.
- **Opacity** — 0 – 100%. Moving the slider applies the overlay immediately.

The color picker flyout renders correctly in both light and dark mode.

---

## Preview

- Preview resolution is **600 px wide** to keep rendering fast; the full-resolution image is always used for export.
- Slider input is debounced to **~60 fps (16 ms)** so dragging quickly doesn't queue stale frames.
- The `WriteableBitmap` is **reused** across frames to avoid per-frame allocations.

---

## Export

Click **Save** to export the edited image as a **PNG** file.

- The full original resolution is used (not the preview resolution).
- If **Opacity < 100%**, the alpha channel is preserved in the output PNG.
- The original downloaded file is never modified.
