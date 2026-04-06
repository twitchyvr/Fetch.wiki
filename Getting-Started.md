# Getting Started

## Prerequisites

1. **macOS 14.0 (Sonoma)** or later
2. **Xcode 16+** with Swift 6 toolchain
3. **XcodeGen**: `brew install xcodegen`
4. **yt-dlp**: `brew install yt-dlp`
5. **ffmpeg** (optional, for format merging): `brew install ffmpeg`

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
```

## Development Workflow

1. Create a feature branch: `git checkout -b feat/my-feature`
2. Make changes — edit `project.yml` for build settings, never `.pbxproj`
3. After adding/removing files: `xcodegen generate`
4. Build and test
5. Open a PR against `main`

## Adding a New View

1. Create `Fetch/Views/MyView.swift`
2. Add a case to `SidebarSection` in `ContentView.swift`
3. Add the case to the `switch` in `ContentView.body`
4. Run `xcodegen generate`

## Adding a New Model

1. Create `Fetch/Models/MyModel.swift` with `@Model`
2. Add it to `.modelContainer(for:)` in `FetchApp.swift`
3. Run `xcodegen generate`
