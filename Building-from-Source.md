# Building from source

You **don't** need this to use the app; see [Installing on Android](Installing-on-Android). This page is
for developers.

## Project overview

| | |
|---|---|
| Language | Kotlin 2.4 (Kotlin Multiplatform) |
| UI | Compose Multiplatform, shared by Android and iOS |
| Android | AGP 9, compileSdk 37, minSdk 29 (Android 10) |
| iOS | SwiftUI host app + shared Kotlin framework, generated with XcodeGen |
| Networking | Ktor (OkHttp on Android, Darwin on iOS) |

```
shared/src/commonMain/kotlin/io/towerscope/
  model/      cell identity, signal, snapshot and location models
  calc/       geo, bands, RF models, throughput, grades, diagnostics (pure, unit-tested)
  data/       OpenCelliD client, speed tester, settings, saved spots
  platform/   PlatformServices contract
  ui/         theme, Canvas graphics, screens, navigation
shared/src/androidMain/   TelephonyManager, location, compass, settings intents
shared/src/iosMain/       CoreTelephony, CoreLocation
androidApp/               Android activity, permissions, icon
iosApp/                   SwiftUI host + XcodeGen spec
```

## Android

Requirements: **JDK 17+** and the Android SDK with **platform 37**.

```bash
git clone https://github.com/garyleebairdjr-cmyk/towerscope-live.git
cd towerscope-live
./gradlew :shared:testAndroidHostTest     # unit tests
./gradlew :androidApp:installDebug        # build and install on a connected phone
./gradlew :androidApp:assembleRelease     # minified release APK (~3 MB)
```

Use a real phone with a SIM. Emulators report one fake cell with no neighbors or timing advance.

Release builds are signed with the keystore named in `TOWERSCOPE_KEYSTORE` (plus
`TOWERSCOPE_KEYSTORE_PASSWORD`, `TOWERSCOPE_KEY_ALIAS`, `TOWERSCOPE_KEY_PASSWORD`). Without them the
debug key is used, and that build can't be installed over an official release (uninstall first).

## iPhone

Requires macOS and Xcode.

```bash
brew install xcodegen
cd iosApp && xcodegen          # generates TowerScope.xcodeproj
open TowerScope.xcodeproj      # choose your signing team, then Run
```

The Xcode build phase runs `./gradlew :shared:embedAndSignAppleFrameworkForXcode`.

## Continuous builds and releases

[`.github/workflows/android.yml`](https://github.com/garyleebairdjr-cmyk/towerscope-live/blob/main/.github/workflows/android.yml)
runs on every push and pull request:

1. Unit tests
2. Signed, minified release APK
3. On `main`: a GitHub Release with the APK, plus a fixed-name copy (`TowerScope-Live.apk`) so
   `…/releases/latest/download/TowerScope-Live.apk` always points at the newest build
4. Regenerates the wiki's [Download](Download) page

Releases are published only when the signing-key secrets (`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`,
`KEY_ALIAS`, `KEY_PASSWORD`) are configured, so every published APK can update the previous one.

## Contributing

Issues and pull requests are welcome. Please run the unit tests before submitting, and test radio
changes on a real phone.
