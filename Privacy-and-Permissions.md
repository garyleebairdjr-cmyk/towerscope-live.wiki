# Privacy and permissions

**Short version:** TowerScope Live has no accounts, no ads and no analytics, and it never uploads your
measurements. The app only contacts two services, and only for features you use.

There are two [editions](Editions), and they differ in what they keep:

- **Play edition** (`io.towerscope.live`, being prepared for Google Play): uses location only while the app
  is open, keeps no long-term history, has no export and no background recording. There's a separate
  [privacy policy draft](https://github.com/garyleebairdjr-cmyk/towerscope-live/blob/main/PRIVACY.md) for it.
- **Open-source edition** (`io.towerscope.android`, the one on the [Download](Download) page): can keep a
  history on your phone to learn where and when your signal is good, but only if you turn it on. **You
  choose** how much location it includes, whether it goes into your Google backup, whether it keeps
  recording with the app closed, and whether to export it.

The **iPhone** version (`io.towerscope.live`, being prepared for the App Store) follows the Play edition's
rules. iPhones don't let apps read which tower you're on or the signal strength, so it uses your location only
to find the towers recorded near you. There's no phone permission on iPhone.

Both editions explain their permissions on their own screen first. Android only asks after you tap
**Continue**.

## What the app reads

| Permission | What it's used for |
|---|---|
| **Location** (precise), both editions | Android only returns cell tower details to apps with precise location. Also used for GPS-based distance, direction to the tower, and finding nearby towers. |
| **Phone** (`READ_PHONE_STATE`), both editions, optional | Detecting 5G NSA, the data network type and carrier-aggregation bandwidths. The app never makes calls or reads your phone number, contacts or call history, and works without it. |
| **Wi-Fi state**, both editions | [Wireless mode](Wireless-Mode): listing nearby Wi-Fi networks, which Android also ties to precise location. The app never connects to or changes a network. |
| **Nearby devices** (`BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT`), both editions, optional | Wireless mode: listing nearby Bluetooth devices. Never used for location, and the app never pairs or connects. |
| **Biometric unlock**, both editions | Opening the Wi-Fi vault. Android does the check; the app only learns that the phone was unlocked. |
| **Internet / network state**, both editions | Tower lookups, speed tests, and knowing whether you're on Wi-Fi or cellular. |
| **Notifications and foreground service**, open-source edition only | Only for optional recording with the app closed, which always shows a notification with a Stop button. |
| **Google Play billing**, Play edition only | The one-time unlock after the 7-day trial. Google Play handles the payment. |

Neither edition asks for background location ("Allow all the time"). Radio and GPS readings stop when the
app goes to the background. The one exception is open-source background recording, which you start
yourself and which shows a notification for as long as it runs.

## What it sends, and to whom

| When | Sent to | What's sent |
|---|---|---|
| You've added an OpenCelliD key and the app looks up a tower | [OpenCelliD](https://opencellid.org) (`opencellid.org`) | The tower's public identifiers (country/network code, area code, cell ID) and your API key. |
| You've added an OpenCelliD key and the app lists nearby towers | OpenCelliD | A box of about 2 by 2 km around your GPS position, and your API key. |
| You run a speed test | Cloudflare (`speed.cloudflare.com`) | Test data. Like any website, Cloudflare sees your IP address. |

On Android, US towers come with the app and are looked up on your phone, with nothing sent. Without an OpenCelliD key,
the app makes **no network requests at all** except speed tests you start.

## What it stores on your phone

- **Settings**, including your OpenCelliD key. Never backed up.
- **Saved spots** from Find best spot: the name you give, the signal level and the time. No GPS
  coordinates are saved. Never backed up.
- **Trial date and unlock** (Play edition only): when you first opened the app, and whether you've
  unlocked it. Uninstalling may reset the trial; a purchase is restored from your Google account.
- **Wi-Fi vault** (Android): only the names and passwords you enter or import, encrypted with Android Keystore
  behind your fingerprint, face or screen lock. Never backed up, exported or sent.
- **Wi-Fi and Bluetooth scan results** are not stored. The app saves only the times of its recent Wi-Fi scans, to
  keep to Android's limit.
- **History** (open-source edition only, off until you turn it on): a signal reading about once a minute
  while the app is open (or while background recording runs), each speed test, and where there was no service. Each one has the time, the cell and radio channel you
  were on, the signal or speed (and the signal during a speed test), the phone model, and a location as precise as
  you choose. With **Exact** location it also keeps the GPS accuracy and the timing advance, which says roughly how
  far the tower was. Readings older than 90 days are deleted automatically.
- **Tower positions** looked up from OpenCelliD. The open-source edition saves them for up to 30 days, with the day
  but not the time, and not where you were. The list still hints at areas you've been in, so it's never backed up,
  and **Settings, Remember tower positions** turns it off and deletes it. The Play edition and iPhone keep them in
  memory until the app closes.

### Your history choices

These are in the open-source edition, on the **History & patterns** screen (from Overview or Settings):

| Choice | Options |
|---|---|
| **Record history** | Off until you turn it on. Off stops new readings; existing ones stay until you delete them. |
| **Keep recording when the app is closed** | Off by default. On: a notification shows the whole time, with a Stop button, and the radio is read about every 20 seconds. Uses more battery. |
| **Location with each reading** | **Approximate** is the default once you turn history on. **Exact** (GPS as measured: best for finding good spots, but it is a record of where you've been), **Approximate** (rounded to about 100 m), or **None** (no location: the app still learns which towers and times work best). Switching to a less precise option also changes readings you already have, and removes the GPS accuracy and timing advance from them. |
| **Include in my Google backup** | **Off** (default): history stays on this phone and is deleted when you uninstall. **On**: it goes into Android's automatic Google backup, so it comes back when you reinstall TowerScope Live or set up a new phone from that backup. |
| **Export as a spreadsheet (CSV)** | Opens Android's share sheet so you can save the file or send it where you choose. The app never uploads it. |
| **Delete all history** | Removes every reading, speed test and no-service note from the phone (and from your backup at its next run). |

About Google backup: it only works when backup is turned on in your phone's settings. Restoring on reinstall
generally needs the app to come from the Play Store, not a downloaded APK. Android encrypts these backups
with your screen lock. Each reading records which phone took it, so after a move to a new phone the app
keeps the two apart: trend alerts only compare readings from the same phone, because radios differ.

Signal charts on the Signal tab still show the live session only. Uninstalling removes everything except a
history you chose to put in your Google backup.

## Open source

All the code is public in this repository, so anyone can check these statements.
