# Metadata Export

Save artwork details — id, artist, links, dimensions, upload date, view and bookmark counts, tags — to a file. Useful for spreadsheets, archival records, or scripting against your collection.

Exporting metadata is entirely independent of downloading images: you can do either, both, or neither.

## Exported fields

| Field | Notes |
|---|---|
| `Id` | Pixiv artwork ID |
| `Title` | |
| `ArtistId` / `ArtistName` | |
| `Link` | `https://www.pixiv.net/en/artworks/…` |
| `ArtistLink` | `https://www.pixiv.net/users/…` |
| `Type` | Illustration, manga, or ugoira |
| `Pages` | Page count |
| `Width` / `Height` / `Size` | Native dimensions of the first page |
| `Views` / `Bookmarks` / `Likes` | Blank when Pixiv didn't supply them for that listing |
| `UploadDate` / `UpdatedDate` | ISO 8601, so they sort correctly |
| `IsR18` / `IsR18G` / `IsAiGenerated` | |
| `Tags` | Semicolon-separated; a real array in JSON |
| `ThumbnailUrl` | |
| `Description` | |

## File formats

Pick the format in the save dialog — the extension decides it.

| Format | Best for |
|---|---|
| **CSV** | Excel, Google Sheets, LibreOffice |
| **TSV** | Spreadsheets, when titles and tags contain commas |
| **JSON** | Scripting and further processing |
| **TXT** | Reading by eye — one labelled block per artwork |

Files are written as UTF-8 with a byte-order mark, so Excel displays Japanese titles and tags correctly instead of mojibake.

## Exporting without downloading

Right-click any artwork in the Gallery:

| Menu item | Exports |
|---|---|
| **💾 Export metadata…** | Just that artwork |
| **💾 Export metadata of selected…** | Every selected artwork (falls back to the one you right-clicked if nothing is selected) |

No images are downloaded.

## Exporting alongside downloads

Turn on **Settings → Image processing → Also export artwork metadata with downloads**, and pick a file format.

Every finished download job then writes `<job name>-metadata.<ext>` into that job's own output folder, listing every artwork it actually saved. The same artwork appearing in more than one target is only listed once.

This is **off by default**. If writing the file fails it's logged and ignored — it can never fail the download itself.

## Exporting a past job

Right-click any entry in **History → 💾 Export metadata…**

Jobs only store target IDs, so Pikura re-fetches the details from Pixiv when you do this:

- **Artist** targets use the artwork IDs they recorded as completed
- **Single artwork** targets use the artist ID stored with them
- Anything with no known artist falls back to a per-artwork lookup

That means this needs a working connection, and artworks that have since been deleted or made private will be missing. Nothing is written if every lookup fails.

## Notes

- CSV and TSV quoting follows RFC 4180 — values containing commas, quotes or line breaks are quoted and escaped, so descriptions spanning multiple lines don't corrupt the file
- All four formats share one column definition, so JSON can never drift out of sync with the spreadsheet formats
