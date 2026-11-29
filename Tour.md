# A tour of the app

TowerScope Live has four tabs (**Overview**, **Signal**, **Towers** and **Speed**) plus detail screens
you reach by tapping almost anything. Screenshots were taken on a Samsung Galaxy A16 on T-Mobile LTE.

This tour describes the Android app. Where the [editions](Editions) differ, it says so. On **iPhone**,
Apple doesn't let apps read which tower the phone is using or the signal strength, so the Signal tab, the
diagnosis and the tower-specific numbers below are Android-only; see [iPhone](iPhone) and the
[iPhone notes](#on-iphone) at the end.

---

## First start

- **Free trial** (Google Play and iPhone editions). On Android the 7 days start when you first open the
  app. On iPhone, the app first explains the trial (how long it lasts, what happens when it ends, and the
  one-time price) and starts it only when you tap **Start my free 7-day trial**. The open-source edition is
  free and skips this.
- **Before we start.** A card explains what the app does with your location and that it only uses it while
  the app is open. Nothing is asked until you tap **Continue**; then Android or iOS shows its own dialog.
  Choose **While using the app**. Neither edition ever asks for "Allow all the time".
- On Android, a second dialog asks for the optional **phone** permission. Android words it as "make and
  manage phone calls", but TowerScope only reads the network type and 5G details. You can say no.
- **Not now** skips the location request. A small *Location is off* card stays on the Overview with a
  **Turn on location** button, and the Speed tab still works.

---

## Overview

<img src="https://raw.githubusercontent.com/garyleebairdjr-cmyk/towerscope-live/main/docs/screenshots/overview.png" width="260" align="right" alt="Overview screen">

The first screen answers *"which tower am I on, and how far away is it?"*

- **Header:** your carrier, network code, GPS accuracy, network type (LTE, 5G NSA, 5G SA…) and whether
  your data is going over **Cellular** or **Wi-Fi**. The green **LIVE** badge means real readings
  are coming from the modem.
- **Serving tower distance:** the best available estimate, with the other unit alongside
  (for example *128 ft ≈ 0.039 km*). The line below says which method produced it.
- **Radar:** you're in the middle. It rotates with your compass so it matches the way you're facing.
  - The **red N** is true north (maps and tower bearings use it). The **amber MN** is magnetic north,
    where a hiking compass points. The line under the radar says how far apart they are where you are.
  - When the tower's position is known, a **bold beam** points to it, tagged with its bearing. The line
    below says which way to turn, for example *Tower 235° SW · turn 40° left*.
  - A **dashed ring** means the distance is known but the direction isn't. Add a free
    [OpenCelliD key](FAQ-and-Troubleshooting#how-do-i-get-an-opencellid-key) to place the tower exactly.
  - With a key, towers appear as dots you can tap.

<br clear="right">

<img src="https://raw.githubusercontent.com/garyleebairdjr-cmyk/towerscope-live/main/docs/screenshots/overview-signal.png" width="260" align="right" alt="Signal gauge and estimated speeds">

Scroll down for:

- **Signal gauge:** the main signal-strength reading (RSRP on 4G/5G) with a grade from *Very poor*
  to *Excellent*, plus the **link score** (0–100), **SINR**, **RSRQ** and **path loss**.
- **Diagnosis:** suggestions for this spot. See [below](#diagnosis).
- **Distance and bearing**, and **estimated download/upload** speeds from the radio model, next to
  Android's own estimate.
- **Explore:** shortcuts to the serving cell, *Find best spot*, the *Better signal guide*, and more.
- **History & patterns** (open-source edition): a shortcut at the bottom. See [below](#history--patterns).

<br clear="right">

## Diagnosis

The Diagnosis card checks the live readings for common problems and suggests **one concrete thing to do**
for each, with a button that opens the right settings page and a **Why?** link to the explanation.

| It notices… | And suggests… |
|---|---|
| Weak signal (below −100 / −110 dBm) | Moving: window, higher floor, side facing the tower, then *Find best spot* |
| Strong but noisy signal (SINR below 0 dB) | Trying a different room or window |
| A neighbor cell 6 dB+ stronger for 30 s or more | Toggling airplane mode so the phone picks again |
| Weak 5G | Trying LTE mode |
| Battery saver on | Turning it off when you need speed |
| Very weak signal or 3G/2G | Wi-Fi calling for calls |
| A VPN active | Pausing it for speed tests |
| Software older than about 6 months | Checking for updates |
| Good signal but slow speed test | That it's probably a busy tower, not your phone |

If nothing is wrong, it says so. The rules are deliberately cautious, so a suggestion is worth trying.

---

## Signal tab

<img src="https://raw.githubusercontent.com/garyleebairdjr-cmyk/towerscope-live/main/docs/screenshots/signal.png" width="260" align="right" alt="Signal tab">

- **Link quality:** a 0–100 score that combines signal strength, clarity (SINR) and quality (RSRQ),
  with a one-line verdict.
- **Live history:** a chart of the last few minutes. Switch between RSRP, RSRQ, SINR, RSSI and timing
  advance. Colored bands show the grades; min, average, max and standard deviation are listed below.
- **Measurements:** every value the modem reports. Tap one to drill in.
- **Serving vs. neighbors:** how the cells your phone can hear compare.

<br clear="right">

### Metric drill-down

<img src="https://raw.githubusercontent.com/garyleebairdjr-cmyk/towerscope-live/main/docs/screenshots/metric-drilldown.png" width="260" align="right" alt="RSRP drill-down">

Tap any measurement to see:

- where it sits on a color-coded scale, and its full session history;
- values **derived from it**: path loss, margin over thermal noise, the distance it implies, expected
  modulation, and so on;
- **What it is**, **what affects it** and **how to improve it**, in plain language.

<br clear="right">

---

## Cell detail

<img src="https://raw.githubusercontent.com/garyleebairdjr-cmyk/towerscope-live/main/docs/screenshots/cell-distance.png" width="260" align="right" alt="Cell detail: distance">

Tap the serving cell (or any cell on the Towers tab) for everything about it:

- **Distance: method comparison.** Each method's estimate with an uncertainty bar, so you can see
  how far they agree. The best estimate is shown in **miles (and feet)** and **kilometres (and metres)**.
- **Throughput model:** every input to the speed estimate: bandwidth, SINR, modulation, MIMO layers,
  uplink budget.

<br clear="right">

<img src="https://raw.githubusercontent.com/garyleebairdjr-cmyk/towerscope-live/main/docs/screenshots/cell-throughput.png" width="260" align="right" alt="Throughput model">

- **Spectrum:** band, downlink and uplink frequencies, duplex mode, wavelength.
- **Path geometry:** Fresnel zone, radio horizon, elevation angle, Doppler shift.
- **Identity:** decoded IDs (eNB/gNB tower ID, sector, tracking area, PCI…).
- **Tower position**, compass arrow and bearing, when the tower's location is known.

Details: [How the numbers are calculated](How-the-Numbers-Are-Calculated).

<br clear="right">

---

## Towers tab

- **Connected:** the cells carrying your traffic (serving, plus secondary/5G cells).
- **Heard by your phone:** neighbor cells, strongest first.
- **Switch towers:** buttons that open airplane mode and network mode, the two settings that make your
  phone choose a tower again. No app can pick a tower for you. See the [FAQ](FAQ-and-Troubleshooting#can-i-choose-which-tower-my-phone-uses).
- **Database nearby:** towers recorded in OpenCelliD within about 1 km (0.6 mi). In the US, on Android, they come
  with the app, and a key adds the latest; elsewhere it needs a key. On iPhone the
  Towers tab opens here, because the phone can't report the cells it hears.

---

## Speed tab

<img src="https://raw.githubusercontent.com/garyleebairdjr-cmyk/towerscope-live/main/docs/screenshots/speed-test.png" width="260" align="right" alt="Speed test running">

Runs a test against Cloudflare's speed-test servers:

1. **Ping and jitter:** median response time and how much it varies.
2. **Download:** 4 parallel streams for 8 seconds.
3. **Upload:** 3 parallel streams for 8 seconds.

The first second of each phase is ignored while the connection ramps up. If you're on mobile data, the
app asks first: a test on fast 5G can use **100 MB or more**.

<br clear="right">

<img src="https://raw.githubusercontent.com/garyleebairdjr-cmyk/towerscope-live/main/docs/screenshots/speed-results.png" width="260" align="right" alt="Speed results">

Afterwards you get a throughput-over-time chart and **Measured vs. predicted**: your result next to what
the radio model expects, Android's estimate, and the channel's theoretical peak, plus a verdict such as
*"In line with what your signal supports"* or *"Below what the signal supports: the cell is probably
shared with other users"*.

> If you're on Wi-Fi, the test measures your Wi-Fi, not the cell tower. The app reminds you.

<br clear="right">

---

## Find best spot

Opened from the Diagnosis card or **Explore**, then **Find best spot**.

1. Hold the phone the way you normally do and walk slowly.
2. Pause about **5 seconds** at each place. The big number is a 4-second average, because single
   readings jump around.
3. Watch the trend line (*"▲ 4.5 dB better than a few seconds ago"*). The phone **vibrates** when you
   reach a new best.
4. Tap **Save this spot** and name it (*"Kitchen window"*). Saved spots are ranked strongest first
   and kept between sessions.

While this screen is open the app reads the radio every second instead of every 3 seconds.
Differences under about 3 dB are normal variation; 10 dB is ten times the power.

---

## History & patterns

*Open-source edition only.* Open it from the bottom of **Overview**, or from **Settings**, then **History**.
Recording is off until you turn it on there. Once it's on, the longer you use the app, the more it can tell you:

- **Best places:** areas of about 100 m where you've spent time, ranked by typical signal, with typical
  download speed where you've run tests. The area you're in is marked *Here*.
- **Time of day:** typical signal and speed by morning, afternoon, evening and night, with a plain-language
  finding when there's a real difference (for example, *speeds here are about 60% lower in the evening*).
- **Busy times:** cells that tend to be slower at a certain part of the day. Each cell is compared only with itself, and
  only when the signal was about as strong. It needs speed tests on the same cell on several days: at least six in that
  part of the day and six at other times (tests within half an hour count as one). Diagnosis also mentions it when you're
  on that cell at that time.
- **Your towers:** every cell you've used, with your typical signal and speed on each.
- **Alerts:** a warning when this week is clearly worse than usual where you are (6 dB weaker signal, or
  downloads 40% slower), comparing readings from the same phone only.

Every finding waits for enough data, so one bad reading doesn't produce advice. Below the findings you
choose what's kept: see [Privacy and Permissions](Privacy-and-Permissions#your-history-choices).

The settings at the bottom of the screen:

- **Record history:** off until you turn it on.
- **Keep recording when the app is closed:** off by default. It runs with a notification the whole time;
  tap **Stop** in the notification (expand it first on Samsung phones) or turn the switch off to end it. The
  radio is read about every 20 seconds and location about every 30 seconds while the app is closed. On
  Android 13 and newer, the first time you turn it on, Android asks whether TowerScope may show
  notifications. Allow it, so the Stop button is visible.
- **Location with each reading:** Exact, Approximate (the default) or None.
- **Include in my Google backup:** off by default.
- **Export as a spreadsheet (CSV):** opens Android's share sheet with `towerscope-history.csv`, so you can
  save it to Files or Drive, or send it where you choose. Each row is one reading or speed test, with the time
  (UTC and local hour), location, cell, signal or speeds, and the phone model. You can open the file on the
  [signal map](https://garyleebairdjr-cmyk.github.io/towerscope-live/map/), a web page that keeps it in your browser.
- **Delete all history.**

## Settings

- **Tower database:** the towers that come with the app, and your OpenCelliD key (stored only on the phone, excluded from backups).
- **Propagation model:** environment (urban, suburban, rural), tower height, transmit power and handset
  power. These tune the path-loss distance and speed estimates.
- **Display:** units (miles/feet or km/m; defaults to your region) and refresh rate.
- **TowerScope Live unlock** (Google Play and iPhone editions): days left in the free trial, **Unlock**
  for the one-time price, and **Restore purchase** if you've bought it before on the same Google or Apple
  account.
- **History** (open-source edition): a shortcut to History & patterns, with what's being recorded.
- **About:** version, **edition** (Google Play, Open source or App Store) and data sources.

**Device & network** (from **Explore** on the Overview tab) shows your phone model, Android or iOS version,
network details, Android's bandwidth estimates and the current GPS fix.

## On iPhone

The iPhone version uses the same screens, with what Apple allows:

- **Overview:** your network type, and the **nearest known tower** from OpenCelliD with its distance,
  direction and compass beam. A note under the radar says it may not be the tower your iPhone is using.
  Without an OpenCelliD key, the note tells you to add one.
- **Signal:** a note explaining that iPhones don't let apps read signal strength.
- **Towers:** opens on **Database nearby**.
- **Speed:** the full speed test. The "predicted" comparison needs signal readings, so it's Android-only.
- **No History & patterns**, background recording or export, the same as the Google Play edition.
