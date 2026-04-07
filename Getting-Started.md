# Getting Started

## Download

**[Download Fetch v0.2.0 (macOS, code-signed)](https://github.com/twitchyvr/Fetch/releases/latest/download/Fetch-v0.2.0-macOS.dmg)**

Or build from source:

## Prerequisites

1. **macOS 15.0 (Sequoia)** or later
2. **Xcode 16+** with Swift 6 toolchain
3. **XcodeGen**: `brew install xcodegen`
4. **yt-dlp**: `brew install yt-dlp`
5. **ffmpeg** (optional, for FFmpeg Lab): `brew install ffmpeg`

## Build from Source

```bash
git clone https://github.com/twitchyvr/Fetch.git
cd Fetch
xcodegen generate
xcodebuild -project Fetch.xcodeproj -scheme Fetch -configuration Debug SYMROOT="$(pwd)/build" build
open ./build/Debug/Fetch.app
```

## Run Tests

```bash
xcodebuild -project Fetch.xcodeproj -scheme FetchTests -destination 'platform=macOS' test
# 36 tests across 7 suites
```

## App Sections

| Section | Purpose |
|---------|---------|
| **New Download** | Paste URL, pick format, download. Batch mode, search URLs, playlists. |
| **Queue** | Active downloads with progress, cancel, retry. |
| **History** | Completed downloads with thumbnails, favorites, file tracking. |
| **Library** | Catalog with sort/filter/search, list+grid, JSON/CSV export. |
| **Stats** | Swift Charts — downloads by extractor, format, timeline. |
| **FFmpeg Lab** | Post-process any file — 8 operation panels. |
| **Presets** | 6 built-in + 5 AI presets + custom presets. |
| **Settings** | General, Downloads, Advanced configuration. |

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| Cmd+N | New Download |
| Cmd+Shift+V | Paste URL and fetch |
| Cmd+, | Settings |
| Return | Download / Next (in dialogs) |
| Escape | Cancel / Close sheet |

## Development Workflow

1. Create a feature branch: `git checkout -b feat/my-feature`
2. Edit `project.yml` for build settings (never `.pbxproj` directly)
3. After adding/removing files: `xcodegen generate`
4. Build and test
5. Open a PR against `main`
6. Every PR must reference a GitHub issue
