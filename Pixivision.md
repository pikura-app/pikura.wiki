# Pixivision

Browse [pixivision.net](https://www.pixivision.net)'s editorial article feed directly within Pikura — artist interviews, featured spotlights, illustration tutorials, and themed showcases.

![Pixivision](https://raw.githubusercontent.com/pikura-app/pikura/main/src/Pikura.Avalonia/Assets/FeatureHighlights/pixivision.png)

## Browsing articles

The Pixivision tab loads the latest articles from pixivision.net with a card-based layout. Each card shows:

- Article thumbnail
- Title and subtitle
- Category tag
- Publication date

### Pagination modes

| Mode | Description |
|---|---|
| Paginated | Browse page by page with Next / Previous controls |
| Autoload | New articles load automatically as you scroll to the bottom |

### Date filtering

Filter articles by time period:

| Filter | Description |
|---|---|
| Day | Articles from the last 24 hours |
| Week | Articles from the last 7 days |
| Month | Articles from the last 30 days |
| Year | Articles from the last year |
| Custom range | Pick a start and end date |

Use the built-in **calendar** to jump directly to articles from any specific date.

## Reading articles

Click any article card to open the article detail view within Pikura:

- Full article text and images are rendered inline
- **Embedded Pixiv artworks** are displayed as interactive cards — click to open them in the inline viewer
- Navigate back to the article list or use the calendar to jump to other dates

## Saved articles

- Click the **save icon** on any article to save it for later
- Saved articles are stored locally and accessible from the **Saved** section
- Unsave articles at any time

## Sidebar features

The Pixivision sidebar displays:

- **Monthly Ranking** — the current month's top illustrations
- **Featured** — the current editorial picks

Toggle it with the **Featured** button in the toolbar.

### Resizing the sidebar

The slider next to the **Featured** toggle sets the sidebar's width (200–520 px). Thumbnails and title text scale with it, so widening the panel genuinely makes the artwork bigger rather than just stretching the text column — handy when the default size truncates every title.

The width is remembered between sessions.

## Inline viewer integration

Artworks embedded in Pixivision articles can be opened in Pikura's inline viewer with full functionality:

- View full-resolution images
- Navigate between artworks
- Like, bookmark, and follow directly from the viewer
- Open in new viewer tabs

## Advanced filtering

Filter Pixivision content with the same tools available across the app:

| Filter | Description |
|---|---|
| R-18 toggle | Show or hide R-18 content |
| AI filter | Show or hide AI-generated content |
| Tag blocklist | Hide artworks matching blocked tags |
| Title blocklist | Hide artworks matching blocked titles |
| Member ID blocklist | Hide artworks from blocked artists |

## Notes

- Pixivision does not have a supported public API — Pikura scrapes the public site
- You must be signed in for full article and artwork access
- Content updates whenever you refresh or navigate to a new page
