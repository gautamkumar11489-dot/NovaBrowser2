# NOVA Browser — Tectonic Edition (v1.1.0)

**NOVA — Browse Beyond.**  
A fast, privacy-first Android browser built with **zero third-party runtime dependencies** on native Android WebView, Java 17, Android Gradle Plugin 8.7.3, Gradle 8.9, `minSdk 24`, and `compileSdk`/`targetSdk 35` (Android 15).

## Package Architecture (`com.nova.browser`)

- `NovaApplication.java`: Process-scoped singleton management for `NovaDatabase` and `ShieldEngine`, plus isolated `:private` WebView data directory suffix (`nova_private` on API 28+).
- `MainActivity.java` & `PrivateBrowserActivity.java`: Activity/WebView lifecycle, memory-aware tab suspension (`saveState`/`restoreState`), edge-to-edge WindowInsets (API 35), 120Hz GPU-composited bottom chrome & progress bar, Predictive Back (`OnBackAnimationCallback`), video-only PiP, and SAF backup import/export.
- `shield/` (**NOVA Shield — Ad, Tracker, Malware & YouTube Filtering Engine**):
  - `ShieldEngine`: Orchestrates network request interception, per-site policies, cosmetic filtering, tracking-parameter stripping, and automatic 24h HTTPS background list updates.
  - `FilterListManager`: Manages bundled baselines and crash-safe HTTPS remote updates with SHA-256 local integrity checks and `.bak` rollback.
  - `FilterRuleParser` & `FilterRule`: Parses EasyList/EasyPrivacy (`||domain.com^`, `##.selector`, exception rules) and URLhaus hostfiles.
  - `DomainMatcher`, `PublicSuffixHelper`, `ResourceTypeClassifier`: Fast domain/eTLD+1 matching and request classification.
  - `CosmeticFilterInjector`: Idempotent CSS element-hiding + throttled `MutationObserver` ad-wrapper collapser. Only CSS selectors are injected; JavaScript scriptlets are not supported.
  - `ServiceWorkerShield`: Intercepts background `ServiceWorkerClient` network requests through `ShieldEngine`.
  - `SitePolicyManager`, `ShieldStats`, `TrackingParamStripper`: Per-site Shield toggles, ephemeral private-mode counters, and URL tracking parameter stripping.
- `security/`:
  - `UrlResolver`: Multi-engine search resolution, HTTPS-first upgrades, cleartext/downgrade detection, and dangerous download checks.
  - `BackupCrypto`: AES-256-GCM + PBKDF2WithHmacSHA256 (120,000 iterations) encrypted `.novabak` backups.
- `browser/`:
  - `NovaWebViewClient`: Enforces HTTPS-to-HTTP downgrade blocking (main frame + `intent://` fallbacks), unconditional `SslErrorHandler.cancel()`, case-insensitive scheme blocking, `CATEGORY_BROWSABLE` with stripped URI grant flags, and rejection of self-package/`file:`/`content:` intents.
  - `NovaChromeClient`, `DownloadHelper`, `MediaControllerHelper`, `MediaPlaybackService` (`foregroundServiceType="mediaPlayback"` with `StopReceiver`).
- `storage/`: `NovaDatabase` (SQLite v2 with non-destructive migrations & indexes) and `BrowserStore`.
- `integration/`: `BackupManager`, `GoogleAuthManager` (optional OAuth 2.0 PKCE via Custom Tabs, gracefully disabled when unconfigured), `GoogleDriveBackupClient`, `ExternalServiceHandoff`.
- `ui/`: `ThemeManager`, `FullScreenPanel`, `HomepageController`, `SpacesController`, `TabSwitcherController`, `ChatController`, `LibraryController`, `SettingsController`, `ShieldDashboardController`.

## Building & Release Signing

Requires JDK 17 and Android SDK Platform 35:

```bash
./gradlew clean assembleDebug test lint
```

For signed release builds, supply signing credentials via environment variables or Gradle properties (never commit keystores or secrets):

```bash
export NOVA_KEYSTORE_PATH=/path/to/release.jks
export NOVA_KEYSTORE_PASSWORD=***
export NOVA_KEY_ALIAS=nova
export NOVA_KEY_PASSWORD=***
./gradlew assembleRelease
```

## Optional Google Drive Backup

Local encrypted `.novabak` export/import works 100% offline. Google Drive backup is disabled gracefully until `google_oauth_client_id` is configured in `app/src/main/res/values/strings.xml`.
