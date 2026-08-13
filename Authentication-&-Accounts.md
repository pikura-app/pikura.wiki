# Authentication & Accounts

## Signing in

Pikura uses Pixiv's standard web login — no credentials are ever stored in plaintext.

1. Open **Settings → Account**
2. Click **Sign in with Pixiv**
3. The embedded browser opens — log in exactly as you would on pixiv.net
   - **Windows** — WebView2 (ships with Windows 11; [download for Windows 10](https://developer.microsoft.com/microsoft-edge/webview2/))
   - **Linux** — Playwright Chromium (auto-downloaded on first sign-in, ~150 MB)
4. Pikura automatically extracts your `PHPSESSID` cookie and OAuth refresh token after a successful login
5. Your User ID and display name are resolved and shown in the sidebar

![Pixiv connected](https://raw.githubusercontent.com/pikura-app/pikura/main/src/Pikura.Avalonia/Assets/FeatureHighlights/pixiv-connected.png)

## Multi-account support

You can add and switch between unlimited Pixiv accounts.

### Adding a second account

1. Click your **account chip** at the bottom of the sidebar
2. Click **+ Add account** in the flyout
3. Log in with the second account in the login window
4. The new account is added and becomes active immediately

### Switching accounts

1. Click the **account chip** (your name at the bottom of the sidebar)
2. All profiles are listed — the active one is highlighted
3. Click any profile to switch — session updates instantly, no restart needed

### What is stored per account

| Field | Stored |
|---|---|
| Pixiv User ID | Yes |
| Display name | Yes |
| PHPSESSID | Yes (encrypted) |
| OAuth refresh token | Yes (encrypted) |
| Per-account download root | Optional |

### Removing an account

Use **Settings → Account → Sign out** to clear the current session. To remove a specific profile, this can be done in the account flyout.

## Credential security

All sensitive fields (`PHPSESSID`, `RefreshToken`) are encrypted at rest:

- **Windows** — DPAPI (`CurrentUser` scope) — only decryptable by your Windows user on your machine
- **macOS / Linux** — AES-256-GCM with a key derived from machine name + username, stored in `%APPDATA%/Pikura/.keyfile`

Existing plaintext sessions from older versions are migrated to encrypted format automatically on next save.

## Profiles file

Profiles are stored at `%APPDATA%\Pikura\accounts.json`. Credentials inside are always encrypted — the file is safe to back up.
