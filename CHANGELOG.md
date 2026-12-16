# Changelog

## v1.0.0: unreleased

### Breaking
- **New Android signing key.** Releases are now signed with a dedicated release key instead of the shared debug key, so 1.0 cannot be installed over a beta. Export your config, uninstall the beta, install 1.0, then import the config. The in-app updater shows these steps for pre 1.0 builds instead of trying to install. See the README section "Upgrading from the beta".

### New features
- **Language selector (English, French, German)** in Settings, stored in the Core `language` setting. Every screen is translated.
- **Batch rename** from the Library (long press to select files): choose a template, preview the new names, then apply. Nothing is renamed without a preview for the current template, and rows with errors cannot be applied.
- **Audio analyzer** for selected files (verdict, confidence, sample rate, bit depth, spectrum cutoff, tempo, key).
- **Artist tag options**: "First artist only" and a custom artist separator.
- **Extension activation prompt**: after installing an extension, the app lists the hosts it can contact and its permissions and asks before enabling it. Nothing is enabled implicitly.
- **Unsigned iOS IPA** attached to releases for AltStore and SideStore.

### Fixes
- **Sources screen read keys Core never sends** (sources list, preferred source, Qobuz fields). It now reads the real response shapes, takes labels from Core (extension sources included), and shows the source order Core returns instead of an invented default. If Core cannot be read, an error with a Retry button is shown.
- **"Fallback" switch relabelled "Quality fallback"**: it controls retrying at a lower quality, not switching sources (that is the source order).
- **Source status** shows "Configured" or "Not configured" only; the app no longer claims a source is "OK" or "live".
- **Extension registry**: sources you add are now browsed (partial results shown if one fails), and a registry failure no longer hides the "add source" section. Source URLs must be `https://github.com/<owner>/<repo>` and are checked before being sent to Core.
- **Extension sign-in fields** never display stored secrets; configured fields show a "Configured" hint and an empty field keeps the stored value.
- **Core errors are translated** (extension error codes) instead of showing raw exception text.
- **Download queue restored twice at startup**: the extra restore call was removed, Core restores it itself.
- **Credentials saved stale config**: saving Qobuz credentials or the preferred source now refreshes the cached config so later saves cannot overwrite them.
- **Update progress spinner stayed on screen** while the activation prompt was open.
- **Config export kept some secrets**: the Jellyfin API key and the user and password written in proxy and endpoint URLs are now removed from the exported file (Core v0.32.1).
- **Automatic update, review fixes** (#14): `+build` metadata is stripped before counting versions behind; a download that fails mid-stream deletes its partial file; the `checksums.txt` fetch and the APK download check the HTTP status instead of treating a 403 or 404 as a checksum problem; a retry after a cancelled install reuses the already verified file; the check throws on a non-Android platform so the blocked screen shows an error instead of a dead end; the cold-start check now writes its 24 hour throttle timestamp, so a resume shortly after launch no longer fires a second check; the app-level provider watch lives in its own `Consumer` and is no longer rebuilt on unrelated rebuilds.

### Build and tooling
- Core is pinned in `CORE_VERSION` (v0.32.1). `libflacidal.so` is no longer tracked by git; `tool/build_core.sh` builds it and refuses an older or mismatched Core. A build without the libraries fails with an explicit message.
- Release builds fail unless signing is configured; CI signs with a release keystore and rejects any APK carrying the Android debug certificate.
- CI runs `flutter analyze --fatal-infos --fatal-warnings` and `flutter test --coverage` and fails on any error.
- `palette_generator` (discontinued) replaced by the Flutter SDK; see `docs/dependencies.md` for the other dependencies.
- The state of an endpoint (live or down) is not shown: Core does not expose it yet. This will be added when a Core release provides it.
- `FlacCore` talks to the Core through a string-level `CoreTransport`, with `callResult` and `callResultAsync` helpers that unwrap the result payload, so provider tests run against a fake transport instead of the native library.

### flacidal-core v0.21.1 to v0.32.1 changes included in this release
Beta.12 shipped Core v0.21.1. This release pins Core v0.32.1 (`CORE_VERSION`). Everything that changed in the Core in between:

**v0.21.2**
- A self-hosted endpoint reachable at a Tailscale or Headscale tailnet IP (CGNAT range `100.64.0.0/10`) is no longer rejected as insecure.
- Browsing a GitHub-hosted extension registry no longer returns 404 on every entry: the Core now requests `extension.json`, the real manifest name.

**v0.22.0**
- New `dateFormat` setting for the DATE tag (`full` or `year`), applied to FLAC and MP3 files.
- Every log entry is also written to a rotated `flacidal.log` in the data directory (5 MB, two backups).
- New `language` field in the config (automatic, `en`, `fr` or `de`), used by the language selector.

**v0.23.0**
- Rename templates containing `..`, an absolute path or a drive letter are rejected, and `{artist}/{album}/{title}` creates the missing sub-folders.

**v0.24.0**
- Endpoints start as `untested` and become `live` only after a real success or a successful probe; per-endpoint probes with three reference tracks; a failed probe never blacklists an endpoint. Soulseek reports `untested` until a connection or download succeeds.

**v0.25.0**
- Tidal requests are bounded to 6 seconds and a stream failure carries an actionable message.
- The Qobuz fallback is guarded against a missing service or source.
- The Soulseek login goroutine no longer dereferences closed listeners.
- Control characters are stripped from m3u8 entries.
- Swallowed cache, tag and rotation errors are logged, and empty lists are returned as arrays.
- `config.json` is written atomically with owner-only permissions.
- The conversion output folder is created when missing and ffmpeg errors are summarized.

**v0.26.0**
- The download folder is validated and listing errors are reported instead of looking like an empty library.

**v0.27.0**
- The file listing reads only FLAC headers and keeps a per-file cache.

**v0.28.0**
- The whole application is built once in `core.New`; `NewCore(dataDir)` stays as a wrapper, so the mobile bridge is unchanged. `Core.ApplyConfig` reconfigures every component without a restart and the config is owned by the Core.
- New default source order (self-hosted first, then public sources, Soulseek last) with a one-time migration of the saved order; a saved order without Soulseek gets it appended last.
- Behavior for the app: the persisted download queue is restored at startup, per-track history is recorded for every finished job, m3u8 generation, skipping unavailable tracks, Jellyfin and the YouTube fallback follow the config from startup, the number of workers follows `concurrentDownloads` (4 by default), Amazon is always registered, the Soulseek client is registered only when `soulseekEnabled` is true, the default download folder is created and the default quality and file name format are applied when empty, and the Qobuz fallback is set only when Qobuz is enabled and available.

**v0.29.0**
- The native client is the only Soulseek engine; `sldl` and `Config.SoulseekBinaryPath` are removed (existing configs still load).
- New connection test (`TestSoulseekLogin`) on a throwaway session and a `SoulseekHealth` status that stays `untested` until a login or download succeeds. Server login refusals are reported instead of ending in a timeout.
- Leftover partial Soulseek downloads are removed on the first session and `Close` no longer waits for a login or transfer in progress.

**v0.30.0**
- One management entry point for extensions (list, install, install from registry, uninstall, enable, credentials, registries, browse, effective source order). The official registry is offered on first launch.
- Hardened install (valid ids, `https` zips of at most 5 MiB, atomic install, outbound calls confined to the declared host and the `network` permission).
- Mobile impact: an extension installed through `installExtension` arrives disabled and must be enabled with `enableExtension`; `getExtensions` returns `ExtensionInfo` (`manifest`, `enabled`, `hosts`, `authSet`, `category`) without `authData` or `dir`; errors carry stable codes (`extension.invalid_id`, `extension.reserved_id`, `extension.insecure_url`, `extension.too_large`, `extension.invalid_zip`, `extension.invalid_manifest`, `extension.not_found`, `extension.invalid_auth_field`, `extension.registry`); `setSourceOrder` accepts the id of an installed extension.
- Registry installs and updates are tied to what was listed, and an update keeps credentials only while the extension talks to the same host, scheme and port.

**v0.31.0**
- `LogBuffer.Subscribe` delivers each new log entry (non blocking, bounded per subscriber).

**v0.32.0**
- Tidal album search results carry the record label (first 20 results).
- `deleteFile` accepts `.m4a` files as well as FLAC. The `listFiles` RPC used by the Library is unchanged and still lists FLAC only.
- A Dolby Atmos request fails instead of falling back to another quality.
- Go-only additions not used by the app yet: per-request quality, `.m4a` listing, batch analysis with a CSV or JSON report.

**v0.32.1**
- Config export also blanks the Jellyfin API key and removes the user and password from every URL setting (proxy, Jellyfin, custom and priority endpoints).

## v0.8.0-beta.12: 2026-09-23

### New features
- **Automatic update checks and installs**: the app now checks for updates at cold start and on resume (throttled to once per 24h), comparing against every published release tag rather than just the newest, since this repo has no stable release yet. A user 3 or more releases behind is blocked with a full-screen prompt until they update; updating downloads the universal APK, verifies its SHA256 checksum, and triggers the system install intent. `AndroidManifest.xml` gained `REQUEST_INSTALL_PACKAGES`, required to trigger that install prompt.
- **Config export/import** (Settings > About): wired to the existing `exportConfig`/`importConfig` Core RPCs. Export picks a destination folder and writes a fixed filename; import picks a JSON file and refreshes the settings screen with the freshly written config.
- **Foreground service now starts on any active download queue**, not just while a screen is actively watching it: a container-level listener starts the service the moment the queue becomes non-empty and stops it once it fully drains, including the cold-start case where a persisted queue is restored before the app UI is even up.
- **About screen shows the real build version** instead of a hardcoded string, read via `package_info_plus`.
- **Core dependency bump to v0.21.1**: same fixes as [FLACidal v4.17.2](https://github.com/kushiemoon-dev/FLACidal/releases/tag/v4.17.2), a Tidal manifest gap that could blacklist a healthy endpoint, and a metadata endpoint failure that never surfaced on the Status page.

### Fixes
- **Config import silently overwrote stored Tidal, Soulseek and Qobuz credentials with blanks, with no warning**: a fresh export has them redacted, and import wrote that straight back without confirmation. Import also left the download-options provider stale, so a later option change would overwrite the just-imported values.
- **Download format picker offered conversion formats Android can't produce**: Android has no ffmpeg conversion path, so the picker is now restricted to FLAC only.
- **The convert dialog could still be opened without ffmpeg available** from the library page, the one entry point that hadn't been guarded yet; it now shows an unavailable message like the dedicated Conversion page already did.
- **Consecutive beta releases stopped installing as updates over the previous beta** (`INSTALL_FAILED_UPDATE_INCOMPATIBLE`): CI was generating a fresh, throwaway debug keystore on every run instead of reusing a persisted one, so each beta ended up signed with a different key.

## v0.8.0-beta.11 — 2026-08-27

### New features
- **Extensions permissions disclosure** — The extensions page now shows an extension's declared `permissions` (storage access, file deletion, library re-enrichment, etc.) before install/activation, on both the Installed and Browse tabs, so users can make informed decisions about which extensions to trust.
- **Update detection in Browse tab** — The Browse tab now distinguishes "Update available" from "Installed, up to date" for already-installed extensions by comparing the registry's version string against the locally installed version, matching desktop's behavior.
- **Core dependency bump to v0.21.0** — this build also pulls in [flacidal-core v0.21.0](https://github.com/kushiemoon-dev/flacidal-core/releases/tag/v0.21.0): the new metadata-extension capability (structured track metadata supplied by extension plugins) is what makes the permissions and update-badge UI above meaningful, and separately, embedded covers now always get fetched over the network and written to the tag whenever a download job has a `CoverURL`, even with zero metadata extensions installed — previously this never fetched. That cover-art change is a deliberate upstream behavior change and affects every mobile user, not just extension users.

### Fixes
- **Tapping Update on an extension left the same enabled button on screen with no feedback**: the Browse tab's trailing-widget logic checked for an available update before checking whether an install was already in flight, so the loading spinner was unreachable during an update (it only became true after the RPC finished), which also left no guard against a second concurrent install request for the same extension.

## v0.8.0-beta.10 — 2026-08-27

### New features
- **Self-hosted priority endpoints (Tidal/Qobuz/Amazon)** — same fix as [FLACidal v4.17.0](https://github.com/kushiemoon-dev/FLACidal/releases/tag/v4.17.0). Until now the setting existed on desktop but wasn't wired to anything on any platform, so self-host just sat there unused while the public pool took all the traffic and got rate-limited. Mobile gets the config field for the first time here — Settings now has a self-host endpoints section per source. Root cause and pool rework live in [flacidal-core v0.20.0](https://github.com/kushiemoon-dev/flacidal-core/releases/tag/v0.20.0).

### Fixes
- Silent-failure bug where saving Settings could fail with no error shown at all if `FlacCore` hadn't finished initializing.

### Known limitation
The config round-trip (setting an endpoint → it actually reaching the download engine) hasn't been confirmed on a real device yet — this build is a test release specifically for that. No status/health display for self-host on mobile yet either (desktop-only for now).

## v0.8.0-beta.9: 2026-08-21

### Fixes
- **Fetching or installing an extension froze the UI**: both calls went through a blocking native call on the Flutter UI isolate instead of the async goroutine+callback path. Now async, with a per-extension spinner shown during install and a guard against double-tapping install on the same extension.
- Native library synced with flacidal-core v0.19.0.

## v0.8.0-beta.8: 2026-08-12

### New features
- **Soulseek credentials UI**: username/password fields added to the Sources page, mirroring the existing Qobuz credentials pattern.

### Fixes
- Search filter row could overflow the screen; now wrapped in a horizontal scroll.
- Native library rebuilt against flacidal-core v0.18.0 (staged Tidal segmented downloads, an endpoint-pool 403 fix, ReplayGain, Dolby Atmos, and non-FLAC analysis, all landing here as a dependency bump).

## v0.8.0-beta.7: 2026-07-06

- Native library synced with a flacidal-core fix: a single unresponsive or offline Soulseek peer no longer sent a track straight to Tidal when other real candidates were sitting in the same search; the app now retries across the top 3 ranked results instead of giving up on the whole source after one dead peer.

## v0.8.0-beta.6: 2026-07-06

- Native library synced with two flacidal-core fixes: Soulseek's real failure reason is now surfaced instead of being hidden behind whichever proxy source's error happened to be shown last, and a genuinely unresponsive peer now fails fast (45s of no progress) instead of leaving the UI stuck for up to 5 minutes, while a slow but still-progressing transfer is no longer punished for taking its time.

## v0.8.0-beta.5: 2026-07-06

- Native library synced with three flacidal-core fixes found chasing a real end-to-end test: a login-scoped context was starving all searches after about 8 seconds, peers reporting a file size of 0 caused a divide-by-zero panic, and Windows-style path filenames weren't being stripped to a clean basename on Linux/Android.

## v0.8.0-beta.4: 2026-07-06

- Native library synced with a flacidal-core fix for a nil-context panic hit on every successful Soulseek download once it reached the file-transfer stage.

## v0.8.0-beta.3: 2026-07-06

- Native library synced with a flacidal-core fix: the Soulseek-first pre-pass was registered and prioritized but never actually invoked on mobile, so orchestrator wiring needed a fresh build to take effect.

## v0.8.0-beta.2: 2026-07-06

- Native library synced with a flacidal-core fix for existing installs missing Soulseek in their saved source-order config; it now gets prepended on migration.

## v0.8.0-beta.1: 2026-07-06

### New features
- **Native Soulseek wired in as a primary source**, reaching mobile parity with desktop's Soulseek support.

## v0.7.0: 2026-06-03

### Fixes
- **Tidal downloads were failing due to dead proxy endpoints**: fixed by rebuilding against flacidal-core v0.4.9, which carried live Tidal endpoints. The interim README warning about the outage was removed once this landed.

## v0.6.0: 2026-05-23

### New features
- **Deezer and Bandcamp support**: a new Deezer tab, URL support for both sources on the home screen, and a source-priority reorder option. The URL input's hint text was updated to mention both.

## v0.4.7: 2026-05-18

Internal cleanup only: removed unused imports and dead fields across 4 pages, and replaced the boilerplate counter widget test with a platform-agnostic placeholder.

## v0.4.6: 2026-04-16

### Fixes
- **Qobuz connection test always showed "Unknown error" even when the connection worked**: `testQobuzConnection` wasn't unwrapping the `result["result"]` field Go responses are wrapped in.
- **Qobuz search results were queued through the Tidal download path**: now routed to `queueQobuzDownloads`.

## v0.4.1: 2026-04-13

No app functionality changed in this release: README showcase media was reworked (a broken demo GIF replaced with a clean screenshot slideshow, then an animated showcase video).

## v0.4.0: 2026-04-09

### New features
- **Metadata editing**, with cover art and lyrics saving and a re-enrich action.
- **Library enhancements**: filters, album grouping, and search sorting.
- **Extension store**: search, categories, and source management UI.
- **Audio playback**, a CSV import UI, and format conversion from the metadata bottom sheet.

## v0.3.0: 2026-04-04

### Fixes
- Qobuz credentials are now pre-populated in Settings instead of starting blank.

## v0.2.2: 2026-04-04

### New features
- **Qobuz downloads routed to their own RPC endpoint** instead of the Tidal-shaped one, which expected a different track format.

### Fixes
- A native FFI event pointer wasn't freed after Dart copied its string, risking a use-after-free with `NativeCallable.listener`.
- Quality picker offered invalid values; corrected to the real Tidal API options (`HI_RES`, `LOSSLESS`, `HIGH`), with `HI_RES` as the default instead of `LOSSLESS`.

## v0.2.0: 2026-04-03

### Fixes
- Search used a blocking FFI call, freezing the UI; switched to async.

## v0.1.0: 2026-03-30

Initial release. Android/iOS scaffold with FFI bindings to the Go backend, core screens (Home, Search, Queue, Library, Settings), and a custom dark theme matching desktop's visual identity. Content detail, history, lyrics, sources, conversion, and extensions pages; URL resolution and background downloads; app icon and CI/CD distribution workflows.
