The **Library** is a local index of everything Pikura has downloaded. Plus any other artwork folders you add under **Library folders → + Add folder…** (subfolders are included). It stays on your machine; nothing is uploaded.

![Library](https://raw.githubusercontent.com/wiki/pikura-app/pikura/images/library.png)

## What's indexed

Every file you download through Pikura is added automatically. A one-time scan of your existing download folders picks up artwork downloaded before the Library existed (or downloaded elsewhere). For each file the Library keeps the title, artist, pixiv tags, AI tags, rating and dimensions, and a thumbnail.

## Search & filters

- **Search** covers titles, artists, pixiv tags and AI tags, including Japanese and Chinese.
- **Folder**: browse by the folder the files live in.
- **Character** and **Series** dropdowns: populated from AI tags (the top 200 by file count) once tagging has run; pick one to show only matching files.
- **R-18** files follow the global **Blur R-18** setting.
- **View**: Grid or Natural layout.

## AI tagging

Pikura can tag untagged Library images in the background with the anime tagger (the same model Hoshi uses. Install it from [[Hoshi-AI-Assistant|Settings → Hoshi]]).

- **Auto-tag library images in the background** (checkbox on the Library page). Untagged images are tagged shortly after startup and after each scan. It pauses automatically while Hoshi is answering, and can be paused manually from the Library header (`Tagging 120 / 5,000…` with a Pause / Resume button).
- **Tag untagged**: run a pass on demand; it shares the same background runner, so it never overlaps with an automatic pass.

## Duplicates

**Find duplicates** groups exact duplicates (same file hash) and visually similar images. From the duplicates view you can send extras to the Recycle Bin.

## Maintenance

- **Fetch missing metadata**: fills in titles, artists and tags for files that were indexed without them.
- **Reverse search**: find where an image came from.
- Selecting files in the grid supports the usual multi-select gestures; double-click opens the artwork.

## Where the data lives

The index is a SQLite database under `%LOCALAPPDATA%\Pikura`. Removing a folder from the Library only removes it from the index. The files stay on disk.
