# Architecture

## Concurrency Model

Fetch uses Swift 6 strict concurrency throughout:

| Component | Isolation | Role |
|-----------|-----------|------|
| `YTDLPService` | `actor` | All yt-dlp process execution. Never touches UI. |
| `DownloadManager` | `@Observable @MainActor` | Download queue, bridges actor ↔ UI |
| `DownloadTask` | `@Observable @unchecked Sendable` | Transient download state (not persisted) |
| `ClipboardMonitor` | `@Observable @MainActor` | Pasteboard polling on RunLoop.main |
| `NotificationService` | `@MainActor` singleton | UNUserNotificationCenter + Dock badge |

## Data Flow

```
User pastes URL
  → NewDownloadView calls manager.fetchMediaInfo()
    → YTDLPService.getMediaInfo() runs `yt-dlp --dump-json`
      → Returns MediaInfo + [FormatOption]
  → User picks format, clicks Download
    → DownloadManager.enqueue() creates DownloadTask
      → processQueue() starts download if under concurrency limit
        → YTDLPService.download() streams progress via callback
          → DownloadTask updates (progress, speed, ETA)
          → On completion: save to SwiftData, send notification, update badge
```

## Process Management

- `streamProcess()` uses `readabilityHandler` for async line-by-line output
- `shell()` uses `terminationHandler` with `LockedValue<Data>` buffers — never blocks the thread pool
- `onProcessStart` callback wires the `Process` handle into `DownloadTask.processHandle` for cancellation
- `didResume` guard prevents double continuation resume
- SIGTERM (exit code 15) treated as clean exit for user-initiated cancel

## Persistence

- **SwiftData** `@Model` classes: `Download` (history), `Preset` (saved configurations)
- Models store raw types only (String, Int, Date) — enum wrappers via computed properties
- `ModelContext` owned by the view hierarchy, passed to `DownloadManager` via `onAppear`
- Explicit `context.save()` after history insert for crash safety
- `savedTaskIDs` set prevents duplicate saves

## UI Architecture

- `NavigationSplitView` with sidebar + detail
- `SidebarSection` enum drives the detail view switch
- `@Environment(DownloadManager.self)` flows the manager to all views
- `AuroraView` uses `Canvas` + `TimelineView` at 30fps for animated backgrounds
- `ShimmerProgressViewStyle` for traveling gradient on progress bars
