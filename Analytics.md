# Analytics

Visualise your download history and usage patterns.

![Analytics](https://raw.githubusercontent.com/wiki/pikura-app/pikura/images/analytics.png)

## Available statistics

- **Total artworks downloaded**: lifetime count
- **Downloads over time**: chart showing activity by day/week/month
- **Top downloaded artists**: ranked by number of works downloaded
- **Success / failure ratio**: completed vs failed jobs
- **File size statistics**: total data downloaded

## Data source

Analytics are computed from the local SQLite download database at `%APPDATA%\Pikura\downloads.db`. No data is sent anywhere.

## Notes

- Analytics update in real time as downloads complete
- Historical data is preserved across app restarts
- The database can be backed up or moved between machines
