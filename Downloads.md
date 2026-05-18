# Downloads

Pixora's download system supports multiple input types, per-job settings overrides, and a persistent job queue.

## Batch Download — By Artist

1. Enter a Pixiv user ID or profile URL
2. Set a **page range** (e.g. `1-10`, `all`, `1,3,5`)
3. Optionally override: download root, folder/filename templates, content filters
4. Click **Download**

Pixora fetches the full artwork ID list, then downloads in batches respecting your concurrency setting.

## Batch Download — By Image ID

1. Enter one or more Pixiv illust IDs (comma-separated or one per line)
2. Same per-job overrides available
3. Click **Download**

## Batch Download — Bookmarks

1. Select Public or Private bookmarks
2. Optionally set a tag filter or page range
3. Click **Download**

## Batch Download — FANBOX

See [[FANBOX]] for full details.

## Per-job settings overrides

Each batch download job can override global settings:

| Override | Description |
|---|---|
| Download root | Different output folder |
| Folder template | Custom folder naming |
| Filename template | Custom file naming |
| Skip AI-generated | Filter out AI artworks |
| Skip Manga | Skip manga-type works |
| Skip Ugoira | Skip animated works |
| Skip R-18 | Filter out R-18 content |
| Skip R-18G | Filter out R-18G content |
| Separate R-18 folder | Put R-18 content in its own subfolder |

## Download Presets

Save your job configuration as a named preset and reuse it later — useful for regularly downloading specific artists with custom settings.

## Job Queue & History

All jobs are persisted in `%APPDATA%\Pixora\downloads.db` (SQLite).

| Column | Description |
|---|---|
| Name | Job name (e.g. artist name or "5 artworks") |
| Type | Artist / ImageId / Bookmarks / FANBOX / etc. |
| Status | Pending / Running / Completed / Failed |
| Progress | Per-target breakdown |
| Output folder | Click to open in Explorer |
| Error | Shown inline if failed |

### Actions on jobs

- **Cancel** — stops a running job
- **Re-queue** — retries a failed job
- **Open folder** — opens the output directory in Explorer

## Content filtering

Global filters from **Settings → Content Filtering** apply to all downloads unless overridden per-job:

- R-18 mode (off / on / only)
- Filter AI-generated
- Excluded tags (blacklist)
- Blacklist by tag, title, or member ID

## Concurrency & rate limiting

Configured in **Settings → Storage & Naming**:

- **Max concurrent downloads** — parallel download slots (default: 3)
- **Download delay** — seconds to wait between individual file downloads
- **Retry count** — attempts before marking a file as failed
- **Retry delay** — seconds between retry attempts
- **Timeout** — seconds before a single download times out
