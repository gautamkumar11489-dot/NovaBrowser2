

# NOVA Browser — Tectonic Edition (v1.1.0)

**NOVA — Browse Beyond.**  
A fast, privacy-first native Android browser built with **zero third-party runtime dependencies** on Android WebView, Java 17, and Android 15 (API 35).

[Download v1.1.0 APK](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fgautamkumar11489-dot%2FNovaBrowser2%2Freleases%2Flatest)




## Feature Showcase



## What's New in v1.1.0

- **Zero Third-Party Dependencies**: Built purely on the Android SDK, System WebView, SQLite, `javax.crypto` (AES-256-GCM), and HTTPS REST APIs.
- **Android 15 Ready (`compileSdk 35` / `targetSdk 35`)**: Full edge-to-edge `WindowInsets` (`systemBars | ime`) on the main shell and all full-screen panels, Predictive Back, and Android 14+ `mediaPlayback` foreground service compliance.
- **NOVA Shield**: Enabled by default across 5 bundled filter lists (EasyList, EasyPrivacy, YouTube, URLhaus Malware, Regional IN) with per-list toggles, per-site **"Shield on &lt;site&gt;"** switch, CSS cosmetic hiding, `ServiceWorkerShield`, and 24-hour HTTPS auto-updates with SHA-256 verification and `.bak` rollback.
- **Background Audio & Video-Only PiP**: Continuous background playback via `MediaPlaybackService` with visibility-state protection, multi-tick resume, lock-screen/Dynamic Island controls, Stop button, and glitch-free CSS-isolated video-only Picture-in-Picture.
- **120Hz UI & Smooth Navigation**: Matte Obsidian dark theme with Oxidized Copper & Mineral Sage accents, auto-hiding bottom chrome, swipe-to-close tabs with Undo, smooth 120Hz `FullScreenPanel` back-stack animations, and in-place customization updates.

## Security Baseline

| Protection | Implementation |
| :--- | :--- |
| **HTTPS-Only Public Traffic** | `usesCleartextTraffic="false"` + `network_security_config.xml` scoping cleartext strictly to loopback, `.local`/`.lan`/`.home.arpa`, and standard router gateways (`192.168.0.1`, `192.168.1.1`, `10.0.0.1`). |
| **TLS & Downgrade Defense** | Unconditional `SslErrorHandler.cancel()`, main-frame and `intent://` HTTPS-to-HTTP downgrade blocking, and `MIXED_CONTENT_NEVER_ALLOW`. |
| **WebView Hardening** | File, content, and universal cross-origin access disabled; WebView Safe Browsing enabled; diagnostic metrics opted out. |
| **Intent Validation** | Case-insensitive scheme blocking, `CATEGORY_BROWSABLE` with stripped URI grant flags, and strict scheme + host checks on incoming `VIEW` intents. |
| **Isolated Private Mode** | Separate `:private` process (`PrivateBrowserActivity`, `exported="false"`, `excludeFromRecents="true"`) with `nova_private` WebView data suffix. |
| **Encrypted Backups** | AES-256-GCM + PBKDF2WithHmacSHA256 (120,000 iterations) `.novabak` export/import via Android SAF, with `allowBackup="false"`. |

## Architecture (`com.nova.browser`)

- **`NovaApplication`**: Process-scoped singletons (`NovaDatabase`, `ShieldEngine`) and `:private` data directory isolation.
- **`MainActivity` & `PrivateBrowserActivity`**: Tab lifecycle, state suspension, edge-to-edge insets, 120Hz bottom chrome, Predictive Back, PiP, and SAF backups.
- **`shield/`**: `ShieldEngine`, `FilterListManager`, `FilterRuleParser`, `FilterRule`, `DomainMatcher`, `PublicSuffixHelper`, `ResourceTypeClassifier`, `CosmeticFilterInjector` (CSS-only), `ServiceWorkerShield`, `SitePolicyManager`, `ShieldStats`, `TrackingParamStripper`.
- **`security/`**: `UrlResolver` (search, HTTPS-first, downgrade checks) and `BackupCrypto` (AES-256-GCM).
- **`browser/`**: `NovaWebViewClient`, `NovaChromeClient`, `DownloadHelper`, `MediaControllerHelper`, `MediaPlaybackService` + `StopReceiver`.
- **`storage/`**: `NovaDatabase` (SQLite v2 with non-destructive migrations & indexes) and `BrowserStore`.
- **`integration/`**: `BackupManager`, `GoogleAuthManager` (optional OAuth 2.0 PKCE, disabled when unconfigured), `GoogleDriveBackupClient`, `ExternalServiceHandoff`.
- **`ui/`**: `ThemeManager`, `FullScreenPanel`, `HomepageController`, `SpacesController`, `TabSwitcherController`, `ChatController`, `LibraryController`, `SettingsController`, `ShieldDashboardController`.

## Building & Release Signing

Requires **JDK 17** and **Android SDK Platform 35** (AGP `8.7.3`, Gradle `8.9`):

```bash
./gradlew clean test assembleDebug lint
```

For signed release builds, pass signing credentials via environment variables or Gradle properties (never commit keystores or secrets):

```bash
export NOVA_KEYSTORE_PATH=/path/to/release.jks
export NOVA_KEYSTORE_PASSWORD=***
export NOVA_KEY_ALIAS=nova
export NOVA_KEY_PASSWORD=***
./gradlew assembleRelease
```

## Optional Google Drive Backup & Attribution

- Encrypted local `.novabak` backups work 100% offline; Google Drive sync stays gracefully disabled until `google_oauth_client_id` is configured in `app/src/main/res/values/strings.xml`.
- Bundled filter list attributions (GPLv3, CC BY-SA 3.0, CC0 1.0) are listed in `app/src/main/assets/shield/ATTRIBUTION.txt`.
