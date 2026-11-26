# iPhone

TowerScope Live is built with Kotlin Multiplatform, so the same app also runs on iPhone. But there are
two real limits.

## 1. Apple doesn't allow cell signal data

iOS doesn't let third-party apps read cell tower IDs or signal strength. Apple removed that access years
ago, and every iPhone app is subject to it. So on iPhone, TowerScope Live can show:

- ✅ your network type (LTE / 5G NSA / 5G SA)
- ✅ nearby towers from OpenCelliD, with distance, direction and compass
- ✅ the full speed test
- ✅ the Better signal guide
- ❌ live signal strength, timing-advance distance, neighbor cells or the Diagnosis checks

The full experience is Android-only.

## 2. Installing outside the App Store isn't simple

Apple requires every app to be signed by a registered developer. Today the options are:

| Option | What it needs |
|---|---|
| **Build it yourself** | A Mac with Xcode. Free Apple ID signing lasts 7 days per install. See [Building from source](Building-from-Source#iphone). |
| **TestFlight beta** | An Apple Developer account ($99/year). Testers install through Apple's TestFlight app. |
| **App Store** | An Apple Developer account and Apple's review. |

TestFlight or the App Store may come later. If you'd like that, please open an
[issue](https://github.com/garyleebairdjr-cmyk/towerscope-live/issues).
