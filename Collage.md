# Collage

Open any selection of artworks as a single combined collage tab. Mix and match artworks from different artists, sections, and searches into one unified view.

![Collage](https://raw.githubusercontent.com/pikura-app/pikura/main/src/Pikura.Avalonia/Assets/FeatureHighlights/collage.gif)

## Creating a collage

1. **Select artworks** using the checkbox multi-select in any section (Gallery, Bookmarks, Search, Rankings, Discover, Pixivision, Collections, Viewed History)
2. Click **View as Collage** in the toolbar
3. A new collage tab opens in the inline viewer showing all selected artworks together

Each **View as Collage** click creates a *new* collage tab, so you can keep several collages open side by side. Tabs are auto-named `Collage`, `Collage 2`, `Collage 3`…

## Adding to an existing collage

Once at least one collage is open, the toolbar shows an **Add to Collage** split button.

| Part of the button | What it does |
|---|---|
| The main button | Adds to the collage you're currently viewing. If you're on a normal artwork tab, it adds to your **most recently created** collage. |
| The **▾** arrow → **Choose collage…** | Opens the collage picker so you can target any collage you like. |

### The collage picker

The picker lists every open collage with:

- its **name** (including any name you've given it)
- its current **item count**, e.g. `12 / 100`
- a small **thumbnail preview** of what's already inside, so a renamed collage is easy to recognise

From here you can:

- **Check one collage** to add the artworks there
- **Check several collages** to add the same artworks to all of them at once
- Tick **＋ New collage** to create a fresh collage for them, optionally giving it a name right away

The collage you'd have hit with a plain **Add to Collage** click is pre-checked, so the common case is still one click. Collages that have reached the 100-item limit are greyed out and can't be checked.

Adding **does not switch tabs**: you stay exactly where you are, and a status message confirms what was added and where.

## Naming a collage

**Right-click a collage tab → Rename.** The name is used in the tab strip, in the collage picker, and as the folder name when you download the collage.

## Managing collage contents

| Action | How |
|---|---|
| Add images | Use **Add to Collage** (see above) from any section |
| Remove an image | Click the **×** button in the top-right corner of its tile |
| Open an image | Click any tile to view it full-size inside the same collage tab |
| Go back to the grid | Click **Return to Collage** |
| Split a multi-page work | Right-click the tile → **Expand into page tiles** to replace it with one tile per page |
| Resize the tiles | **Ctrl + mouse wheel** over the collage |
| Pan around | **Right-click and drag** |
| Close the collage | Click **Exit Collage** |

A single collage holds up to **100 artworks**.

## Downloading a collage

Click **Download Collage** to download every artwork in the collage. All images are saved into a folder named after the collage, so a collage you renamed to `Summer Refs` downloads into a `Summer Refs` folder.

## Fullscreen collage

Open the collage in a dedicated fullscreen window for a distraction-free view. The window appears immediately using thumbnails you already have and sharpens the tiles in the background, so even a 100-item collage opens without a wait.

| Action | How |
|---|---|
| Open an artwork | Click its tile |
| Open an artwork as its own tab | Right-click the tile → **Open in new tab** |
| Fan the whole collage out into tabs | Right-click → **Open all tiles in separate tabs** |
| Jump to any tile | **☰ Tiles** opens a thumbnail strip |
| Zoom | **Ctrl + mouse wheel** |
| Pan | Click and drag |

Navigation stays **scoped to the collage**: a collage of four images navigates those four, rather than wandering into the surrounding gallery. The **Show** dropdown above the thumbnail strip lets you deliberately widen that to another collage, another tab, an artist's gallery, or everything at once.

See [[Fullscreen-Viewer]] for the full set of navigation options.

## Tab persistence

- Collage tabs **persist across app restarts**: your collages, their names, and their contents are saved and restored when you reopen Pikura
- Other viewer tabs also persist and reopen across restarts

## Notes

- Each collage is a unique tab: you can have multiple collage tabs open at once
- The same artwork can live in several collages at the same time
- Artworks in a collage can come from different artists, sections, and searches
- The collage layout adapts to the number of images and their aspect ratios, preserving each image's natural shape


## Improvements in v2.9

- **Collection-named tabs & downloads:** Collages opened from a Collection carry the Collection title on the tab and use it as the output folder/job name when downloading.
- **Cleaner grid chrome:** Removed duplicate action bars/download buttons and hid the irrelevant zoom percentage in Collage grid mode; Collage tabs display a grid icon and item count badge.
