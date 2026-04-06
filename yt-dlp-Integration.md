# yt-dlp Integration

Fetch never hardcodes yt-dlp behavior. Everything is discovered at runtime.

## Binary Discovery

`YTDLPService.findBinary()` searches in order:
1. `which yt-dlp` (respects user PATH)
2. `/opt/homebrew/bin/yt-dlp` (Apple Silicon Homebrew)
3. `/usr/local/bin/yt-dlp` (Intel Homebrew)
4. `/usr/bin/yt-dlp`

Result is cached for the session.

## Format Discovery

```
yt-dlp --dump-json --no-download --no-playlist <url>
```

Returns JSON with all available formats. Parsed into `MediaInfo` + `[FormatOption]`.

## Progress Tracking

```
yt-dlp --progress-template "download:%(progress._percent_str)s\t%(progress._speed_str)s\t%(progress._eta_str)s\t%(progress._total_bytes_str)s\t%(progress.status)s"
```

Tab-separated fields parsed line-by-line via `streamProcess()`.

## Option Discovery

```
yt-dlp --help
```

Parsed by `OptionParser` into `[OptionCategory]` for dynamic settings UI.

## Supported Sites

```
yt-dlp --list-extractors
```

Returns 1800+ extractor names. Used for the "Supported Sites" count in Settings.

## Process Lifecycle

- All processes run via `terminationHandler` (never `waitUntilExit`)
- `readabilityHandler` drains pipe data asynchronously to prevent >64KB deadlock
- `onProcessStart` callback exposes `Process` handle for cancellation
- SIGTERM (15) is treated as clean exit for user-initiated cancel
- App quit triggers `cancelAll()` via `willTerminateNotification`
