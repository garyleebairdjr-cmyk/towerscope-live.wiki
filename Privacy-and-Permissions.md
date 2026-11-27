# Privacy and permissions

**Short version:** TowerScope Live has no accounts, no ads and no analytics, and it never uploads your
measurements. It keeps a history on your phone so it can learn where and when your signal is good, and
**you choose** how much location that history includes, whether it's kept at all, and whether it goes into
your Google backup. The app only contacts two services, and only for features you use.

## What the app reads

| Permission | What it's used for |
|---|---|
| **Location** (precise) | Android only returns cell tower details to apps with location access. Also used for GPS-based distance, direction to the tower, and finding nearby towers. |
| **Phone** (`READ_PHONE_STATE`) | Detecting 5G NSA, the data network type and carrier-aggregation bandwidths. The app never makes calls or reads your phone number, contacts or call history. |
| **Internet / network state** | Tower lookups, speed tests, and knowing whether you're on Wi-Fi or cellular. |

Radio and GPS readings stop when the app goes to the background.

## What it sends, and to whom

| When | Sent to | What's sent |
|---|---|---|
| You've added an OpenCelliD key and the app looks up a tower | [OpenCelliD](https://opencellid.org) (`opencellid.org`) | The tower's public identifiers (country/network code, area code, cell ID) and your API key. |
| You've added an OpenCelliD key and the app lists nearby towers | OpenCelliD | A box of about 2 × 2 km around your GPS position, and your API key. |
| You run a speed test | Cloudflare (`speed.cloudflare.com`) | Test data. Like any website, Cloudflare sees your IP address. |

Without an OpenCelliD key, the app makes **no network requests at all** except speed tests you start.

## What it stores on your phone

- **Settings**, including your OpenCelliD key. Never backed up.
- **Saved spots** from Find best spot: the name you give, the signal level and the time. No GPS
  coordinates are saved. Never backed up.
- **History** (on by default): while the app is open, a signal reading about once a minute, plus each
  speed test. Each one has the time, the cell you were on, the signal or speed, the phone model, and a
  location as precise as you choose. Readings older than 90 days are deleted automatically.

### Your history choices

All of these are on the **History & patterns** screen (from Overview or Settings):

| Choice | Options |
|---|---|
| **Record history** | On or off. Off stops new readings; existing ones stay until you delete them. |
| **Location with each reading** | **Exact** (GPS as measured: best for finding good spots, but it is a record of where you've been), **Approximate** (rounded to about 100 m), or **None** (no location: the app still learns which towers and times work best). Switching to a less precise option also changes readings you already have. |
| **Include in my Google backup** | **Off** (default): history stays on this phone and is deleted when you uninstall. **On**: it goes into Android's automatic Google backup, so it comes back when you reinstall TowerScope Live or set up a new phone from that backup. |
| **Delete all history** | Removes every reading and speed test from the phone (and from your backup at its next run). |

About Google backup: it only works when backup is turned on in your phone's settings. Restoring on reinstall
generally needs the app to come from the Play Store, not a downloaded APK. Android encrypts these backups
with your screen lock. Each reading records which phone took it, so after a move to a new phone the app
keeps the two apart: trend alerts only compare readings from the same phone, because radios differ.

Signal charts on the Signal tab still show the live session only. Uninstalling removes everything except a
history you chose to put in your Google backup.

## Open source

All the code is public in this repository, so anyone can check these statements.
