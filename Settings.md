# Settings

Settings are stored at `%APPDATA%\Pixora\settings.json` and saved automatically on every change.

---

## Appearance

| Setting | Options |
|---|---|
| Theme | Dark / Light / System |
| Font size scale | 0.5× – 2.0× |
| High contrast mode | On / Off |
| Large fonts | On / Off |
| Increased spacing | On / Off |
| Reduce motion | On / Off |

**Per-view defaults** (Gallery, Rankings, Discover, Bookmarks):
- Grid / List view
- Card size
- Fixed / Natural card height
- Show tags on cards
- Show info strip
- Show side preview panel
- Enable pagination + items per page

---

## Storage & Naming

### Download root

The global folder where all downloads are saved. Individual jobs can override this.

### Folder template

Controls the subfolder structure within the download root.

**Available tokens:** `%artist%`, `%member_id%`, `%member_token%`, `%R-18%`

**Example:** `%artist% (%member_id%)`

### Filename template

Controls the filename of each downloaded file.

**Available tokens:**

| Token | Description |
|---|---|
| `%image_id%` | Pixiv artwork ID |
| `%title%` | Artwork title |
| `%artist%` | Artist name |
| `%member_id%` | Artist numeric ID |
| `%member_token%` | Artist URL token |
| `%page_index%` | Page number 0-indexed |
| `%page_number%` | Page number 1-indexed |
| `%page_big%` | Adds `big` for manga mode |
| `%date%` | Current date |
| `%date_fmt{...}%` | Custom date format |
| `%works_date%` | Artwork upload date |
| `%works_date_only%` | Upload date only (no time) |
| `%works_date_fmt{...}%` | Custom upload date format |
| `%works_res%` | Image resolution |
| `%works_tools%` | Tools used |
| `%R-18%` | R-18 tag if applicable |
| `%AI%` | AI tag if AI-generated |
| `%image_ext%` | File extension |
| `%urlFilename%` | Original server filename |
| `%bookmark%` | "Bookmarks" string |
| `%bookmark_count%` | Number of bookmarks |
| `%image_response_count%` | Response count |
| `%manga_series_id%` | Manga series ID |
| `%manga_series_order%` | Order in series |
| `%manga_series_title%` | Series title |
| `%original_member_id%` | Original member ID |
| `%original_member_token%` | Original token |
| `%original_artist%` | Original artist |
| `%searchTags%` | Searched tags |
| `%tags%` | All artwork tags |

### Other storage settings

| Setting | Description |
|---|---|
| Subfolder per submission | Create a subfolder for multi-page works |
| Separate R-18 folder | R-18 content goes into its own folder |
| Overwrite mode | Skip / Overwrite / Backup old file |
| Min file size (KB) | Skip files smaller than this |
| Max file size (KB) | Skip files larger than this |
| Max concurrent downloads | Parallel download slots (default: 3) |
| Retry count | Auto-retry attempts on failure |
| Retry delay (sec) | Wait between retries |
| Download delay (sec) | Wait between individual file downloads |
| Buffer size (KB) | Download stream buffer |
| Timeout (sec) | Per-file download timeout |
| Tags separator | Character between tags in `%tags%` token |
| Date format | Format string for `%date%` token |

### Ugoira (animated images)

| Setting | Description |
|---|---|
| Convert to WebM | Uses FFmpeg |
| Convert to GIF | |
| Convert to WebP | |
| Convert to APNG | |
| Keep original ZIP | Keep the raw Ugoira ZIP after conversion |
| FFmpeg codec | e.g. `libvpx-vp9` |
| FFmpeg CRF | Quality setting (lower = better, larger file) |

### Metadata export

| Setting | Description |
|---|---|
| Write JSON metadata | Artwork metadata as `.json` |
| Write info `.txt` | Human-readable text file |
| Write raw API JSON | Full Pixiv API response |
| Include series JSON | Manga series data |
| Embed XMP | XMP metadata embedded in image files |
| XMP per page | Separate XMP for each page of multi-page works |
| Verify image | Check integrity after download |
| Preserve timestamp | Set file modified time to Pixiv's date |
| Use local timezone | Convert timestamps to local time |

---

## Content Filtering

| Setting | Options |
|---|---|
| R-18 mode | Off / Show / Only R-18 |
| R-18 type | Both / R-18 / R-18G |
| Blur R-18 in gallery | On / Off |
| Blur intensity | Slider |
| Filter AI-generated | On / Off |
| Excluded tags | List — artworks with these tags are hidden |
| Blacklist tags | Exact or regex match |
| Blacklist titles | Exact or regex match |
| Blacklist member IDs | Block specific artists |

---

## Advanced

| Setting | Description |
|---|---|
| Use proxy | Enable HTTP/HTTPS proxy |
| Proxy address | e.g. `http://127.0.0.1:8080` |
| SSL verification | Disable for custom proxies |
| Respect robots.txt | Follow crawl restrictions |
| Pixiv locale | Language for API requests (en, ja, zh, ko, es, fr, de, it, pt, ru) |

---

## Hoshi AI

See [[Hoshi-AI-Assistant]] for full details.

| Setting | Description |
|---|---|
| Enable Hoshi | Connect to local Ollama |
| Use custom models | Override default model names |
| Text model | Model for chat (default: `llama3.2`) |
| Vision model | Model for image analysis (default: `llava`) |
| Installed models | Browse, pull, delete local models |

---

## Updates

| Setting | Options | Description |
|---|---|---|
| Check for updates | Startup / Daily / Weekly / Never | How often Pixora checks for new releases |
| Update channel | Stable / Pre-release | Stable gets only full releases; Pre-release includes betas |
| Auto-download updates | On / Off | Silently downloads the installer in the background; you still confirm install |
| Notify on update | On / Off | Shows a Windows toast notification when a new version is detected |

When an update is ready, a banner appears at the top of the main window. Click **Install & Restart** to apply it. The installer runs silently in the background (UAC prompt appears once if Pixora is installed for all users).

---

## Config

### Language

| Setting | Description |
|---|---|
| App language | UI display language |
| API language (Pixiv locale) | Language for Pixiv API requests (en, ja, zh, ko, es, fr, de, it, pt, ru) |

### Startup

| Setting | Description |
|---|---|
| Start with Windows | Add to registry autostart |
| Startup window state | Normal / Maximized / Minimized / System Tray |
| Tray behavior | Disabled / Minimize to tray / Close to tray |

### Download Notifications

Windows toast notifications for download jobs. Each toast shows the artist's profile photo as a banner image.

| Setting | Default | Description |
|---|---|---|
| Download started | Off | Notify when a job begins |
| Download completed | Off | Notify when a job finishes successfully |
| Download failed | On | Notify when a job fails or completes with errors |

Applies to individual, batch, and scheduled downloads.

### Diagnostics & Logging

| Setting | Description |
|---|---|
| Verbose logging | Extra log output to `pixora.log` |

### Log file locations

| File | Path |
|---|---|
| App log | `%APPDATA%\Pixora\pixora.log` |
| Download log | `%APPDATA%\Pixora\download.log` |
| Crash log | `%USERPROFILE%\Desktop\pixora-crash.txt` |
| Settings | `%APPDATA%\Pixora\settings.json` |
