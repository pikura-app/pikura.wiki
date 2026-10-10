# Gallery

Browse the full artwork galleries of every artist you follow on Pixiv.

![Gallery](https://raw.githubusercontent.com/pikura-app/pikura/main/src/Pikura.Avalonia/Assets/FeatureHighlights/dark-mode.png)

## Artist list

- Loads all followed artists (public and private follows)
- Search by artist name in real time with the filter box
- Artist avatars loaded asynchronously
- Total followed count shown in the status bar

## Artwork grid

| Setting | Options |
|---|---|
| View mode | Grid / List |
| Card size | 120–300 px slider |
| Card height | Fixed / Natural |
| Show tags | Toggle |
| Show info strip | Toggle |
| Side preview panel | Toggle |

Thumbnails load lazily. Switching artists cancels the previous load immediately. Switching back to a previously loaded artist restores from in-memory cache — no network call.

## Gallery search

Search inside the gallery by multiple criteria without leaving the tab:

| Search field | Description |
|---|---|
| Tag | Find artworks whose tags contain the search text |
| Title | Search by artwork title |
| Artist | Search by artist name |
| Caption | Search within artwork captions |
| Date range | Restrict results by upload date (start and end) |
| R-18 mode | Filter by R-18 content |
| AI generation | Show or hide AI-generated artworks |

## Sorting

- Default (Pixiv order)
- Title A → Z / Z → A
- Newest first / Oldest first
- Most pages first

## Advanced filtering

All sections share a common set of client-side filters that apply instantly:

| Filter | Description |
|---|---|
| Tag include | Only show artworks whose tags contain this text |
| Tag exclude | Hide artworks whose tags contain this text |
| Date from / to | Restrict by upload date |
| R-18 toggle | Show or hide R-18 content |
| AI filter | Show or hide AI-generated content |
| Blocklist scope | Filter by tag, title, or member ID blocklists |

When filters are active, the status bar shows:  
`Artist — N shown (M loaded / T total)`

## Artwork ID search

Enter a Pixiv illust ID directly to jump to that specific artwork — bypasses the artist list.

## Recent feed

Click **Recent** to view the latest works from all followed artists (your Pixiv follow feed).

## Inline artwork viewer

Click any artwork card to open it in the side panel without leaving the gallery.

- Navigate **prev / next** through the loaded artist gallery
- Navigate to **first / last** artwork with `<<` and `>>` buttons
- **Jump to artwork** — enter a position number and press Enter
- Full-resolution image display with zoom
- Page count badge for multi-page works
- View title, artist, tags, dimensions, upload date, bookmark count
- **Public artwork statistics** — like, bookmark, and view counts from Pixiv
- Download the full artwork with one click
- Select specific pages to download
- Open in **Hoshi AI** panel for analysis

### Chrome-style tab reordering

Inline viewer tabs can be **dragged to reorder** — tabs lift and neighboring tabs slide aside smoothly as you drag, just like browser tabs.

### View in new tabs

Select artworks and open them in their own inline viewer tabs from Gallery, Discover, Rankings, Pixivision, Bookmarks, Search, and Collections.

### Tab persistence

All viewer tabs (including collage tabs) **persist across app restarts** — your open tabs are saved and restored when you reopen Pikura.

### Fullscreen

**Right-click → ⛶ Open full screen**, or use the inline viewer's fullscreen button, for a distraction-free view with page and artwork jump strips, and a **Show** dropdown for choosing which set of artworks you're navigating. See [[Fullscreen-Viewer]].

## Artwork right-click menu

| Item | What it does |
|---|---|
| ☑ Select / ☒ Deselect | Toggle the card's selection |
| ↓ Download all / first page only | Download without opening the artwork |
| 👁 Open in side panel · ⛶ Open full screen · ⊞ Open in new tab · ⧉ Open in popup | Ways to view it |
| 🌐 Open on pixiv.net · 👤 Open artist gallery | Jump out to the source or the artist |
| 💙 Follow / 💔 Unfollow artist | |
| ★ Add to / remove from local favorites | |
| Copy artwork ID · Copy artist ID · 📋 Copy image | |
| 🖼 Use as app background | Adds it to the [[Background-Overlay]] rotation |
| 💾 Export metadata… | Saves this artwork's details to CSV/TSV/JSON/TXT |
| 💾 Export metadata of selected… | Same for every selected artwork — see [[Metadata-Export]] |

## Pixiv-connected actions

All actions operate on your real Pixiv account:

| Action | Description |
|---|---|
| Like | Heart icon — increments the public like count on Pixiv |
| Bookmark | Public or private — mirrors to your Pixiv bookmarks |
| Follow / Unfollow | Syncs with your Pixiv follows |
| Comment | Post text and sticker comments with Pixiv emoji support |
| View count | Recorded on Pixiv when you view an artwork |

Actions sync immediately across all sections of the app.

![Pixiv-connected actions](https://raw.githubusercontent.com/pikura-app/pikura/main/src/Pikura.Avalonia/Assets/FeatureHighlights/pixiv-connected.gif)

## Creating a collage

1. Select multiple artworks using checkbox multi-select
2. Click **View as Collage**
3. A new collage tab opens with all selected artworks combined

To add to a collage you already have open, use **Add to Collage** instead. Its **▾** arrow → **Choose collage…** lets you pick exactly which collage (or several at once) should receive the artworks.

See [[Collage]] for full details.

## Downloading

| Action | How |
|---|---|
| Download selected | Check artworks, click Download Selected |
| Download visible | Downloads all artworks currently shown (respects filters) |
| Download all | Fetches all artwork IDs then downloads the entire gallery |
| Download by range | Enter position range e.g. `1-50` |

Progress is shown in the status bar. Concurrency is controlled by **Settings → Storage → Max concurrent downloads** (default: 3).
