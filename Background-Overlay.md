# Background Overlay

Use any artwork as a full-window background. Cycle through up to ten favorite artworks with configurable timing, opacity, and brightness.

![Background Overlay](https://raw.githubusercontent.com/pikura-app/pikura/main/src/Pikura.Avalonia/Assets/FeatureHighlights/background-overlay.gif)

## Setting up a background overlay

1. Right-click any artwork card or use the inline viewer toolbar
2. Select **🖼 Use as app background**
3. The artwork appears as a translucent overlay behind the entire app window

## Adding images by ID, link, or path

**Settings → Appearance → Background Overlay** has an input box that accepts several kinds of entry:

| Entry | Example |
|---|---|
| Pixiv artwork ID | `40594` |
| pixiv.net link | `https://www.pixiv.net/en/artworks/128374659` |
| Direct image URL | `https://i.pximg.net/img-original/…/123_p0.png` |
| Local file path | `C:\Users\You\Pictures\wallpaper.jpg` |

Artwork IDs and pixiv.net links are resolved to the artwork's original image automatically, and its title and artist are kept with it.

### Adding several at once

The box is multi-line and accepts any mix of the above, separated by **new lines, commas, or semicolons**:

```
40594
https://www.pixiv.net/en/artworks/128374659, 99887766
C:\Users\You\Pictures\wallpaper.jpg
```

Duplicates are dropped and the order you typed is preserved.

### Adding from a list file

Paste the path of a `.txt`, `.csv`, or `.list` file and Pikura reads it as a *list of entries* rather than treating it as an image. **Browse images / list…** can pick one directly.

Blank lines and lines starting with `#` or `//` are ignored, so you can annotate your lists.

### What to expect

- Adding a **single** entry opens the preview window so you can position and adjust it before committing
- Adding **several** skips the preview — ten dialogs in a row would be worse than none. Adjust them afterwards with each image's **Edit** button
- Adding stops at the ten-image limit rather than pushing out images already in rotation, and tells you how many were skipped
- The input box is only cleared when everything succeeded, so a bad entry stays on screen to be fixed

## Image controls

Each background image can be individually adjusted:

| Control | Description |
|---|---|
| Opacity | How transparent the overlay is (0–100%) |
| Brightness | Lighten or darken the image |
| Pan | Shift the image horizontally and vertically |
| Zoom | Scale the image up or down |

## Cycling through images

Add up to **10 images** to your background rotation. Configure how they cycle:

| Cycle mode | Description |
|---|---|
| Sequential (seconds) | Advance to the next image every N seconds |
| Sequential (minutes) | Advance to the next image every N minutes |
| Random (seconds) | Switch to a random image every N seconds |
| Random (minutes) | Switch to a random image every N minutes |

## Managing background images

- **Add** images from any artwork card context menu, the inline viewer, or the input box described above
- **Remove** individual images from the background settings panel
- **Reorder** images in the rotation list
- Each image shows a display-friendly title for easy identification
- Images added by artwork ID or pixiv link keep their title and artist, and can jump you to the artwork

## Settings

Background overlay settings are found in **Settings → Appearance → Background Overlay**:

| Setting | Description |
|---|---|
| Enable overlay | Turn the background overlay on or off |
| Cycle mode | Choose sequential or random, seconds or minutes |
| Cycle interval | How often to switch images |
| Default opacity | Starting opacity for new images |
| Default brightness | Starting brightness for new images |

## Notes

- The overlay sits behind all UI elements so it never interferes with normal app usage
- Performance impact is minimal — images are pre-decoded and cached
- Background settings persist across app restarts
