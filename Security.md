# Security

## Credential encryption

Pixora never stores your Pixiv credentials in plaintext. Both `PHPSESSID` and `RefreshToken` are encrypted before being written to disk.

| Platform | Encryption method |
|---|---|
| Windows | **DPAPI** (`CurrentUser` scope) — only your Windows user account on your machine can decrypt |
| macOS / Linux | **AES-256-GCM** with a key derived from your machine name + username, stored in `%APPDATA%/Pixora/.keyfile` |

Encrypted values are prefixed with `ENC:` in storage. If a legacy plaintext value is found on load, it is re-encrypted and saved automatically — no manual migration needed.

## Account profiles

Multi-account profiles are stored in `%APPDATA%\Pixora\accounts.json`. Credentials inside are always encrypted. The file is safe to back up.

## No telemetry

- Zero data is sent to any third-party service
- All network requests go directly to Pixiv's servers (`pixiv.net`, `i.pximg.net`, `oauth.secure.pixiv.net`)
- No analytics, no crash reporting services, no tracking

## Auto-update check

On startup, Pixora silently checks the [GitHub releases API](https://api.github.com/repos/pikura-app/pixora/releases/latest) for a newer version.

- If a newer version exists, a **dismissible banner** appears at the top of the app
- Clicking "Download update" opens the release page in your browser
- **Nothing is ever downloaded or installed automatically**

## Source code

Pixora is fully open source. You can audit exactly what it does:  
👉 https://github.com/pikura-app/pixora

## Responsible use

Pixora is a tool for managing content you are permitted to access. Please respect:
- Artist rights and terms of use
- Pixiv's [Terms of Service](https://www.pixiv.net/terms)
- FANBOX creator content restrictions
