# Fullscreen Viewer

Press **⛶ Open full screen** (or the fullscreen button in the inline viewer) to view an artwork on its own, with no UI around it.

## Navigating

| Input | Action |
|---|---|
| **←** / **→** | Previous / next page of a multi-page submission. At the first or last page, continues to the previous / next **artwork** |
| **Ctrl + mouse wheel** | Zoom |
| **Click and drag** | Pan |
| **Esc** | Close |

The page strip along the bottom lets you jump straight to any page of a multi-page submission.

## The artwork strip

Click **☰ Artworks** to open a thumbnail strip above the page strip. Click any thumbnail to jump to that artwork; **right-click → Open in new tab** to open it as its own viewer tab instead.

Thumbnails load in small batches in the background, so a long list fills in progressively rather than stalling the image you're actually looking at.

## Choosing what the strip shows

The **Show** dropdown above the strip controls which set of artworks you're navigating. It names every source explicitly, with a count:

| Entry | Contains |
|---|---|
| **This submission** | Only the artwork currently open. Its individual pages live on the page strip |
| **⊞ _collage name_** | One entry per open collage, listed by name. `●` marks the tab you're on |
| **_Section_: _tab name_** | One entry per open viewer tab, labelled by where it came from — `Rankings:`, `Bookmarks:`, `Discover:`, `Pixivision:`, `Search:`, `Collection:` |
| **Bookmarks: Public / Private / Local favorites**, **Discover**, **Pixivision**, **Search**, **Collection** | Whatever each section is currently showing, even if you never opened a tab from it |
| **_Artist_ — all in gallery** | Everything loaded for that artist, grouped per artist. Collage-only artworks are excluded so they aren't counted twice |
| **Everything (incl. collages)** | The full union of all of the above |

Arrow-key navigation follows the same selection, so the strip and the keyboard never disagree.

Your choice is remembered when you reopen the strip, and the list is rebuilt each time so tabs opened in the meantime appear.

### Loading more

Sections that can fetch more show two buttons next to the dropdown:

- **Load more** — fetches the next page
- **Load all _N_** — keeps fetching until the source is exhausted

Counts make the state obvious: `(50 of 112)` when the total is known, `(50+)` when there's more but Pixiv hasn't said how much, and a plain `(112)` once everything is loaded. The strip refreshes after each page so you can watch it fill.

This works for **Gallery** (the artist you're browsing), **Rankings** and **Bookmarks**.

## Fullscreen collage

Opening a collage fullscreen gives it the same treatment, with **☰ Tiles** instead of **☰ Artworks**:

- Click a tile, or a strip thumbnail, to scroll to and open that artwork
- **Right-click → Open in new tab** for a single tile
- **Right-click → Open all tiles in separate tabs** to fan the whole collage out
- The same **Show** dropdown is available, starting at **⊞ This collage**

The window opens immediately using thumbnails you already have, then sharpens tiles in the background — a 100-item collage no longer waits for every tile to be upgraded before appearing.

## Image quality

The viewer paints the image it already has straight away, then upgrades:

1. The thumbnail or cached bitmap you were already looking at — instant
2. The **Regular** size
3. The full-resolution **Original**

Regular and Original are fetched concurrently, and whichever lands first is shown. Images you're actively viewing use a dedicated priority lane, so they don't queue behind background thumbnail traffic while a grid is loading.
