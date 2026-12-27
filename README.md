NOVA Browser

NOVA is a native Android browser written in Java. It uses Android System WebView for page rendering and includes NOVA Shield, a built-in ad and tracker blocker, plus background audio and picture-in-picture.

Status: personal project, not published on any app store.

Features

• Tabs, a tab switcher with Normal, Spaces and Private modes, and session restore
• NOVA Shield: network and cosmetic ad and tracker blocking, with a dashboard for allowlists and custom rules
• Background audio with a media notification and lock-screen controls
• Picture-in-picture for video on supported Android versions
• Bookmarks, history, downloads, and encrypted backups (AES-256-GCM, PBKDF2 key derivation)
• Homepage shortcuts, with site icons fetched only from each site's own address

Requirements

• Android 7.0 (API 24) or newer
• For building: JDK 17, Android SDK platform 35 with NDK 27.2.12479018, Rust with the Android targets, and cargo-ndk

Building

1. Download the adblock-rust v0.14.0 source (see Credits), or run build_native.sh, which downloads it for you.
2. Run ./build_native.sh to build libnova_shield_jni.so for arm64-v8a, armeabi-v7a and x86_64.
3. Run ./gradlew assembleDebug.

The CI workflow in .github/workflows/build.yml does the same steps on GitHub Actions.

Credits and third-party software

NOVA is built on the work of others. Thank you to these projects and their authors.

Ad-blocking engine

• adblock-rust by Brave Software, v0.14.0. Licensed under the Mozilla Public License 2.0 (MPL-2.0). Used through a JNI wrapper in native/nova_shield_jni/. Unmodified upstream files are not included in this repository; they are downloaded at build time. Any changes to MPL-2.0 files are published under MPL-2.0.

Filter lists (bundled in app/src/main/assets/shield/)

• EasyList and EasyPrivacy by The EasyList authors. Dual-licensed under GPLv3 and CC BY-SA 3.0.
• uBlock Origin filters by the uBlock Origin authors. Licensed under GPLv3.
• URLhaus filter data by abuse.ch. Licensed under CC0 1.0.

Rust crates (used by the JNI wrapper)

• jni (MIT or Apache-2.0)
• serde and serde_json (MIT or Apache-2.0)

Platform

• Android SDK and Android System WebView by Google, under the Apache License 2.0.

The full licence texts and notices are in THIRD_PARTY_LICENSES.md and app/src/main/assets/shield/ATTRIBUTION.txt.

Source availability

The source for this app is in this repository. If you receive a copy of the APK, the source code for the GPLv3 components (the filter lists and any uBlock Origin resources) is available at [repository URL].

Trademarks and affiliation

NOVA is an independent project. It is not affiliated with, endorsed by or sponsored by Brave Software, Google or the authors of the filter lists. "Brave" and the Brave logo are trademarks of Brave Software, Inc.

Licence

NOVA's own Java and resource code is licensed under [your chosen licence]. Third-party components keep the licences listed above.
