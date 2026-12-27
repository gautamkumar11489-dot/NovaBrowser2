# NOVA Browser

**NOVA — Editorial Instrument.**  
A fast, restrained, privacy-first native Android browser built in Java 17 with zero third-party UI libraries, Android System WebView, and a native Rust ad-blocking engine.

[Download Latest APK (`NOVA-Browser.apk`)](https://github.com/gautamkumar11489-dot/NovaBrowser2/releases/latest)

---

## Highlights

- **NOVA — Editorial Instrument UI**: Matte Obsidian Dark (`#0E1012`) and Porcelain Light themes with Mineral Sage (`#95C7A7`) as the sole accent, `1dp` hairline dividers, bordered instrument panels, origin-only locally cached site icons with neutral letter fallbacks, and zero decorative clutter.
- **NOVA Shield (Native Rust Engine)**: Network ad, tracker, and malware blocking powered by Brave's **`adblock-rust` v0.14.0** compiled to native JNI (`libnova_shield_jni.so` for `arm64-v8a`, `armeabi-v7a`, and `x86_64`), paired with cosmetic filtering, YouTube ad filtering, URL tracking-parameter stripping, and per-site Shield controls.
- **Background Audio & Picture-in-Picture**: Foreground media playback service (`MediaPlaybackService`) with lock-screen/notification controls, audio-focus management, and video-only Picture-in-Picture (`minSdk 24` graceful fallback on Android 7–7.1, full PiP on Android 8+).
- **Zero Third-Party UI Dependencies**: Pure Android framework APIs (`android.*`, `android.webkit.*`, `android.app.*`)—no `androidx.*`, no Material Components, no analytics SDKs.
- **Isolated Private Mode**: Dedicated `:private` process (`PrivateBrowserActivity`, `exported="false"`, `excludeFromRecents="true"`) with separate WebView storage on Android 9+ (API 28+), wiped on exit.
- **Encrypted Backups**: Offline AES-256-GCM + PBKDF2WithHmacSHA256 `.novabak` export/import via Android SAF, plus optional Google Drive (`drive.file`) backup.

---

## Security & Privacy Baseline

| Protection | Implementation |
|---|---|
| **HTTPS-Only Public Traffic** | `usesCleartextTraffic="false"` with `network_security_config.xml` scoping cleartext strictly to loopback, `.local`/`.lan`/`.home.arpa`, and standard local router gateways (`192.168.0.1`, `192.168.1.1`, `10.0.0.1`). |
| **TLS & Downgrade Defense** | Unconditional `SslErrorHandler.cancel()`, main-frame HTTPS-to-HTTP downgrade blocking, and `MIXED_CONTENT_NEVER_ALLOW`. |
| **WebView Hardening** | File, content, and universal cross-origin access disabled; WebView Safe Browsing enabled; diagnostic metrics opted out. |
| **Intent Validation** | Case-insensitive scheme blocking, `CATEGORY_BROWSABLE` with stripped URI grant flags, and strict scheme/host validation on incoming `VIEW` intents. |
| **Origin-Only Site Icons** | Favicons are fetched directly from the site's own origin (`apple-touch-icon.png` / `favicon.ico`) and cached locally—never sent to third-party favicon proxies. |

---

## Architecture (`com.nova.browser`)

- **Language & Targets**: Java 17 (Android app) + Rust (JNI bridge), `minSdk 24` (Android 7.0), `targetSdk 35` (Android 15).
- **Native Shield Bridge**: `native/nova_shield_jni` wraps Brave's `adblock-rust` v0.14.0 via `jni` and builds into `app/src/main/jniLibs/{arm64-v8a,armeabi-v7a,x86_64}/libnova_shield_jni.so`.
- **Automated CI**: `.github/workflows/build.yml` downloads `adblock-rust` v0.14.0, builds all three native ABIs with `cargo-ndk` (NDK `27.2.12479018`), runs unit tests and lint, and publishes `NOVA-Browser.apk` directly to **GitHub Releases**.

---

## Credits & Open-Source Licenses

- **[`adblock-rust`](https://github.com/brave/adblock-rust) (v0.14.0)** by **Brave Software** — Native Rust ad-blocking and cosmetic-filter engine powering NOVA Shield. Licensed under the **Mozilla Public License 2.0 (MPL-2.0)**.
- **[`jni-rs`](https://github.com/jni-rs/jni-rs)**, **[`serde`](https://github.com/serde-rs/serde)**, and **[`serde_json`](https://github.com/serde-rs/json)** — Rust JNI and serialization crates used inside the `nova_shield_jni` wrapper (MIT / Apache-2.0).
- See `THIRD_PARTY_LICENSES.md` in the project archive for full license notices.
