# Schedules

Automate downloads so Pixora runs them for you — no manual intervention needed.

## Schedule types

| Type | What it downloads |
|---|---|
| **Followed Artists** | New works from all artists you follow on Pixiv |
| **Specific Artists** | Works from a curated list of artist IDs you configure |
| **Daily Rankings** | A full ranking snapshot (mode + content type configurable) |
| **Bookmarks** | Your latest public or private bookmarks |

## Trigger modes

| Trigger | Description |
|---|---|
| **Daily at time** | Runs at a specific HH:MM every day (e.g. 3:00 AM) |
| **Every N hours** | Interval-based (e.g. every 6 hours) |
| **On startup** | Runs once each time Pixora launches |
| **Once** | Runs at a specific date/time, then disables itself |

## Creating a schedule

1. Go to **Downloads → Schedules**
2. Click **＋ New Schedule**
3. Choose a **type** and **trigger**
4. Configure type-specific options (see below)
5. Optionally override download settings
6. Click **Save**

### Followed Artists options

- **Artist limit** — max number of followed artists to process (default: all)
- **Page range** — e.g. `1-5` to only grab the 5 most recent pages per artist

### Specific Artists options

- Add artists by user ID
- Each artist can have its own **page range**

### Daily Rankings options

- **Ranking mode** — daily, weekly, monthly, etc.
- **Content type** — all, illust, ugoira, manga
- **Date** — optional fixed date; leave blank for "today"

### Bookmarks options

- Public or private bookmarks

## Per-schedule settings override

Each schedule can override global settings:

- Download root folder
- Folder / filename templates
- Content filters (skip AI, skip R-18, etc.)
- Leave blank to use global settings

## Schedule list

The schedule list shows:

| Column | Description |
|---|---|
| Name | Your chosen name |
| Type | Followed Artists / Specific Artists / etc. |
| Trigger | Daily at 3:00 AM / Every 6 h / etc. |
| Artists | Summary of configured artists |
| Last run | Timestamp of last execution |
| Next run | Calculated next execution time |
| Error | Last error message if applicable |
| Enabled | Toggle on/off |

## How the executor works

- A background timer checks every minute for due schedules
- On startup, all **On Startup** schedules execute immediately
- Failed schedules log the error and continue — they won't block other schedules
- Each schedule records `LastRunAt`, `NextRunAt`, and `LastError` in the database
