# FANBOX

Download content from Pixiv FANBOX creator pages.

## Searching for content

| Method | Input |
|---|---|
| By creator ID | The creator's FANBOX ID (e.g. `username`) |
| By post ID | The numeric post ID from the FANBOX URL |

## Post information displayed

- Title
- Creator name and ID
- Publish date/time
- Fee required (JPY)
- Adult content flag
- Image count

## What gets downloaded

| Item | Controlled by |
|---|---|
| Cover image | Always, or only when post is not restricted (configurable) |
| Content images | All images in the post body |
| Metadata `.txt` file | Enabled via **Settings → Storage → Write info file** |
| HTML export | Enabled via **Settings → Storage → Write FANBOX HTML** |

### Metadata `.txt` file contents

```
Title: ...
Post ID: ...
Creator: ... (creatorId)
Published: YYYY-MM-DD HH:MM:SS
Fee Required: N JPY
Adult Content: true/false
Image Count: N

Body:
(post body text if available)
```

## Filename templates

FANBOX filenames support these tokens:

| Token | Value |
|---|---|
| `%artist%` | Creator display name |
| `%member_id%` | Creator user ID |
| `%creator_id%` | Creator ID (slug) |
| `%image_id%` | Post ID |
| `%title%` | Post title |
| `%urlFilename%` | Original server filename |
| `%image_ext%` | File extension |

### Default templates

| File type | Default |
|---|---|
| Cover | `FANBOX %artist% (%member_id%)\%urlFilename% - %title%` |
| Content images | `FANBOX %artist% (%member_id%)\%urlFilename% - %title%` |
| Info file | `FANBOX %artist% (%member_id%)\%urlFilename% - %title%.txt` |

## Automating FANBOX downloads

Use a **Batch Download → FANBOX** job or set up a [[Schedules]] entry to run automatically.
