# Viewed History

Every artwork you open in Pikura's inline viewer is automatically recorded in your local browsing history. Unlike Pixiv's own history (which is capped for non-Premium users), Pikura's Viewed History is unlimited and stored entirely on your machine.

![Viewed History](https://raw.githubusercontent.com/pikura-app/pikura/main/src/Pikura.Avalonia/Assets/FeatureHighlights/viewed.png)

## View modes

| Mode | Description |
|---|---|
| Default | Standard grid of artwork cards in chronological order |
| Grouped | Per-day collage thumbnails showing up to 4 preview images per day |
| List | Full date labels with artwork details in a list layout |

## Navigating history

### Calendar

Click the **calendar icon** to open a date picker and jump directly to any past day. Days with viewed artworks are highlighted.

### Scrolling

Scroll through your history chronologically. In **Grouped** mode, each day appears as a collapsible section with preview thumbnails.

## Clearing history

Clear your browsing history from the toolbar:

| Option | Description |
|---|---|
| Past hour | Remove artworks viewed in the last 60 minutes |
| Past day | Remove artworks viewed in the last 24 hours |
| Past week | Remove the last 7 days of history |
| Past month | Remove the last 30 days of history |
| Past year | Remove the last year of history |
| All time | Clear your entire viewing history |

## Auto-clear

In **Settings → Viewed History**, you can set history to clear automatically after a configurable retention window (e.g. keep the last 30 days, auto-delete anything older).

## Context menu

Right-click any artwork in the Viewed History for quick actions:

- Open in inline viewer
- Open on pixiv.net
- Download
- Like / Bookmark / Follow
- Copy artwork ID
- Remove from history

## Advanced filtering

Filter viewed history with the same tools available across the app:

| Filter | Description |
|---|---|
| R-18 toggle | Show or hide R-18 content |
| AI filter | Show or hide AI-generated content |
| Tag blocklist | Hide artworks matching blocked tags |
| Title blocklist | Hide artworks matching blocked titles |
| Member ID blocklist | Hide artworks from blocked artists |

## Data storage

Viewed history is stored in a local SQLite database. No data is sent anywhere. The database can be backed up or moved between machines.
