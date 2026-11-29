# How the numbers are calculated

Your phone reports raw radio measurements. Everything else TowerScope Live shows (distance, speed
estimates, frequencies, geometry) is **calculated** from them using standard radio-engineering models.
This page explains how, and how much to trust each result.

> These are engineering estimates, not lab measurements. The app always tells you which method produced
> a number and how confident it is.

> **Android and iPhone.** Everything on this page applies to the Android editions, which read the radio.
> iPhones don't let apps read radio measurements, so the iPhone version only uses the first distance method
> below (your GPS position to a tower's position in OpenCelliD), applied to the *nearest known* tower, plus
> the bearing. Speed estimates need signal readings, so they're Android-only.

---

## Distance to the tower

The app runs up to four independent methods and shows them side by side on the **Cell detail** screen,
each with an uncertainty bar. The headline distance is the most trustworthy one available.

| Method | Needs | Confidence | How it works |
|---|---|---|---|
| **GPS to tower database** | OpenCelliD key + GPS | High if the tower is well surveyed; low with few reports or another sector's position | Great-circle (haversine) distance between your GPS fix and the tower's recorded position. |
| **Timing advance** | TA reported by the modem | High | The tower measures signal round-trip time. LTE steps are 16 Tₛ ≈ **78.1 m** of one-way distance; GSM ≈ 554 m. Reflections can only make it read longer, never shorter. |
| **Path-loss model** | RSRP + band | Low (±50%) | Inverts the Okumura-Hata / COST-231 model: path loss = assumed transmit power − measured RSRP, then solves for the distance that produces it in your environment. |
| **Free-space limit** | RSRP + band | Upper bound only | The farthest the tower could be if nothing at all were in the way. The real distance is always shorter. |

**Which one becomes the headline:**

1. A position the tower **broadcasts** itself (older CDMA networks).
2. A **well-surveyed** database position: at least 3 reports and a stated range of 2 km or less.
3. **Timing advance**, when the database position is weak. OpenCelliD positions are averages of where
   phones heard the cell, so with only one or two reports they can be hundreds of metres off, while
   timing advance is good to about ±78 m on LTE. The weak database distance still appears in the
   comparison, and still gives the direction.
4. A weak database position, when there's no timing advance.
5. The path-loss model, as a last resort.

**When your exact sector isn't in the database:** a tower usually has three or more sectors (antennas
facing different ways), and OpenCelliD often has some of them but not others. On LTE, if your sector is
missing, the app looks for another sector of the same tower (same eNB number) in the nearby-towers search
and uses its position. It's labelled *"sector N of the same tower"* and always counts as low confidence.

**Tuning:** in Settings you can set the environment (urban, suburban, rural), tower height (default 30 m)
and reference transmit power (default 30 dBm per resource element). These only affect the path-loss
method.

**Why the path-loss model is rough:** a wall can cost 10–20 dB, which the model can't tell apart from
extra distance. Indoors it usually over-estimates.

## Bearing (direction)

Only possible when the tower's position is known (from OpenCelliD, or broadcast by older CDMA networks).
The app computes the **great-circle initial bearing** from your GPS position to the tower, and the radar
and compass arrow apply your phone's compass with **magnetic declination** correction so north is true
north.

The declination comes from the World Magnetic Model for your position and date: Android's
`GeomagneticField`, or CoreLocation's true heading on iPhone. In the continental US it ranges from about
15° W in Maine to about 15° E in Washington State. The radar shows magnetic north as a separate amber
**MN** marker. Until GPS has a fix the correction can't be applied yet, and the caption under the radar
says the N shown is magnetic.

## Band and frequency

Your phone reports a channel number. The app converts it to a band and exact frequencies using the 3GPP
tables:

| Network | Channel | Standard |
|---|---|---|
| 4G LTE | EARFCN | 3GPP TS 36.101 |
| 5G NR | NR-ARFCN | 3GPP TS 38.104 |
| 3G | UARFCN | 3GPP TS 25.101 |
| 2G | ARFCN | 3GPP TS 45.005 |

Where 5G bands overlap (for example n38 and n41), it uses the band the modem reports, then the region.
If a modem reports an impossible channel number, it falls back to the middle of the reported band.

## Download and upload estimates

### Download

An **attenuated Shannon model** (3GPP TR 36.942): throughput per Hz rises with SINR, scaled down to
real-world efficiency.

- **Spectral efficiency** = 0.6 × log₂(1 + SINR), capped at 5.5 bit/s/Hz (practical 256-QAM).
- **Bandwidth**: from the phone when reported (including all carrier-aggregation channels), otherwise
  typical values.
- **Overheads**: about 25% control overhead for LTE, 14% for 5G; a 70–74% downlink share on TDD bands.
- **MIMO**: 2 or 4 layers, ramped down at low SINR, since spatial streams need a clean signal.
- **5G NSA**: the 5G link is added to the 4G link.

If SINR isn't reported, it's estimated from RSRQ or RSRP (and the app says so).

### Upload

Upload is usually limited by your **phone's transmit power** (23 dBm), not the tower. The app builds a
link budget (phone power + tower antenna gain − cable loss − path loss) and tries several allocation
widths, because concentrating power in a narrower channel can be faster at long range. Efficiency uses
0.5 × log₂(1 + SINR), capped at 4.2 bit/s/Hz.

### Comparing with the speed test

| Result | Likely meaning |
|---|---|
| Measured ≈ predicted | The radio link is the limit. Better signal = faster. |
| Measured **much lower** with good signal | The cell is busy (congestion), or a VPN, server or Wi-Fi is the bottleneck. |
| Measured **higher** | Extra carriers the phone didn't report, or a lightly loaded cell. |

3G and 2G use typical peak rates for their category, scaled by signal quality.

## Other derived values

| Value | Formula / source | Why it's interesting |
|---|---|---|
| Path loss | assumed transmit power − RSRP | How much signal is lost on the way (120–140 dB is common). |
| Free-space path loss | 20·log₁₀(d) + 20·log₁₀(f) + 32.44 | Loss with nothing in the way. |
| Thermal noise | −174 dBm/Hz + 10·log₁₀(15 kHz) + noise figure | The floor your signal must beat. |
| Fresnel zone radius | 17.32 · √(d / 4f) m | Space that must be clear around the line of sight. |
| Radio horizon | 4.12 · (√h₁ + √h₂) km | How far the tower can "see" over the Earth's curve. |
| Elevation angle | from height difference and distance | How steeply you look up at the antenna. |
| Doppler shift | v · f / c | Frequency shift while moving (from GPS speed). |
| Wavelength | c / f | Physical size of the radio wave. |
| eNB / gNB ID | cell ID ÷ 256 (LTE), ÷ 4096 (5G, typical) | Identifies the physical tower site; the rest is the sector. |

## Wi-Fi and Bluetooth distance

Wireless mode uses a log-distance path-loss model:

`distance in metres = 10 ^ ((signal at 1 m − measured signal) / (10 × exponent))`

The exponent describes the surroundings (2 is open air, 3 a typical home, 4 or more many walls). The signal at one
metre is a setting you can calibrate. For 5 and 6 GHz Wi-Fi it's shifted by 20·log₁₀ of the frequency ratio, and for
Bluetooth by the transmit power when the device advertises it. Results are held between 0.1 and 500 m.

Find mode averages readings by compass heading and fits one smooth lobe around the circle, which is the shape your
body's shading gives. The arrow points to the lobe's peak. The confidence depends on how much the signal varied,
how well the lobe fits, and how many directions were measured.

## Busy times

For each cell, download tests in one part of the day are compared with those at other times. A cell is listed when:

- typical speed is at least 40% lower, and most pairs of tests agree (85%, or 92% when there are few)
- the signal then isn't more than 3 dB weaker, which would explain it by itself
- there are at least 6 test sessions on at least 3 days on each side

**Likely** means at least 8 sessions on 5 days each side, or that the radio readings agree. The radio check compares RSRQ
with what's normal for that cell at the same signal strength, by day. On its own it's only **a hint**, because interference
looks the same. On made-up random speeds, this reported a busy cell that wasn't there in about 2% of cases or fewer.

## Data sources

- **Tower positions:** [OpenCelliD](https://opencellid.org), the world's largest open database of cell
  towers, crowd-sourced (CC BY-SA 4.0). Positions are estimates from user measurements, typically
  accurate to tens to hundreds of metres.
- **Speed test:** Cloudflare's public speed-test endpoints (`speed.cloudflare.com`).

The math is unit-tested in the repository (`shared/src/commonTest`).
