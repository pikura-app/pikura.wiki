# Building from Source

## Prerequisites

| Tool | Version |
|---|---|
| [.NET SDK](https://dotnet.microsoft.com/download) | 10.0 or later |
| [Git](https://git-scm.com) | Any recent version |
| Windows (for DPAPI) | Windows 10/11 recommended |
| WebView2 Runtime | Required for login — ships with Windows 11; [download for Windows 10](https://developer.microsoft.com/microsoft-edge/webview2/) |

## Clone

```bash
git clone https://github.com/pikura-app/pixora.git
cd pixora
```

## Build

```bash
dotnet build src/Pixora.Avalonia/Pixora.Avalonia.csproj -c Debug
```

## Run

```bash
dotnet run --project src/Pixora.Avalonia/Pixora.Avalonia.csproj
```

## Publish (self-contained)

### Windows x64

```bash
dotnet publish src/Pixora.Avalonia/Pixora.Avalonia.csproj \
  -c Release -r win-x64 --self-contained true \
  -p:PublishSingleFile=true -o publish/win-x64
```

### macOS x64

```bash
dotnet publish src/Pixora.Avalonia/Pixora.Avalonia.csproj \
  -c Release -r osx-x64 --self-contained true \
  -p:PublishSingleFile=true -o publish/osx-x64
```

### Linux x64

```bash
dotnet publish src/Pixora.Avalonia/Pixora.Avalonia.csproj \
  -c Release -r linux-x64 --self-contained true \
  -p:PublishSingleFile=true -o publish/linux-x64
```

## Project structure

```
src/
├── Pixora.Core/          # Business logic, services, models, settings
│   ├── Services/         # PixivClient, DownloadService, ScheduleExecutor, etc.
│   ├── Settings/         # AppSettings, SettingsService, CredentialStore, AccountService
│   ├── Models/           # ArtworkPreview, DownloadJob, etc.
│   └── Data/             # SQLite repositories
└── Pixora.Avalonia/      # UI layer (Avalonia)
    ├── Views/            # AXAML views
    ├── ViewModels/       # MVVM view models
    └── Services/         # UI services (navigation, dialogs, notifications)
```

## CI/CD

Releases are built automatically via GitHub Actions (`.github/workflows/release.yml`) for Windows x64, macOS x64, and Linux x64 when a version tag is pushed.
