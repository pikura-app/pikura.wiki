# Collections

Browse and download Pixiv's curated collections. A beta curation feature available at [pixiv.net/collection](https://www.pixiv.net/collection).

![Collections](https://raw.githubusercontent.com/wiki/pikura-app/pikura/images/collections.png)

## What are Pixiv Collections?

Collections are user-curated groups of artworks on Pixiv. Creators and users can assemble thematic sets of illustrations, and other users can browse and bookmark them. Pikura brings full collection support directly into the app.

## Browsing collections

### Featured collections

The Collections tab opens with a **Featured** view showing popular and trending collections in a collage layout. Scroll to discover curated artwork sets from the community.

### All collections

Switch to the **All** tab to browse the complete list of public collections.

### Opening a specific collection

1. Click any collection tile to open its detail view
2. Or paste a **collection URL** or **collection ID** directly into the search bar

![Browsing collections](https://raw.githubusercontent.com/pikura-app/pikura/main/src/Pikura.Avalonia/Assets/FeatureHighlights/collections-see-view.gif)

## Collection detail view

When you open a collection, you can see:

- **Collection title and caption**: the curator's description
- **Artwork grid**: all artworks in the collection displayed as browsable cards
- **Creator's other collections**: discover more from the same curator
- **R-18 filter**: toggle to show or hide R-18 content within the collection

## Downloading collections

| Action | How |
|---|---|
| Download selected | Check individual artworks, then click **Download Selected** |
| Download entire collection | Click **Download All**: all artworks are saved into a single folder |

Downloaded collections are organized into a folder named after the collection.

## Bookmarking collections

- Click the **bookmark icon** on any collection tile to bookmark the collection itself on your Pixiv account
- Bookmarked collections appear in the **Bookmarked Collections** tab under [[Bookmarks]]

## Comments

- **Read comments** on any collection
- **Post comments**: text comments and sticker comments are supported
- **Reply** to existing comment threads
- **Delete** your own comments after confirmation
- Pixiv custom-emoji shortcodes are supported in comments

![Comments](https://raw.githubusercontent.com/pikura-app/pikura/main/src/Pikura.Avalonia/Assets/FeatureHighlights/comments.gif)

## Context menu

Right-click any collection tile for quick actions:

- **Open on pixiv.net**: opens the collection in your browser
- **Copy collection link**: copies the URL to your clipboard

## Notes

- Pixiv does not provide a dedicated API for collections. Pikura scrapes collection data from the page's embedded Next.js payload
- Collections is a Pixiv beta feature; availability may change


## Improvements in v2.9

- **Collection-named Collage tabs & downloads:** Opening a Collage from a Collection names the Collage tab after the Collection, and downloading the Collage saves to a matching sanitized folder/job name (with numeric suffixes for duplicates).
- **Badges & Tags across all layouts:** Badges and Tags toggles work consistently in Fixed, Natural, and List layouts.
- **Cleaner toolbar:** Deduplicated controls and a condensed header make Collections easier to scan.
