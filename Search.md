# Search

Global search across Pixiv's entire library — not limited to your followed artists. Search for illustrations, manga, novels, and users from a single tab.

![Search tab](https://raw.githubusercontent.com/pikura-app/pikura/main/src/Pikura.Avalonia/Assets/FeatureHighlights/search-tab.gif)

## Search categories

| Category | Description |
|---|---|
| Illustrations | Search for illustrations and ugoira (animated works) |
| Manga | Search for manga-type works |
| Novels | Search for text-based novels |
| Users | Search for Pixiv users by name |

## Entering a search

1. Type your query into the search bar
2. Select a category (Illustrations is the default)
3. Press **Enter** or click **Search**
4. Results appear as browsable artwork cards

## Popular Tags

When the search bar is focused, **Popular Tags** are shown as clickable chips below the search bar. Click any tag to instantly search for it.

![Popular tags](https://raw.githubusercontent.com/pikura-app/pikura/main/src/Pikura.Avalonia/Assets/FeatureHighlights/popular-tags.png)

## Search History

Your last **25 searches** are saved with the filters you used at the time. Click the search bar to see a **History dropdown** — click any previous search to re-run it with the same filters.

![Search history](https://raw.githubusercontent.com/pikura-app/pikura/main/src/Pikura.Avalonia/Assets/FeatureHighlights/search-history.png)

## Advanced filters

Expand the filter panel to fine-tune results:

| Filter | Options |
|---|---|
| Target mode | `s_tag` (partial tag match), `s_tag_full` (exact tag match), `s_tc` (title and caption) |
| Work type | Illustration and Ugoira, Illustration only, Ugoira only |
| Aspect ratio | Portrait, Square, Landscape |
| Tool | Filter by tool used (e.g. Clip Studio Paint, Photoshop) |
| Date range | Start and end date |
| Dimensions | Minimum / maximum width and height |
| Bookmark count | Minimum / maximum bookmarks |
| AI filter | Display or hide AI-generated works |
| Sort | By date (default), By popularity (Pixiv Premium only) |

### Keyword inclusion / exclusion

- Use spaces to include multiple keywords: `cat girl`
- Use `-` to exclude keywords: `cat -dog`
- Combine freely: `landscape sunset -photo`

## View in new tabs

Select artworks from search results and open them in their own inline viewer tabs for side-by-side browsing.

## Downloading search results

| Action | How |
|---|---|
| Download selected | Check artworks, click **Download Selected** |
| Download all results | Click **Download All** to download every artwork matching your search |

## Advanced filtering

Search results can be further filtered client-side with the same tools available across the app:

| Filter | Description |
|---|---|
| R-18 toggle | Show or hide R-18 content |
| AI filter | Show or hide AI-generated content |
| Tag blocklist | Hide artworks matching blocked tags |
| Title blocklist | Hide artworks matching blocked titles |
| Member ID blocklist | Hide artworks from blocked artists |

## Notes

- Search uses Pixiv's live search API and requires a signed-in account
- Sort by popularity is a Pixiv Premium feature — free accounts can only sort by date
- Results are paginated; scroll or click Next to load more
