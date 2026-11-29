# Settings

Settings are stored at `%APPDATA%\Pikura\settings.json` and saved as soon as you change them. The tabs run across the top in this order: General, Appearance, Downloads, Files & Naming, Image & Animation, Content Filtering, Hoshi AI & Translation, Advanced, Accounts, Updates, About.

---

## General

![Settings › General](https://raw.githubusercontent.com/wiki/pikura-app/pikura/images/settings-general.png)

### Language

| Setting | Description |
|---|---|
| App language | UI display language. English, 日本語, 中文, 한국어. Applies **immediately**, no restart needed |
| API language (Pixiv locale) | Language for Pixiv API requests (en, ja, zh, ko, es, fr, de, it, pt, ru) |

> The Japanese, Chinese and Korean strings are machine-assisted and awaiting native-speaker review; corrections are very welcome via [an issue](https://github.com/pikura-app/pikura/issues/new).

### Startup

| Setting | Description |
|---|---|
| Start with Windows | Add to registry autostart |
| Startup window state | Normal / Maximized / Minimized / System Tray |
| Tray behavior | Disabled / Minimize to tray / Close to tray |
| Reopen viewer tabs from last session on startup | When off, the viewer starts empty; your tabs are still saved, so turning it back on restores them |
| Touch mode | Off / Auto / On. Enlarges buttons and fields when a touchscreen or pen is used |

### Download Notifications

Windows toast notifications for download jobs. Each toast shows the artist's profile photo as a banner image.

| Setting | Default | Description |
|---|---|---|
| Download started | Off | Notify when a job begins |
| Download completed | Off | Notify when a job finishes successfully |
| Download failed | On | Notify when a job fails or completes with errors |

Applies to individual, batch, and scheduled downloads.

### Viewed History

| Setting | Description |
|---|---|
| Auto-clear retention | Automatically delete history older than a configurable window |
| Retention period | How long to keep viewed history (e.g. 30 days, 90 days, 1 year, forever) |

See [[Viewed History]] for full details.

### Analytics

Choose the period the [[Analytics]] page covers.

---

## Appearance

![Settings › Appearance](https://raw.githubusercontent.com/wiki/pikura-app/pikura/images/settings-appearance.png)

The first card holds Color mode, Themes and Background overlay. Accessibility has its own card below.

### Color mode

| Setting | Options |
|---|---|
| Theme | Dark / Light / System / Scheduled |
| Dark mode start | Time to switch to dark mode (default: 20:00) |
| Dark mode end | Time to switch to light mode (default: 06:00) |

**Scheduled** mode automatically switches between light and dark themes based on the times you configure.

![Light and Dark mode](https://raw.githubusercontent.com/pikura-app/pikura/main/src/Pikura.Avalonia/Assets/FeatureHighlights/light-dark-mode-toggle.gif)

Accent color is in the same section.

### Themes

Optional Season, Holiday and Anime themes recolor the whole app, with separate Light and Dark palettes. Season themes have Tint, Scenery and Effects switches and an intensity setting. When more than one theme is on, **Colors from** picks which theme's palette the app uses.

The same options appear on the Appearance step of Quick Setup.

### Background Overlay

See [[Background Overlay]] for full details.

| Setting | Description |
|---|---|
| Enable overlay | Turn the background overlay on or off |
| Cycle mode | Sequential or Random, seconds or minutes |
| Cycle interval | How often to switch images |
| Default opacity | Starting opacity for new images |
| Default brightness | Starting brightness for new images |

**Per-view defaults** (Gallery, Rankings, Discover, Bookmarks, Search, Pixivision, Collections, Viewed History):
- Grid / List view
- Card size
- Fixed / Natural card height
- Show tags on cards
- Show info strip
- Show side preview panel
- Enable pagination + items per page

### Accessibility

| Setting | Options |
|---|---|
| Font size scale | 0.5x - 2.0x |
| High contrast mode | On / Off |
| Large fonts | On / Off |
| Increased spacing | On / Off |
| Reduce motion | On / Off |

---

## Downloads

![Settings › Downloads](https://raw.githubusercontent.com/wiki/pikura-app/pikura/images/settings-downloads.png)

### Download folder

The global folder where all downloads are saved. Individual jobs can override this.

### Download behavior

| Setting | Description |
|---|---|
| Safe Mode | Anti-suspension mode. Sequential downloads with jittered delays |
| Download artist avatar and banner | Fetch `avatar.jpg` and `banner.jpg` to each artist's folder |

### More download options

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

FANBOX download settings are also on this tab. See [[FANBOX]].

---

## Files & Naming

![Settings › Files & Naming](https://raw.githubusercontent.com/wiki/pikura-app/pikura/images/settings-files.png)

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

### Per-file metadata

One sidecar per downloaded artwork, saved beside its images.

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

### Metadata export (spreadsheet)

Separate from the per-file sidecars above: **one table listing every artwork**, rather than one file per artwork. It sits in the same **Metadata Export** card.

| Setting | Description |
|---|---|
| Also export artwork metadata with downloads | Each finished job writes `<job name>-metadata.<ext>` into its output folder. Off by default |
| File format | CSV, TSV, JSON, or plain text |

Metadata can also be exported **without downloading anything**: right-click an artwork, or a past job in History. See [[Metadata-Export]] for the full field list.

### Library

Library index settings. See [[Library]].

### Per-account download settings

Overrides for the account you're signed in with. Leave a field blank to use the global setting. See [[Authentication & Accounts]].

---

## Image & Animation

![Settings › Image & Animation](https://raw.githubusercontent.com/wiki/pikura-app/pikura/images/settings-image.png)

Resize presets, output format and a custom output folder for processed images.

### FFmpeg & Animated (Ugoira)

| Setting | Description |
|---|---|
| Convert to WebM | Uses FFmpeg |
| Convert to GIF | |
| Convert to WebP | |
| Convert to APNG | |
| Keep original ZIP | Keep the raw Ugoira ZIP after conversion |
| FFmpeg codec | e.g. `libvpx-vp9` |
| FFmpeg CRF | Quality setting (lower = better, larger file) |

---

## Content Filtering

![Settings › Content Filtering](https://raw.githubusercontent.com/wiki/pikura-app/pikura/images/settings-filtering.png)

| Setting | Options |
|---|---|
| R-18 mode | Off / Show / Only R-18 |
| R-18 type | Both / R-18 / R-18G |
| Blur R-18 in gallery | On / Off |
| Blur intensity | Slider |
| Filter AI-generated | On / Off |

### Blocklist

Block artworks from appearing anywhere in the app by tag, title, or member ID. Blocklist scopes apply independently across all sections.

| Blocklist type | Description |
|---|---|
| Blocklist tags | Exact or regex match. Hide artworks with matching tags |
| Blocklist titles | Exact or regex match. Hide artworks with matching titles |
| Blocklist member IDs | Block specific artists by user ID |
| Blocklist scope | Configure where each blocklist applies (Gallery, Rankings, Discover, Bookmarks, Search, Pixivision, Viewed History, Downloads) |

---

## Hoshi AI & Translation

![Settings › Hoshi AI & Translation](https://raw.githubusercontent.com/wiki/pikura-app/pikura/images/settings-hoshi.png)

See [[Hoshi-AI-Assistant]] for full details.

| Setting | Description |
|---|---|
| Enable Hoshi | Connect to local Ollama |
| Active text model | Dropdown of installed models (default: `llama3.2`) |
| Active vision model | Dropdown of installed models (default: `llava`) |
| Active tagger model | Dropdown of installed ONNX taggers |
| Tag threshold | Minimum confidence for tagger predictions |
| Max tags | Maximum tags returned by the tagger |
| Auto-tag downloads | Run tagger on every downloaded image |
| Recommended models | One-click install chips. Now recommends fast non-thinking `-instruct` vision models; a warning appears when a slower "thinking" model is selected |
| Let Hoshi use the integrated GPU | Experimental: makes Ollama use an iGPU (e.g. Intel Arc) instead of CPU. Restarts Ollama with a confirmation. Status line shows GPU/CPU |
| Hoshi chat retention & storage | Automatic cleanup of old unpinned/unarchived chats; storage panel shows database and image usage |
| Installed models | Browse, use, and uninstall models |

### AI acceleration

| Setting | Options | Description |
|---|---|---|
| AI acceleration | Auto / GPU (DirectML) / CPU only | Hardware for Pikura's own AI models (the anime tagger). Auto uses the GPU when available and falls back to the CPU. Status text shows the provider in use |

Novel translation uses Google Translate or Hoshi. See [[Novels]].

---

## Advanced

![Settings › Advanced](https://raw.githubusercontent.com/wiki/pikura-app/pikura/images/settings-advanced.png)

### Network / Proxy

| Setting | Description |
|---|---|
| Use proxy | Enable HTTP/HTTPS proxy |
| Proxy address | e.g. `http://127.0.0.1:8080` |
| SSL verification | Disable for custom proxies |
| Respect robots.txt | Follow crawl restrictions |

### Reverse image search

A SauceNAO API key for searching inside Pikura. See [[Library]].

### Diagnostics & Logging

| Setting | Description |
|---|---|
| Verbose logging | Extra log output to `pikura.log` |

### Log file locations

| File | Path |
|---|---|
| App log | `%APPDATA%\Pikura\pikura.log` |
| Download log | `%APPDATA%\Pikura\download.log` |
| Crash log | `%USERPROFILE%\Desktop\pikura-crash.txt` |
| Settings | `%APPDATA%\Pikura\settings.json` |

### Settings & data

Reset all settings to their defaults, open `settings.json`, or remove all Pikura data. Each asks you to confirm first.

---

## Accounts

![Settings › Accounts](https://raw.githubusercontent.com/wiki/pikura-app/pikura/images/settings-accounts.png)

Add, switch and remove pixiv accounts. See [[Authentication & Accounts]].

---

## Updates

![Settings › Updates](https://raw.githubusercontent.com/wiki/pikura-app/pikura/images/settings-updates.png)

| Setting | Options | Description |
|---|---|---|
| Check for updates | Startup / Daily / Weekly / Never | How often Pikura checks for new releases |
| Update channel | Stable / Pre-release | Stable gets only full releases; Pre-release includes betas |
| Auto-download updates | On / Off | Silently downloads the installer in the background; you still confirm install |
| Notify on update | On / Off | Shows a Windows toast notification when a new version is detected |

When an update is ready, a banner appears at the top of the main window. Click **Install & Restart** to apply it. The installer runs silently in the background (UAC prompt appears once if Pikura is installed for all users).

---

## About

![Settings › About](https://raw.githubusercontent.com/wiki/pikura-app/pikura/images/settings-about.png)

| Setting | Description |
|---|---|
| GitHub Page | Link to the project's GitHub repository |
| View Changelog | Opens the changelog for the current version |
| Version | Current Pikura version |

License and the libraries Pikura is built with. **Run setup again** opens Quick Setup.
