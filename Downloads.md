# Downloads

Pikura's download system supports multiple input types, per-job settings overrides, and a persistent job queue.

![Batch Download](https://raw.githubusercontent.com/wiki/pikura-app/pikura/images/batch.png)

## Batch Download: By Artist

1. Enter a Pixiv user ID or profile URL
2. Set a **page range** (e.g. `1-10`, `all`, `1,3,5`)
3. Optionally override: download root, folder/filename templates, content filters
4. Click **Download**

Pikura fetches the full artwork ID list, then downloads in batches respecting your concurrency setting.

## Batch Download: By Image ID

1. Enter one or more Pixiv illust IDs (comma-separated or one per line)
2. Same per-job overrides available
3. Click **Download**

## Batch Download: Bookmarks

1. Select Public or Private bookmarks
2. Optionally set a tag filter or page range
3. Click **Download**

## Batch Download: By Collection

1. Enter a Pixiv collection URL or collection ID
2. Pikura fetches all artworks in the collection
3. Optionally override download settings
4. Click **Download**

All artworks from the collection are saved into a single folder. You can also download collections directly from the [[Collections]] tab.

## Batch Download: FANBOX

See [[FANBOX]] for full details.

## Exporting metadata with downloads

Turn on **Settings → Image processing → Also export artwork metadata with downloads** and each finished job writes a `<job name>-metadata.csv` (or TSV/JSON/TXT) into its own output folder, listing the id, artist, link, size, upload date, views, bookmarks, and tags of every artwork it saved.

You can also export metadata for a past job by right-clicking it in **History**, or export without downloading anything at all from an artwork's right-click menu. See [[Metadata-Export]].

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

Save your job configuration as a named preset and reuse it later. Useful for regularly downloading specific artists with custom settings.

### Per-artwork page selection

The Download Preset dialog shows a page-selection text box for each selected artwork so you can choose which pages to download (e.g. `1,3,5-6`; default `all`).

### Per-page preset apply

Apply buttons in the page picker let you apply the current preset only to selected pages, or to the whole artwork.

## Job Queue & History

![Jobs](https://raw.githubusercontent.com/wiki/pikura-app/pikura/images/jobs.png)

All jobs are persisted in `%APPDATA%\Pikura\downloads.db` (SQLite).

| Column | Description |
|---|---|
| Name | Job name (e.g. artist name or "5 artworks") |
| Type | Artist / ImageId / Bookmarks / Collection / FANBOX / etc. |
| Status | Queued / Pending / Running / Completed / Failed / Paused / Cancelled |
| Progress | Per-target breakdown |
| Queue badge | Numbered badge showing queue position |
| Output folder | Click to open in Explorer |
| Error | Shown inline if failed |

### History grouping

Completed, Failed, and Cancelled tabs group download jobs by date with collapsible headers ("Today", "Yesterday", weekday, or full date). Each header shows the job count and can be clicked to expand or collapse. The list is fully virtualized for performance with 1000+ history entries.

### Actions on jobs

| Action | Description |
|---|---|
| Cancel | Stops a running job |
| Pause | Pauses a running job. Progress is preserved |
| Resume | Resumes a paused job from where it left off |
| Re-queue | Retries a failed job, skipping already-downloaded artworks |
| Open folder | Opens the output directory in Explorer |

## Content filtering

Global filters from **Settings → Content Filtering** apply to all downloads unless overridden per-job:

- R-18 mode (off / on / only)
- Filter AI-generated
- Excluded tags (blocklist)
- Blocklist by tag, title, or member ID

## Safe Mode (anti-suspension)

Toggle in **Settings → Downloads → Download Behavior**, default OFF. When enabled:

- Downloads run sequentially with 2–4s jittered gaps between artworks
- 300–800ms between pages of multi-page works
- 2–4s between targets in multi-target batch jobs
- Honors `Retry-After` headers with exponential backoff on HTTP 429/503

This prevents Pixiv from flagging your account for automated/bulk access.

## Concurrency & rate limiting

Configured in **Settings → Storage & Naming**:

| Setting | Description |
|---|---|
| Max concurrent downloads | Parallel download slots (default: 3) |
| Download delay | Seconds to wait between individual file downloads |
| Retry count | Auto-retry attempts on failure |
| Retry delay | Seconds between retry attempts |
| Timeout | Per-file download timeout |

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

## Resumable downloads

Interrupted downloads resume where they left off (HTTP Range). Partial files are kept for transient failures and cleaned up automatically when a file's integrity can't be salvaged.

## Rate-limit backoff

pixiv rate limits are always waited out. Including outside Safe Mode. The job shows a visible countdown and a **Retry now** button if you don't want to wait.

## Network errors

Blocked or intercepting networks show a clear explanation instead of a raw SSL error; on in-flight and public Wi-Fi Pikura falls back to HTTP/3, and pixiv requests are retried after connection errors.
