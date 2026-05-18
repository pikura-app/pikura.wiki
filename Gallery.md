# Gallery

Browse the full artwork galleries of every artist you follow on Pixiv.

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

## Sorting

- Default (Pixiv order)
- Title A → Z / Z → A
- Newest first / Oldest first
- Most pages first

## Filters (live, client-side)

| Filter | Description |
|---|---|
| Tag include | Only show artworks whose tags contain this text |
| Tag exclude | Hide artworks whose tags contain this text |
| Date from / to | Restrict by upload date |
| R-18 toggle | Show or hide R-18 content |

When filters are active, the status bar shows:  
`Artist — N shown (M loaded / T total)`

## Artwork ID search

Enter a Pixiv illust ID directly to jump to that specific artwork — bypasses the artist list.

## Recent feed

Click **Recent** to view the latest works from all followed artists (your Pixiv follow feed).

## Inline artwork viewer

Click any artwork card to open it in the side panel without leaving the gallery.

- Navigate **prev / next** through the loaded artist gallery
- Full-resolution image display with zoom
- Page count badge for multi-page works
- View title, artist, tags, dimensions, upload date, bookmark count
- Download the full artwork with one click
- Select specific pages to download
- Open in **Hoshi AI** panel for analysis

## Downloading

| Action | How |
|---|---|
| Download selected | Check artworks, click Download Selected |
| Download visible | Downloads all artworks currently shown (respects filters) |
| Download all | Fetches all artwork IDs then downloads the entire gallery |
| Download by range | Enter position range e.g. `1-50` |

Progress is shown in the status bar. Concurrency is controlled by **Settings → Storage → Max concurrent downloads** (default: 3).
