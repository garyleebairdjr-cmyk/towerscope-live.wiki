# Privacy and permissions

**Short version:** TowerScope Live has no accounts, no ads, no analytics and no tracking. Your
measurements stay on your phone. The app only contacts two services, and only for features you use.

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

- **Settings**, including your OpenCelliD key.
- **Saved spots** from Find best spot: the name you give, the signal level and the time. No GPS
  coordinates are saved.

Both are excluded from Android cloud backup, so your API key doesn't leave the device that way. Signal
history and speed-test results are kept in memory only and cleared when the app closes. Uninstalling
removes everything.

## Open source

All the code is public in this repository, so anyone can check these statements.
