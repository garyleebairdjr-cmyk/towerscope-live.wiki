# iPhone

TowerScope Live is built with Kotlin Multiplatform, so the same app also runs on iPhone. But there are
two real limits.

## 1. Apple doesn't allow cell signal data

iOS doesn't let third-party apps read cell tower IDs or signal strength. Apple removed that access years
ago, and every iPhone app is subject to it. So on iPhone, TowerScope Live can show:

- ✅ your network type (LTE / 5G NSA / 5G SA)
- ✅ the towers recorded near you in OpenCelliD, with distance, direction and compass to the nearest one
- ✅ the full speed test
- ✅ the Better signal guide
- ❌ live signal strength, timing-advance distance, neighbor cells or the Diagnosis checks

It also can't tell which tower your iPhone is using, so the Overview shows the *nearest known* tower and says
so. The full experience is Android-only.

## 2. Coming to the App Store

I'm preparing an App Store version, tested through TestFlight first. It will be published on my
collaborator Art's Apple Developer team, so the seller name on the App Store will be his account's name.

- **Price:** free to download, 7 days of everything, then a one-time $1.99 unlock. No subscription.
- **Privacy:** the same as the Google Play edition. Location only while the app is open, no background
  location, no long-term history. See [Privacy and permissions](Privacy-and-Permissions).
- **Testing:** see the TestFlight section of [Testers](Testers). Apple has no 14-day tester rule.

Until then you can join the TestFlight test, or build it yourself on a Mac with Xcode (free Apple ID signing
lasts 7 days per install). Both are explained step by step in [Installing on iPhone](Installing-on-iPhone). The full plan, including the Apple account steps,
is in [IOS.md](https://github.com/garyleebairdjr-cmyk/towerscope-live/blob/main/IOS.md).
