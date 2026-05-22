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

---

## Avoiding Pixiv account bans

Pixiv monitors for automated/bulk access and may temporarily restrict or permanently ban accounts that download too aggressively. Follow these guidelines to stay safe:

### Recommended settings

| Setting | Safe value | Notes |
|---|---|---|
| Max concurrent downloads | **1–3** | Never go above 5. Higher values spike request rates. |
| Download delay | **1–3 sec** | Adds a pause between each file. 0 delay is a red flag. |
| Retry delay | **5–10 sec** | Don't hammer a failing endpoint. |
| Retry count | **2–3** | More retries = more requests on already-stressed endpoints. |

### General advice

- **Don't download an artist's entire catalog in one session.** Break large jobs into smaller page ranges spread over multiple sessions.
- **Avoid downloading thousands of images per day.** Pixiv's internal thresholds aren't published, but staying under ~500–1000 files/day per account is generally safe.
- **Use a real session cookie** (not a test/burner account). Pixiv is more likely to flag accounts with no browsing history that only make API calls.
- **Keep "Max concurrent downloads" at 3 or lower.** Running 10+ parallel connections looks identical to a DDoS from Pixiv's perspective.
- **Don't run scheduled downloads every few minutes.** Hourly or longer intervals are fine; sub-minute polling is not.
- **If you see 429 (Too Many Requests) errors**, stop immediately, wait several hours, then lower your concurrency and delay settings before resuming.

### If your account gets restricted

Pixiv typically issues a temporary rate-limit (a few hours to 24 hours) rather than a permanent ban on first offence. If restricted:

1. Stop all downloads immediately.
2. Wait at least 24 hours.
3. Reduce concurrency to 1 and add a 3+ second download delay.
4. Resume with a smaller job (single artist, limited page range) to confirm access is restored.
