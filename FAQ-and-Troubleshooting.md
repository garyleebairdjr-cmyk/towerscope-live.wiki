# FAQ and troubleshooting

## Getting started

### Is it free?
It depends on the [edition](Editions):

- **Open-source edition for Android** (the one on the [Download](Download) page): free.
- **Google Play edition** and **iPhone** (both being prepared): free for 7 days, then a one-time $1.99
  unlock. Not a subscription; nothing renews.

All editions have no ads and need no account. The code is open source.

### Which edition should I use?
If you want to see your tower, understand your signal and run speed tests, the Google Play edition (or the
iPhone version) is the simple, private choice. If you want long-term history, export, or recording with the
app closed, use the open-source edition. You can install both Android editions on one phone. See
[Editions](Editions).

### Which phones does it work on?
Android 10 or newer with a SIM card. All the main features work on any carrier. How much detail you get
(neighbor cells, timing advance, SINR) depends on what your phone's modem reports, which varies by
manufacturer. iPhones are limited by Apple; see [iPhone](iPhone) and the next question.

### Why can't the iPhone version show my tower or signal?
Apple doesn't let any iPhone app read which tower the phone is connected to, the cell ID, or signal
strength. TowerScope doesn't try to get around that. On iPhone it shows your network type, the towers
recorded near you in OpenCelliD, the distance and direction to the nearest one, and the full speed test.
The nearest known tower may not be the one your iPhone is using, and the app says so.

### How does the free trial work?
- **Google Play edition:** 7 days from the first time you open the app. The date is kept on the phone, so
  uninstalling resets the trial (and erases your settings).
- **iPhone:** the app explains the trial first and starts it when you tap **Start my free 7-day trial**. The
  start is recorded with your Apple Account where possible; a new device may get a new trial.
- When it ends, the app shows the unlock screen until you buy the one-time unlock. **Restore purchase** brings
  back an unlock you've already bought on the same Google or Apple account, for example on a new phone.
- **Settings**, then **TowerScope Live unlock**, shows the days left.

### Why does Android say the app wants to "make and manage phone calls"?
That's Android's name for the phone permission (`READ_PHONE_STATE`). TowerScope uses it only for the
network type, 5G status and carrier aggregation. It never makes calls or reads your number, calls or
contacts. It's optional: if you deny it, everything else works with a few less details. There's no such
permission on iPhone.

### How do I get an OpenCelliD key?

In the US, on Android, the app works without one; a key gets you the latest towers.
It's free and takes about a minute:

1. In TowerScope Live, open **Settings**, then **Tower database**, and tap **Get a free key**
   (or go to [opencellid.org](https://opencellid.org/register.php)).
2. Enter your email address and tap **LOGIN WITH EMAIL** (or **Sign-up for free** if you're new).
3. Open the email titled *OpenCelliD Project magic link* and tap **click here**. That signs you in.
4. On the dashboard, open **Access Tokens** and tap the copy button next to your token. It starts with `pk.`
5. Back in TowerScope Live, paste it into the **API key** field and tap **Save key**.

OpenCelliD calls it an *access token* and the app calls it an *API key*; they're the same thing.
There's a [step-by-step guide with pictures](Getting-an-OpenCelliD-Key).

The key lets the app look up where towers are, which enables the bearing, compass arrow and exact
distance by GPS. It's stored only on your phone, and it's kept when you update the app. It works the same
way on iPhone. Each edition keeps its own settings, so if you install the Google Play and open-source
editions side by side, enter the key in each.

### Can I choose which tower my phone uses?
No. Your phone and your carrier choose the tower, and Android and iOS don't let any app pick one, with
or without a key. On Android you can make the phone choose again, though. At the bottom of **Towers**,
**Detected by phone**, there are two buttons:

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

The one exception is **Keep recording when the app is closed** in the open-source edition, which you turn on
yourself. It shows a notification the whole time and reads the radio about every 20 seconds and your
location about every 30 seconds, so it uses noticeably more battery. Tap **Stop** in the notification to end it.

### Can I get my history out of the app?
In the open-source edition, yes: **History & patterns**, then **Export as a spreadsheet (CSV)**. It opens
Android's share sheet so you can save the file or send it where you choose. The app never uploads it. The
Google Play and iPhone editions don't keep long-term history, so there's nothing to export.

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
- Check that **Location** permission is allowed, and that location is turned on in quick settings. If you
  tapped **Not now**, tap **Turn on location** on the Overview.
- Make sure you have a SIM and aren't in airplane mode.
- Some phones briefly report no cells; the app holds the last reading for 15 seconds, so a longer gap
  means the modem genuinely reports nothing. Restart the app.

### A settings button opens the wrong page
Phone makers organize Settings differently and apps can't open every page directly. The app opens the
closest available page; for example, Wi-Fi calling may open your network/connections page, where
**Wi-Fi calling** is listed.

### The unlock button says the unlock "isn't available"
The store doesn't offer the unlock for this copy of the app yet. That's expected in test builds that weren't
installed from Google Play or the App Store. If you installed from the store and see it, check your
connection and try again, then tell me.

### Installation fails
See [Installation problems](Installing-on-Android#installation-problems).

### I found a bug
Please open an [issue](https://github.com/garyleebairdjr-cmyk/towerscope-live/issues) with your phone
model, Android version, carrier, and a screenshot if you can.
