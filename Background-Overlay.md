# Background Overlay

Use any artwork as a full-window animated background. Cycle through up to five favorite artworks with configurable timing, opacity, and brightness.

![Background Overlay](https://raw.githubusercontent.com/pikura-app/pikura/main/src/Pikura.Avalonia/Assets/FeatureHighlights/background-overlay.gif)

## Setting up a background overlay

1. Right-click any artwork card or use the inline viewer toolbar
2. Select **Set as background** (or add to the background rotation)
3. The artwork appears as a translucent overlay behind the entire app window

## Image controls

Each background image can be individually adjusted:

| Control | Description |
|---|---|
| Opacity | How transparent the overlay is (0–100%) |
| Brightness | Lighten or darken the image |
| Pan | Shift the image horizontally and vertically |
| Zoom | Scale the image up or down |

## Cycling through images

Add up to **5 images** to your background rotation. Configure how they cycle:

| Cycle mode | Description |
|---|---|
| Sequential (seconds) | Advance to the next image every N seconds |
| Sequential (minutes) | Advance to the next image every N minutes |
| Random (seconds) | Switch to a random image every N seconds |
| Random (minutes) | Switch to a random image every N minutes |

## Managing background images

- **Add** images from any artwork card context menu or the inline viewer
- **Remove** individual images from the background settings panel
- **Reorder** images in the rotation list
- Each image shows a display-friendly title for easy identification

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
