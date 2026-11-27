# A tour of the app

TowerScope Live has four tabs (**Overview**, **Signal**, **Towers** and **Speed**) plus detail screens
you reach by tapping almost anything. Screenshots were taken on a Samsung Galaxy A16 on T-Mobile LTE.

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
- **Database nearby:** towers recorded in OpenCelliD within about 1 km (0.6 mi). Needs a key.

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
- **Your towers:** every cell you've used, with your typical signal and speed on each.
- **Alerts:** a warning when this week is clearly worse than usual where you are (6 dB weaker signal, or
  downloads 40% slower), comparing readings from the same phone only.

Every finding waits for enough data, so one bad reading doesn't produce advice. Below the findings you
choose what's kept: see [Privacy and Permissions](Privacy-and-Permissions#your-history-choices).

## Settings

- **Tower database:** your OpenCelliD key (stored only on the phone, excluded from backups).
- **Propagation model:** environment (urban, suburban, rural), tower height, transmit power and handset
  power. These tune the path-loss distance and speed estimates.
- **Display:** units (miles/feet or km/m; defaults to your region) and refresh rate.
- **About:** version and data sources.

**Device & network** (from **Explore** on the Overview tab) shows your phone model, Android version,
network details, Android's bandwidth estimates and the current GPS fix.
