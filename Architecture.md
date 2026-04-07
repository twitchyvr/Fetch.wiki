# Architecture

## System Overview

Fetch is a native macOS app (SwiftUI, Swift 6, macOS 14+) wrapping yt-dlp and FFmpeg. Zero external Swift dependencies.

```
┌─────────────────────────────────────────────────────┐
│                    FetchApp.swift                     │
│  WindowGroup · MenuBarExtra · Settings · Commands    │
├─────────────┬───────────────────────┬───────────────┤
│   Views (18) │    Services (9)       │  Models (3)   │
│             │                       │               │
│ ContentView │ YTDLPService (actor)  │ Download      │
│ NewDownload │ FfmpegService (actor) │ Preset        │
│ Queue       │ DownloadManager       │ FormatOption  │
│ History     │ ClipboardMonitor      │ + MediaInfo   │
│ Library     │ NotificationService   │ + PlaylistInfo│
│ Stats       │ URLParser             │               │
│ FFmpegLab   │ SpotlightService      │               │
│ Presets     │ AppIntentsProvider    │               │
│ Onboarding  │ TextAnalysisService   │               │
│ + 9 more    │                       │               │
└─────────────┴───────────────────────┴───────────────┘
```

## Concurrency Model

| Component | Isolation | Why |
|-----------|-----------|-----|
| `YTDLPService` | `actor` | Process I/O must not block UI |
| `FfmpegService` | `actor` | Same — async process execution |
| `DownloadManager` | `@Observable @MainActor` | Drives UI, owns the queue |
| `DownloadTask` | `@Observable @unchecked Sendable` | Transient state; properties copied to locals before crossing actor boundaries (#71) |
| `ClipboardMonitor` | `@Observable @MainActor` | Reads NSPasteboard on main RunLoop |
| `NotificationService` | `@MainActor` singleton | UNUserNotificationCenter |
| `SpotlightService` | `@MainActor` singleton | CoreSpotlight indexing |

## Security Architecture

| Layer | Defense | Issue |
|-------|---------|-------|
| Process execution | `Process.arguments` array (no shell) | Never interpolates into shell strings |
| URL validation | http/https only in fetchInfo() | #93 |
| Path traversal | `sanitizeFilename()` + prefix check | #70 |
| Dangerous flags | Deny-list: --exec, --batch-file, etc. | #94 |
| Password handling | Warning label, recommend cookies | #75 |
| Data races | Task properties copied before detached | #71 |

## Data Flow

```
User pastes URL
  → fetchInfo() validates scheme (http/https only)
  → Detects: search URL? → ytsearch → PlaylistPickerView
  → Detects: playlist? → --flat-playlist → PlaylistPickerView
  → Single video → --dump-json → MediaInfo → format picker
  → User clicks Download
  → DownloadManager.enqueue() → sanitizeFilename() for playlist paths
  → processQueue() → startDownload() → YTDLPService.download()
  → Progress via streamProcess() + readabilityHandler
  → On complete: save to SwiftData, Spotlight index, notify, update badge
```

## Architectural Decision Records

### ADR-1: No App Sandbox
**Decision:** Sandbox disabled in entitlements.
**Reason:** `Process()` cannot execute arbitrary binaries (yt-dlp, ffmpeg) inside the sandbox.
**Mitigation:** Binary paths validated via `isExecutableFile`, only known system locations checked.

### ADR-2: Zero External Dependencies
**Decision:** No SPM packages. Everything uses system frameworks.
**Reason:** Reduces supply chain risk, keeps bundle small (6MB), eliminates version conflicts.

### ADR-3: XcodeGen for Project Generation
**Decision:** `project.yml` is source of truth. `.xcodeproj` is generated.
**Reason:** Avoids `.pbxproj` merge conflicts. `project.yml` is human-readable.

### ADR-4: AGPL-3.0 License
**Decision:** Most restrictive widely-recognized open source license.
**Reason:** Copyleft ensures derivatives remain open. Network use counts as distribution.
