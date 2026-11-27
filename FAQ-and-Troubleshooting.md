# FAQ and troubleshooting

## Getting started

### Is it free?
Yes. No ads, no subscriptions, no accounts. The code is open source.

### Which phones does it work on?
Android 10 or newer with a SIM card. All the main features work on any carrier. How much detail you get
(neighbor cells, timing advance, SINR) depends on what your phone's modem reports, which varies by
manufacturer. iPhones are limited by Apple; see [iPhone](iPhone).

### How do I get an OpenCelliD key?
It's free and takes about a minute:

1. In TowerScope Live, open **Settings → Tower database** and tap **Get a free key**
   (or go to [opencellid.org](https://opencellid.org/register.php)).
2. Enter your email address and tap **LOGIN WITH EMAIL** (or **Sign-up for free** if you're new).
3. Open the email titled *OpenCelliD Project magic link* and tap **click here**. That signs you in.
4. On the dashboard, open **Access Tokens** and tap the copy button next to your token. It starts with `pk.`
5. Back in TowerScope Live, paste it into the **API key** field and tap **Save key**.

OpenCelliD calls it an *access token* and the app calls it an *API key*; they're the same thing.
There's a [step-by-step guide with pictures](Getting-an-OpenCelliD-Key).

The key lets the app look up where towers are, which enables the bearing, compass arrow and exact
distance by GPS. It's stored only on your phone, and it's kept when you update the app.

### Can I choose which tower my phone uses?
No. Your phone and your carrier choose the tower, and Android and iOS don't let any app pick one, with
or without a key. You can make the phone choose again, though. At the bottom of **Towers → Detected by
phone** there are two buttons:

- **Open airplane mode:** turn it on, wait about 10 seconds, then turn it off. The phone searches again
  and often lands on a stronger cell.
- **Open network mode:** if 5G is weak, choose LTE. That often moves you to a stronger tower. Set it back
  when you move somewhere else.

### Does it use much data?
Almost none, except speed tests. A tower lookup is a few kilobytes. A speed test can use **100 MB or
more** on fast 5G, so the app asks before testing on mobile data.

### Does it drain the battery?
Only while it's open on screen. The radio and GPS readings stop when you switch away. Find best spot
reads the radio once a second, so it uses a little more while it's open.

## "Why does it show…"

### …a dashed ring instead of a tower on the radar?
The distance is known (from timing advance or the signal model) but the direction isn't. Phones don't
report where towers are. Add an [OpenCelliD key](#how-do-i-get-an-opencellid-key) to place it. Very new
towers may not be in the database yet.

### …"Path-loss model · low" as the distance?
Your phone isn't reporting timing advance right now (many phones only do during data transfer), so the
distance comes from the signal strength, which walls easily confuse. Run a speed test and look again;
timing advance often appears during the test.

### …a different distance on each method?
They're independent estimates with different accuracy. Timing advance and GPS + database are the most
reliable; the path-loss model is rough; the free-space figure is only a maximum. See
[How the numbers are calculated](How-the-Numbers-Are-Calculated).

### …SINR as "—"?
Your phone doesn't report it. Some modems send a constant 0 dB placeholder instead of the real value;
the app detects that and hides it rather than showing a misleading number.

### …CQI or TA as "—"?
Most modems only report these while data is moving. Start a speed test or stream a video and check again.

### …full bars but slow speeds?
Bars mostly reflect signal strength. Slow speed with a strong signal usually means interference (low
SINR) or a busy tower. See [When it's the network, not your phone](Better-Signal-Guide#when-its-the-network-not-your-phone).

### …a much slower speed test than the estimate?
The estimate is what your **signal** could support. The test measures what you **actually** get,
including how many other people share the tower. A big gap with good signal points to congestion. Also
check you're not on Wi-Fi or a VPN.

### …different results than another app or my carrier's app?
Apps take readings at different moments, average differently, and grade on different scales. Signal
varies by several dB from second to second. Compare averages, not single numbers.

## Problems

### The app says "Acquiring signal…" forever
- Check that **Location** permission is allowed, and that location is turned on in quick settings.
- Make sure you have a SIM and aren't in airplane mode.
- Some phones briefly report no cells; the app holds the last reading for 15 seconds, so a longer gap
  means the modem genuinely reports nothing. Restart the app.

### A settings button opens the wrong page
Phone makers organize Settings differently and apps can't open every page directly. The app opens the
closest available page; for example, Wi-Fi calling may open your network/connections page, where
**Wi-Fi calling** is listed.

### Installation fails
See [Installation problems](Installing-on-Android#installation-problems).

### I found a bug
Please open an [issue](https://github.com/garyleebairdjr-cmyk/towerscope-live/issues) with your phone
model, Android version, carrier, and a screenshot if you can.
