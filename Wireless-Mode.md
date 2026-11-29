# Wireless mode

Wireless mode does for nearby Wi-Fi networks and Bluetooth devices what the rest of the app does for cell
towers. It's on Android only, in both [editions](Editions).

Tap **Wireless** at the top of any main screen to switch to it, and **Cellular** to switch back. The app opens
in whichever you used last. Distances follow **Settings, Units** (Imperial or Metric), like everywhere else.

It scans only while its screens are open. Nothing it finds is uploaded, saved or exported. See
[Privacy and permissions](Privacy-and-Permissions).

<p align="center">
  <img src="images/wireless/wifi.png" width="200" alt="Wi-Fi list">
  <img src="images/wireless/find-pick.png" width="200" alt="Find: choosing what to look for">
  <img src="images/wireless/find-start.png" width="200" alt="Find: compass and signal meter">
  <img src="images/wireless/vault.png" width="200" alt="Wi-Fi vault, locked">
</p>

*Network names and addresses are blacked out.*

## Wi-Fi

Every access point your phone hears, strongest first, with its name, address, signal, band and channel, security,
maker and estimated distance. Filter by band, and tap one for details.

- **Hidden networks** appear as "Hidden network" with their address and signal. The app doesn't try to reveal
  their names.
- **Scan limit:** Android allows about 4 scans every 2 minutes. The button shows when the next one is possible.
  Turn on **Auto** to scan when allowed.
- **The network you're connected to** has its own live reading, which the limit doesn't affect.
- Android needs precise location, and location turned on, before it will list Wi-Fi networks.

## Bluetooth

Classic and BLE devices heard in the last minute, with name, address, signal, type, maker and estimated distance.

- Android asks for **Nearby devices** the first time (location on Android 11 and older). The app never pairs or
  connects.
- Many phones and tags change their address every few minutes, so one device can show up more than once.
- Android leaves out some location beacons, because the app promises not to use Bluetooth for location.

## Find

1. Open a network or device and tap **Find it**, or pick one on the **Find** tab.
2. Tap **Start sweep**, hold the phone flat against your chest, and turn slowly in a full circle.
3. The arrow points toward the strongest signal, with how far to turn and how confident it is.
4. Walk toward it, watching **hotter** or **colder**, and sweep again after a few steps.

Wi-Fi networks you aren't connected to, and Classic Bluetooth devices, report too slowly for that. For those you
face four ways in turn and measure each.

The direction is **approximate**. It works because your body shades the phone, and indoors the strongest signal can
be a reflection off a wall. Trust hotter or colder over the arrow when they disagree.

## Wi-Fi vault

A private list of Wi-Fi names and passwords.

- **Add** a network by typing it in, or **Import QR code**: take a photo, choose a picture, or paste `WIFI:…` text.
- **Share as QR** shows a code on your screen for someone else to scan. Anyone who scans it gets the password.
- It opens with your fingerprint, face or screen lock, and locks when you leave it or after 4 minutes. Screenshots
  are blocked while it's open.
- Entries are encrypted with Android Keystore and stay on the phone: no upload, sync, backup or export.
- The app **can't read passwords Android has already saved**.
- Entries **can't be recovered** if you delete them, uninstall the app, or remove your phone's screen lock.

## How far off are the distances?

They're estimates from signal strength alone, so walls, bodies and antennas can make them wrong by a factor of two or
more. To improve them, stand one metre (3.3 ft) from a device, open it and tap **Calibrate**, or adjust
**Settings, Wi-Fi and Bluetooth distance**. See
[How the numbers are calculated](How-the-Numbers-Are-Calculated#wi-fi-and-bluetooth-distance).
