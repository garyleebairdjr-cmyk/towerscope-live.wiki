# Understanding your signal

Your phone reports a handful of numbers about its connection. Here's what they mean, using the same
grades TowerScope Live shows. All signal values are in **dB** or **dBm**, which are logarithmic:

> **Every 3 dB is double (or half) the power. Every 10 dB is ten times.** So −90 dBm is ten times
> stronger than −100 dBm, and −70 dBm is a hundred times stronger.

Signal values are negative. **Closer to zero is better** (−80 beats −110).

> These readings come from the Android editions. iPhones don't let apps read signal strength, so the iPhone
> version can't show them; this page still explains what the numbers mean if you see them elsewhere.

---

## The two that matter most

### RSRP: how loud the tower is

*Reference Signal Received Power* (4G LTE and 5G). The power of the tower's reference signal at your
phone. It's the best single measure of signal strength, and it doesn't change with how busy the tower is.

| RSRP | Grade | What to expect |
|---|---|---|
| −80 dBm or higher | 🟢 Excellent | Full speed, if the tower isn't busy |
| −80 to −90 | 🟢 Good | Fast and reliable |
| −90 to −100 | 🟡 Fair | Fine for most things; speed starts to drop |
| −100 to −110 | 🟠 Poor | Slower, video may buffer |
| below −110 | 🔴 Very poor | Unreliable data, calls may drop |

**Affected by:** distance to the tower, walls and windows, terrain, the frequency band (low bands travel
farther), and whether you're in the antenna's main beam.

### SINR: how clearly you can hear it

*Signal to Interference plus Noise Ratio*. How much louder your tower is than everything else: other
towers on the same frequency, plus background noise. Strength gets the signal to you; **SINR decides
how fast data can go**.

| SINR | Grade | Meaning |
|---|---|---|
| 20 dB or higher | 🟢 Excellent | Highest data rates possible |
| 13 to 20 | 🟢 Good | Fast |
| 5 to 13 | 🟡 Fair | Moderate speeds |
| 0 to 5 | 🟠 Poor | Slow, error-prone |
| below 0 | 🔴 Very poor | Interference is louder than your tower |

> **Strong but noisy** (good RSRP, low SINR) usually means you're where two or more towers overlap.
> A different room or window can change it.

Some phones (several Samsung models among them) don't report SINR and send a constant 0 instead.
TowerScope Live detects that and shows **—** rather than a misleading 0.

---

## The supporting cast

### RSRQ: signal quality

*Reference Signal Received Quality*. Compares the reference signal to everything received on the
channel, so it drops when the cell is busy or there's interference.

| RSRQ | Grade |
|---|---|
| −10 dB or higher | 🟢 Excellent |
| −10 to −13 | 🟢 Good |
| −13 to −16 | 🟡 Fair |
| −16 to −19 | 🟠 Poor |
| below −19 | 🔴 Very poor |

### RSSI: total received power

*Received Signal Strength Indicator*. Everything your phone receives on the channel: your tower,
other towers, and noise. Higher isn't automatically better, because it includes interference. It's
mainly useful next to RSRP.

### CQI: channel quality report

*Channel Quality Indicator*, 0–15. What your phone tells the tower about how good the channel is,
which decides the modulation (QPSK, 16QAM, 64QAM, 256QAM). It's usually only reported **during a
data transfer**, so run a speed test to see it.

### TA: timing advance

How early your phone must transmit so its signal arrives at the tower on time. It grows with distance,
which makes it the **most accurate distance measurement** the app has, when available:

- **4G LTE:** each step is about **78 m (256 ft)**. TA 0 means within about 78 m.
- **2G GSM:** each step is about 554 m (1,817 ft).
- **5G:** reported in microseconds on Android 14 and newer.

Like CQI, many phones only report TA while data is flowing.

### 3G: RSCP and Ec/No

On 3G (WCDMA), **RSCP** plays the role of RSRP (−70 dBm or higher is excellent; below −105 is poor), and
**Ec/No** the role of quality (−6 dB or higher is excellent; below −18 is poor).

---

## Link score (0–100)

A single number combining the key readings, weighted by how much they affect real performance:

- **4G/5G:** 45% signal strength (RSRP), 35% clarity (SINR), 20% quality (RSRQ)
- **3G:** 60% RSCP, 40% Ec/No
- **2G:** signal strength only

Each value is scaled between a "useless" and a "great" level (for RSRP, −120 to −75 dBm). Readings the
phone doesn't report are left out and the rest re-weighted.

---

## Signal bars

The bars in your status bar are set by each phone maker and carrier, and mostly follow RSRP. They don't
show interference or how busy the tower is, so **full bars can still mean slow data**, and two phones
can show different bars in the same spot.

## Network types

| Shown as | Meaning |
|---|---|
| **LTE** | 4G |
| **LTE-A** / carrier aggregation | 4G combining several channels for more speed |
| **5G NSA** | "Non-standalone" 5G: a 5G link added on top of a 4G connection. The most common kind. |
| **5G SA** | "Standalone" 5G: the whole connection is 5G |
| **HSPA+ / UMTS** | 3G |
| **GSM / EDGE** | 2G |

Next: [How the numbers are calculated](How-the-Numbers-Are-Calculated) · [Better signal guide](Better-Signal-Guide)
