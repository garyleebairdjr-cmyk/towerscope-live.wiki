# Better signal: what actually works

Most signal problems come down to **where you are**, **what the network is doing**, or **a few phone
settings**. This guide explains which fixes really work, roughly how much they help, and which popular
tricks don't. The same guide is built into the app (**Explore → Better signal guide**).

> Figures are typical ranges from field experience and published measurements, not guarantees. Every
> building, phone and network is different.

## The short version

In rough order of how much they usually help:

| | Fix | Typical gain |
|---|---|---|
| 1 | **Move**: a window, a higher floor, or the side of the building facing the tower | Often **10–20 dB** |
| 2 | If a nearby cell is much stronger, **toggle airplane mode** so the phone picks again | Varies |
| 3 | If 5G is weak, **try LTE**. **Turn off battery saver** when you need speed. | Situational |
| 4 | Indoors with weak signal, use **Wi-Fi calling** for calls | Fixes calls, not data |
| 5 | For a permanent fix: a **certified signal booster** or your carrier's **network extender** | Large, when installed well |
| ⚠️ | Good signal but slow? The **tower is probably busy**. That isn't something your phone can fix. | — |

---

## What an app can and can't do

Android and iOS **don't let ordinary apps change radio settings**. No app from an app store can lock
bands, pick a tower, change the network mode or toggle airplane mode for you; those need system
privileges or a rooted phone.

What TowerScope Live does: measure carefully, spot common problems, tell you which fix is likely to
help, and open the right settings page so you can make the change yourself.

> ❗ **Any app that claims to boost your signal on its own is not telling the truth.** Software can't
> make radio waves stronger.

## Move to a better spot

**Typical gain: often 10–20 dB**, usually the biggest single improvement.

Buildings block signal. Brick and concrete can cost **10–20 dB**. Energy-efficient (low-E) coated
windows and metal siding can cost **25 dB or more**. Basements are often the worst.

- Try a **window**, ideally one facing the tower. With an OpenCelliD key, the app shows which way that is.
- **Go up** a floor if you can.
- **Move a metre or two.** Signal reflects off walls and furniture, so it varies over short distances.
- Use **Find best spot**: walk slowly, pause a few seconds at each place, and save the spots you try.

> Readings lag by a second or two and bounce around naturally. Compare averages over a few seconds, not
> single readings.

## How you hold it, and your case

**Typical gain: about 3–10 dB**

Your hand absorbs radio energy. Covering the antenna areas (usually the top and bottom edges) can cost
several dB. Metal cases, cases with metal plates, and magnetic mounts can cost more.

**To test:** stand still, note the average signal in Find best spot, then remove the case or change your
grip and compare. A difference under 2–3 dB is just normal variation.

## Get onto a better cell

**Typical gain: varies**

Phones don't always use the strongest nearby cell. **The network** decides which cell and band you use,
based on load, band priority and handover settings. Sometimes a phone stays on a weaker cell after you
move.

The app watches the neighbor cells your phone hears. If one stays clearly stronger (**6 dB or more for
30 seconds**), it suggests a reset: turn **airplane mode on for about 10 seconds**, then off. The phone
chooses a cell from scratch.

> The network may move you back on purpose, for example to keep a busy cell from getting overloaded.
> If it keeps happening, it's a network decision, not a phone fault.

## When 5G is worse than LTE

**Typical gain: situational**

5G isn't always faster. Most phones use **5G NSA** (non-standalone), which adds a 5G link on top of
LTE. When the 5G part is weak, the phone can spend effort and battery holding onto it, and speeds can be
worse than plain LTE.

If the app reports weak 5G and speeds are poor, try **Settings → Mobile networks → Network mode → LTE**
(names vary by phone). Run a speed test before and after.

> Remember to switch back to 5G when you're somewhere with good 5G coverage.

## Battery saver

Power-saving modes can **turn off 5G**, restrict background data and slow the processor. On Samsung
phones, turning off 5G is an option inside **Power saving**. That's fine when battery matters, but turn
it off when you need full speed or a fair speed test.

## Wi-Fi calling

**Fixes calls, not data.** With Wi-Fi calling, calls and texts go over your Wi-Fi internet instead of the
cell network. Where the signal is weak indoors, it's the easiest way to stop dropped calls. It needs your
carrier to support it; most major carriers do.

## Software and carrier updates

Fixes for the **modem** (the phone's radio chip) and **carrier settings** arrive through system updates.
Staying updated sometimes improves signal, battery use and 5G behavior. Don't expect big jumps, though:
the radio hardware and the network matter far more.

## Boosters and other hardware

**Typical gain: large, when installed well.** If a spot will always be bad (home office, basement, rural
house), hardware is the real fix:

- **Signal booster (cellular repeater):** an outdoor antenna picks up the signal and an indoor antenna
  rebroadcasts it. In the US, use an **FCC-certified** booster and **register it with your carrier**.
- **Placement of the outdoor antenna matters most:** high up, pointed at the tower. The app's radar,
  compass and Find best spot help you aim it.
- **Network extender / femtocell:** some carriers offer a small cell that connects over your home
  internet.
- **Wi-Fi calling** (free) is often enough if the problem is only calls.

> A booster can only amplify signal that exists. If there's no usable signal at the outdoor antenna
> either, it won't help.

## When it's the network, not your phone

A tower's capacity is **shared by everyone connected to it**. If your signal is good but speeds are poor,
especially in the evening or at busy places, the cell is probably congested.

The app compares the measured speed with what your signal should support. A big gap with a good signal
points at congestion; testing again at another time usually confirms it. (In testing, the same cell
measured **2.85 Mbps and then 35 Mbps** two minutes apart, with the same signal.)

- **Reporting a problem to your carrier?** Specific numbers help: time, location, tower (eNB/gNB) ID,
  RSRP, SINR and measured speed. The app shows all of these.
- **VPNs** route traffic through another server, so a speed test measures that path. Pause the VPN to
  test the cell itself.

## Things that don't work

| Claim | Reality |
|---|---|
| "Signal booster" apps | Software can't increase signal strength. At best they toggle settings you can change yourself. |
| Antenna stickers and "amplifier" patches | No measurable effect. |
| Clearing cache, closing apps, freeing RAM | Doesn't affect the radio. |
| Turning off Wi-Fi or Bluetooth to help cellular | No meaningful effect, and Wi-Fi calling actually helps. |
| Secret dialer codes | Codes like `*#*#4636#*#*` open diagnostic menus. On some phones they let you pick the network type; none increase signal, and many are blocked on carrier phones. |
| More bars = faster | Bars reflect strength, not interference or how busy the tower is. |

## Only possible with root or service menus

**Band locking** and **cell locking** (forcing a specific band or tower) are possible on some phones
through hidden service menus, or with root access and specialist tools. They can help experts in specific
situations, such as forcing a less crowded band.

> They can also leave you with worse or no service when you move, and rooting can void your warranty and
> weaken security. Most US carrier phones block the service menus. TowerScope Live doesn't do this and
> doesn't recommend it for everyday use.
