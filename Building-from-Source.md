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
androidApp/src/main/      Android activity, permissions, icon
androidApp/src/foss/      background recording service, history export
androidApp/src/play/      Play Billing unlock and trial, manifest removals
iosApp/                   SwiftUI host + XcodeGen spec
```

## Android

Requirements: **JDK 17+** and the Android SDK with **platform 37**.

```bash
git clone https://github.com/garyleebairdjr-cmyk/towerscope-live.git
cd towerscope-live
./gradlew :shared:testAndroidHostTest       # unit tests
./gradlew :androidApp:installFossDebug      # build and install the open-source edition on a connected phone
./gradlew :androidApp:assembleFossRelease   # open-source release APK (~3 MB)
./gradlew :androidApp:assemblePlayRelease   # Play edition release APK, for testing
./gradlew :androidApp:bundlePlayRelease     # Play edition .aab, for Play Console
```

### The two editions

Each [edition](Editions) is a Gradle product flavor in the `edition` dimension:

| Flavor | Package | Tasks |
|---|---|---|
| `foss` | `io.towerscope.android` | `assembleFossDebug`, `assembleFossRelease` |
| `play` | `io.towerscope.live` | `assemblePlayDebug`, `assemblePlayRelease`, `bundlePlayRelease` |

Both can be installed on one phone at the same time. The shared code never imports Play Billing; the
Android app sets `FeatureFlags` at startup from each flavor's `BuildConfig` fields, and the screens hide
what an edition doesn't have. Play Billing is a `playImplementation` dependency, so the open-source APK
doesn't contain it.

Use a real phone with a SIM. Emulators report one fake cell with no neighbors or timing advance.

### Signing

Release builds are signed with the keystore named in `TOWERSCOPE_KEYSTORE` (plus
`TOWERSCOPE_KEYSTORE_PASSWORD`, `TOWERSCOPE_KEY_ALIAS`, `TOWERSCOPE_KEY_PASSWORD`), or in a
`keystore.properties` file in the repo root with `storeFile`, `storePassword`, `keyAlias` and
`keyPassword`. Copy `keystore.properties.example` to start; the real file is gitignored. Environment
variables win when both are set. Without either, the debug key is used, and that build can't be installed
over an official release (uninstall first).

`scripts/install-release-local.sh [device-serial]` builds the signed open-source edition and installs it
over an existing copy, keeping its data. It refuses to install if the APK isn't signed with the release key.

## iPhone

Requires macOS and Xcode.

```bash
brew install xcodegen
cd iosApp
echo 'DEVELOPMENT_TEAM = YOURTEAMID' > Signing.local.xcconfig   # gitignored; see Installing on iPhone
xcodegen                                      # generates TowerScope.xcodeproj
open TowerScope.xcodeproj                     # pick an iPhone, then Run
```

The Xcode build phase runs `./gradlew :shared:embedAndSignAppleFrameworkForXcode`, so a JDK must be visible to
Xcode (for Homebrew's `openjdk@21`, link it into `/Library/Java/JavaVirtualMachines`). With a free Apple
Account, also set your own `PRODUCT_BUNDLE_IDENTIFIER` in `Signing.local.xcconfig`. Step-by-step for
non-developers: [Installing on iPhone](Installing-on-iPhone#option-3-build-it-yourself-advanced).

- **Xcode 26 or later** is required for App Store uploads (Apple's rule since April 28, 2026). The app still
  runs on iOS 16 and newer.
- **Bundle ID** `io.towerscope.live`. The Team ID stays a placeholder (`YOUR_APPLE_TEAM_ID`) in git.
- **Purchases without App Store Connect:** the Run scheme uses `iosApp/TowerScope/TowerScope.storekit`, so the
  trial and unlock can be tried in the simulator.
- **Linux can't build the iPhone app.** On Linux you can check the shared Kotlin with
  `./gradlew :shared:compileKotlinMetadata :shared:compileIosMainKotlinMetadata`. The
  [`ios.yml`](https://github.com/garyleebairdjr-cmyk/towerscope-live/blob/main/.github/workflows/ios.yml)
  workflow builds an unsigned simulator app on GitHub's Macs for every change, and uploads to TestFlight
  only when started by hand with the signing secrets in place. Details in
  [IOS.md](https://github.com/garyleebairdjr-cmyk/towerscope-live/blob/main/IOS.md).

## Continuous builds and releases

[`.github/workflows/android.yml`](https://github.com/garyleebairdjr-cmyk/towerscope-live/blob/main/.github/workflows/android.yml)
runs on every push and pull request:

1. Unit tests
2. Signed, minified release APK of the open-source edition (`assembleFossRelease`)
3. On `main`: a GitHub Release with the APK, plus a fixed-name copy (`TowerScope-Live.apk`) so
   `…/releases/latest/download/TowerScope-Live.apk` always points at the newest build

The Play edition isn't built by CI yet. Build it with `bundlePlayRelease` and upload it to Play Console.
4. Regenerates the wiki's [Download](Download) page

Releases are published only when the signing-key secrets (`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`,
`KEY_ALIAS`, `KEY_PASSWORD`) are configured, so every published APK can update the previous one.

## Contributing

Issues and pull requests are welcome. Please run the unit tests before submitting, and test radio
changes on a real phone.
