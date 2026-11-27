# Installing on Android

This page is for the **open-source edition** (`io.towerscope.android`), which you install directly from its
download file, an **APK**. A Google Play edition is being prepared; see [Editions](Editions) and, if I've
invited you, [Testers](Testers). This is often called *sideloading*. It's built into Android, takes about a minute, and
doesn't need a computer.

> **Requirements:** Android 10 or newer, and a phone with an active SIM card. The app runs on tablets
> without cellular service, but there's no tower data to show.

## Step by step

### 1. Download the APK on your phone

Open this link **on your phone**:

### ➡️ [Download TowerScope Live (latest)](https://github.com/garyleebairdjr-cmyk/towerscope-live/releases/latest/download/TowerScope-Live.apk)

Your browser may warn that *"this type of file can harm your device"*. That warning appears for every
APK downloaded outside the Play Store. Tap **Download anyway**.

Need a specific version? See the [Download](Download) page.

### 2. Open the downloaded file

Tap the download notification, or open **Files** (or **My Files** on Samsung), **Downloads** and tap
`TowerScope-Live.apk`.

### 3. Allow installing from this source (first time only)

Android asks for permission to install apps from the app you used to open the file (usually your
browser or Files app):

1. Tap **Settings** in the prompt.
2. Turn on **Allow from this source**.
3. Go back and tap **Install**.

<details>
<summary><b>Can't find the setting?</b></summary>

- **Samsung:** Settings, Apps, ⋮ (top right), Special access, Install unknown apps, choose your
  browser or My Files, Allow.
- **Pixel and most others:** Settings, Apps, Special app access, Install unknown apps, choose your
  browser or Files, Allow from this source.

You can turn this back off after installing; the app keeps working.
</details>

### 4. If Google Play Protect asks

Play Protect may say it *"doesn't recognize this app"* or offer to *scan* it. This happens for any app
that isn't from the Play Store. Tap **More details**, then **Install anyway**. You can let it scan the app first;
that's fine.

### 5. Open the app and allow permissions

The app is called **TowerScope Live (Open Source)** on your phone. When you first open it, a **Before we
start** card explains what it does with your location. Nothing is asked until you tap **Continue** (or
**Not now** to skip for the moment). Then Android asks:

| Permission | Why it's needed |
|---|---|
| **Location** (precise) | Android only lets apps read cell tower information if precise location is allowed. It's also used for GPS-based distance and direction. |
| **Phone** (optional) | Detects 5G, the network type and carrier aggregation. Android calls this "make and manage phone calls", but the app never makes calls or reads your number. You can say no. |

Choose **While using the app**. TowerScope Live stops using the radio and GPS when you leave it, unless you
turn on background recording in History & patterns yourself. History is off until you turn it on.
See [Privacy and permissions](Privacy-and-Permissions) for details.

## Updating

Download the newer APK and install it the same way. It installs **over** the old version and keeps
your settings, API key, saved spots and history, because every official release is signed with the same key.

> **Updating from 0.9.11 or earlier?** History & patterns is now off until you turn it on, and new readings
> default to **Approximate** location. If you were recording before and want to keep going, open **History &
> patterns** and turn **Record history** back on (and pick **Exact** if you prefer). Your saved readings are kept.

To see which version you have: long-press the app icon, then tap **App info**; the version is at the bottom.

## Uninstalling

Long-press the app icon, then tap **Uninstall**, like any other app. That removes the app and everything it
kept on the phone, including any history (unless you put it in your Google backup in the open-source edition).

## Checking that the download is genuine (optional)

Official releases are signed with a certificate with this SHA-256 fingerprint:

```
BF:E8:9F:40:55:85:7F:FD:9B:8B:D3:76:E6:F6:60:6C:DC:CA:7E:4F:3F:D1:EB:D4:A7:96:B7:7D:F5:D0:DA:F7
```

With the Android SDK installed on a computer, check it with:

```bash
apksigner verify --print-certs TowerScope-Live.apk
```

Only download TowerScope Live from this project's [Releases page](https://github.com/garyleebairdjr-cmyk/towerscope-live/releases).

## Installation problems

| Message | What to do |
|---|---|
| **App not installed** / **package conflicts with an existing package** | A copy signed with a different key is installed (for example a build you made yourself). Uninstall it, then install again. |
| **There was a problem parsing the package** | The download is incomplete or your Android version is older than 10. Download again. |
| **Blocked by Play Protect** | Tap **More details**, then **Install anyway**. |
| Nothing happens when you tap the file | Open it from the **Files** app instead of the browser's download list. |

More help: [FAQ and troubleshooting](FAQ-and-Troubleshooting).
