&lt;p align=&quot;center&quot;&gt;
  &lt;img src=&quot;docs/nova-hero-banner.png&quot; alt=&quot;NOVA Browser — Fast, Private, Zero Dependencies&quot; width=&quot;100%&quot; /&gt;
&lt;/p&gt;

&lt;h1 align=&quot;center&quot;&gt;NOVA Browser — Tectonic Edition (v1.1.0)&lt;/h1&gt;

&lt;p align=&quot;center&quot;&gt;
  &lt;strong&gt;NOVA — Browse Beyond.&lt;/strong&gt;&lt;br/&gt;
  A fast, privacy-first native Android browser built with &lt;strong&gt;zero third-party runtime dependencies&lt;/strong&gt; on Android WebView, Java 17, and Android 15 (API 35).
&lt;/p&gt;

&lt;p align=&quot;center&quot;&gt;
  &lt;a href=&quot;https://github.com/gautamkumar11489-dot/NovaBrowser2/releases/latest&quot;&gt;
    &lt;img src=&quot;https://img.shields.io/badge/Download-v1.1.0%20APK-D48C6A?style=for-the-badge&amp;logo=android&amp;logoColor=white&quot; alt=&quot;Download v1.1.0 APK&quot; /&gt;
  &lt;/a&gt;
  &lt;img src=&quot;https://img.shields.io/badge/Android-API%2024%E2%80%9335-86B89A?style=for-the-badge&amp;logo=android&amp;logoColor=white&quot; alt=&quot;Android API 24-35&quot; /&gt;
  &lt;img src=&quot;https://img.shields.io/badge/Dependencies-Zero-1C1C20?style=for-the-badge&quot; alt=&quot;Zero Dependencies&quot; /&gt;
  &lt;img src=&quot;https://img.shields.io/badge/Java-17-D48C6A?style=for-the-badge&amp;logo=openjdk&amp;logoColor=white&quot; alt=&quot;Java 17&quot; /&gt;
&lt;/p&gt;

## Feature Showcase

&lt;p align=&quot;center&quot;&gt;
  &lt;img src=&quot;docs/nova-feature-showcase.png&quot; alt=&quot;NOVA Shield, Bottom Address Bar, and Video-Only Picture-in-Picture&quot; width=&quot;100%&quot; /&gt;
&lt;/p&gt;

## Highlights & What's New in v1.1.0

- **Zero Third-Party Dependencies**: Built 100% on the Android platform SDK, System WebView, SQLite, `javax.crypto` (AES-256-GCM), and HTTPS REST APIs—no bloated SDKs, analytics, or ad frameworks.
- **Android 15 Ready (`compileSdk 35` / `targetSdk 35`)**: Full edge-to-edge `WindowInsets` (`systemBars | ime`) across both the main browser shell and every full-screen panel, Predictive Back (`OnBackAnimationCallback`), and strict Android 14+ foreground service compliance (`mediaPlayback`).
- **NOVA Shield (Built-In Ad, Tracker & Malware Blocker)**:
  - Enabled by default across 5 bundled filter lists (EasyList, EasyPrivacy, YouTube, URLhaus Malware, Regional IN) with per-list toggles and a one-tap per-site **"Shield on &lt;site&gt;"** switch.
  - Automatic 24-hour HTTPS background filter updates with SHA-256 integrity checks, `.bak` rollback, and retry-safe scheduling when offline.
  - Idempotent CSS cosmetic element-hiding (`CosmeticFilterInjector`) + `ServiceWorkerShield` interception + URL tracking parameter stripping.
- **Background Audio & Video-Only Picture-in-Picture**:
  - Seamless background playback via `MediaPlaybackService` with `document.visibilityState` protection, multi-tick resume on window handoff, lock-screen/Dynamic Island controls, and a dedicated **Stop** action.
  - Root Back button moves the task to the background (`moveTaskToBack(true)`) while audio is playing instead of killing the session.
  - Glitch-free CSS-isolated video-only PiP (`nova-pip-active`) with Play/Pause controls and instant layout restoration on exit.
- **Flagship 120Hz UI & Smooth Navigation**:
  - Matte Obsidian dark theme with Oxidized Copper and Mineral Sage accents, auto-hiding one-handed bottom chrome, swipe-to-close tabs with Undo, and locked Noto Sans typography.
  - Smooth 120Hz slide/fade `FullScreenPanel` transitions with full back-stack continuity (`Appearance → Settings → Menu → Browser`) and zero-jump in-place customization updates.

## Security Baseline

| Protection | Implementation |
| :--- | :--- |
| **HTTPS-Only Public Traffic** | `usesCleartextTraffic="false"` + `res/xml/network_security_config.xml` scoping cleartext strictly to loopback (`localhost`, `127.0.0.1`, `10.0.2.2`), local LAN suffixes (`.local`, `.lan`, `.home.arpa`), and standard router gateways (`192.168.0.1`, `192.168.1.1`, `10.0.0.1`). |
| **TLS & Downgrade Defense** | Unconditional `SslErrorHandler.cancel()` (never bypasses TLS errors), main-frame and `intent://` HTTPS-to-HTTP downgrade blocking, and `MIXED_CONTENT_NEVER_ALLOW`. |
| **WebView Hardening** | File access, content access, file-URL cross-origin access, and universal access disabled; Android WebView Safe Browsing enabled; diagnostic metrics opted out. |
| **Intent Validation** | Case-insensitive scheme blocking, `CATEGORY_BROWSABLE` with stripped URI grant flags, rejection of self-package/`file:`/`content:` intents, and strict scheme + non-empty host checks on incoming `VIEW` intents. |
| **Isolated Private Mode** | Separate `:private` process (`PrivateBrowserActivity`, `exported="false"`, `excludeFromRecents="true"`) with isolated `nova_private` WebView data directory suffix (API 28+). |
| **Encrypted Local Backups** | AES-256-GCM + PBKDF2WithHmacSHA256 (120,000 iterations) `.novabak` export/import via Android SAF, with `android:allowBackup="false"`. |

## Package Architecture (`com.nova.browser`)

- **`NovaApplication.java`**: Process-scoped singletons for `NovaDatabase` and `ShieldEngine`, plus isolated `:private` WebView data suffix (`nova_private`).
- **`MainActivity.java` & `PrivateBrowserActivity.java`**: Tab lifecycle, memory-aware suspension (`saveState`/`restoreState`), Android 15 edge-to-edge `WindowInsets`, 120Hz bottom chrome, Predictive Back, video-only PiP, and SAF backup import/export.
- **`shield/` (NOVA Shield Engine)**:
  - `ShieldEngine`: Coordinates request interception, per-site policies, cosmetic CSS filtering, tracking-parameter stripping, and 24-hour HTTPS scheduled updates.
  - `FilterListManager`: Bundled baselines + HTTPS remote updates with SHA-256 integrity checks and `.bak` rollback.
  - `FilterRuleParser` & `FilterRule`: EasyList/EasyPrivacy (`||domain.com^`, `##.selector`, exception rules) and URLhaus hostfile parser.
  - `DomainMatcher`, `PublicSuffixHelper`, `ResourceTypeClassifier`: Fast eTLD+1 domain matching and request classification.
  - `CosmeticFilterInjector`: Idempotent CSS element-hiding and throttled `MutationObserver` wrapper collapser (CSS selectors only; no JavaScript scriptlets).
  - `ServiceWorkerShield`, `SitePolicyManager`, `ShieldStats`, `TrackingParamStripper`.
- **`security/`**: `UrlResolver` (multi-engine search, HTTPS-first upgrades, downgrade detection) and `BackupCrypto` (AES-256-GCM).
- **`browser/`**: `NovaWebViewClient`, `NovaChromeClient`, `DownloadHelper`, `MediaControllerHelper`, and `MediaPlaybackService` (`foregroundServiceType="mediaPlayback"` + `StopReceiver`).
- **`storage/`**: `NovaDatabase` (SQLite v2 with non-destructive migrations and indexes on `history`, `bookmarks`, and `spaces`) and `BrowserStore`.
- **`integration/`**: `BackupManager`, `GoogleAuthManager` (optional OAuth 2.0 PKCE, gracefully disabled when unconfigured), `GoogleDriveBackupClient`, and `ExternalServiceHandoff`.
- **`ui/`**: `ThemeManager`, `FullScreenPanel`, `HomepageController`, `SpacesController`, `TabSwitcherController`, `ChatController`, `LibraryController`, `SettingsController`, and `ShieldDashboardController`.

## Building & Testing

Requires **JDK 17** and **Android SDK Platform 35** (AGP `8.7.3`, Gradle `8.9`):

```bash
# Run unit tests, debug build, and strict lint
./gradlew clean test assembleDebug lint
```

### Signed Release Builds
Supply signing credentials exclusively via environment variables or Gradle properties (never commit keystores or secrets to source):

```bash
export NOVA_KEYSTORE_PATH=/path/to/release.jks
export NOVA_KEYSTORE_PASSWORD=***
export NOVA_KEY_ALIAS=nova
export NOVA_KEY_PASSWORD=***
./gradlew assembleRelease
```

## Optional Google Drive Backup

Encrypted local `.novabak` backup/restore works 100% offline. Optional Google Drive sync stays gracefully disabled until `google_oauth_client_id` is configured in `app/src/main/res/values/strings.xml`.

## Filter List Attribution

Bundled baseline rules include attributions in `app/src/main/assets/shield/ATTRIBUTION.txt` under their respective GPLv3, CC BY-SA 3.0, and CC0 1.0 licenses.
