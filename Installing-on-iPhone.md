# Installing on iPhone

TowerScope Live for iPhone is being prepared for the App Store. Until it's listed, there are two ways to get
it: join the test through Apple's **TestFlight** app (the easy way), or build it yourself on a Mac.

> **Requirements:** an iPhone running iOS 16 or newer, and an Apple Account.
>
> **Before you start:** iPhones don't let any app see which tower the phone is connected to, or read signal
> strength. On iPhone, TowerScope shows the towers recorded near you, the distance and direction to the
> nearest one, your network type, and a full speed test. See [iPhone](iPhone) for why.

## Option 1: TestFlight (recommended)

TestFlight is Apple's own app for trying apps before they're in the App Store. It's free and safe.

### 1. Get an invite

Ask me to add you (see [Testers](Testers)). I'll send either:

- an **email invite** to the address of your Apple Account, or
- a **public link**: [TESTFLIGHT PUBLIC LINK]

If you're one of the first outside testers, your invite may take a day or two to work, while Apple does a
short review of the first test build.

### 2. Install TestFlight

Open the invite on your iPhone. If you don't have TestFlight yet, it takes you to the App Store to install
it. You can also search the App Store for **TestFlight** (by Apple).

### 3. Accept and install TowerScope Live

- **From an email invite:** tap **View in TestFlight**, then **Accept**, then **Install**.
- **From a public link:** tap the link, then **Accept**, then **Install**.

TowerScope Live appears on your home screen like any other app. Test apps have a small orange dot next
to their name.

### 4. First start

1. **The free trial.** The app first explains the 7-day trial: what it includes, that the app stops working
   when it ends until you unlock it, and the one-time price. Tap **Start my free 7-day trial**. Apple shows
   a confirmation for a free item. In TestFlight, nothing is ever charged, the unlock included.
2. **Location.** A **Before we start** card explains what the app does with your location. Tap
   **Continue**, then choose **Allow While Using App**. (If you'd rather not yet, tap **Not now**. The speed
   test still works.)
3. **A tower database key (recommended).** On iPhone, the app can only show towers with a free OpenCelliD
   key. It takes about a minute: see [Getting an OpenCelliD key](Getting-an-OpenCelliD-Key). The steps are
   the same as on Android.

### Updating

When there's a new test build, TestFlight sends a notification. Open TestFlight and tap **Update**, or turn
on **Automatic Updates** for TowerScope Live on its TestFlight page. Each test build works for 90 days;
there will normally be a newer one well before then.

### Sending feedback

Take a screenshot while you're in TowerScope Live, then tap **Share Beta Feedback** in the screenshot
preview. Or open TestFlight, choose TowerScope Live, and tap **Send Beta Feedback**. You can also open a
[GitHub issue](https://github.com/garyleebairdjr-cmyk/towerscope-live/issues).

### Leaving the test

Open TestFlight, choose TowerScope Live, and tap **Stop Testing**. Then delete the app if you want to:
press and hold its icon, then tap **Remove App**, then **Delete App**.

## Option 2: The App Store (coming later)

Once TowerScope Live is listed, this section will have the App Store link. It will be free to download,
with the same 7-day trial and then a one-time $1.99 unlock. Not a subscription.

[APP STORE LINK]

## Option 3: Build it yourself (advanced)

This is for people who have a Mac and are comfortable with a little Terminal. Apple lets anyone with a free
Apple Account put their own builds on their own iPhone. The catches: a free-account build stops opening
after **7 days** until you build it again, and a self-built copy can't buy the unlock from the App Store, so
it's best for trying the app or working on it.

### What you need

- A Mac that runs **Xcode 26** (free from the Mac App Store)
- [Homebrew](https://brew.sh)
- Your iPhone and its cable

### 1. Install the tools

In Terminal:

```bash
brew install xcodegen openjdk@21
sudo ln -sfn "$(brew --prefix)/opt/openjdk@21/libexec/openjdk.jdk" /Library/Java/JavaVirtualMachines/openjdk-21.jdk
git clone https://github.com/garyleebairdjr-cmyk/towerscope-live.git
cd towerscope-live/iosApp
```

The shared app code is Kotlin, built by Gradle, which needs Java. The `sudo ln` line makes Homebrew's Java
visible to Xcode; it asks for your Mac password.

### 2. Sign in to Xcode

Open Xcode, then **Xcode**, **Settings**, **Accounts**, and add your Apple Account. It creates a free
"Personal Team". Note the team's ID (ten letters and numbers).

### 3. Set your team and a bundle ID of your own

Create a file called `Signing.local.xcconfig` in the `iosApp` folder with these two lines, using your team
ID and a name of your own:

```bash
printf 'DEVELOPMENT_TEAM = YOURTEAMID\nPRODUCT_BUNDLE_IDENTIFIER = io.towerscope.live.yourname\n' > Signing.local.xcconfig
```

The bundle ID needs to be your own, because `io.towerscope.live` belongs to the official app. This file is
private to your Mac and never goes into git.

### 4. Build and run

```bash
xcodegen
open TowerScope.xcodeproj
```

Plug in your iPhone, unlock it, and choose it at the top of the Xcode window. Press **Run** (the play
button). The first build takes several minutes, because it also builds the shared Kotlin code.

### 5. Let your iPhone run it (first time only)

- **Developer Mode:** iOS asks you to turn it on. Go to **Settings**, **Privacy & Security**, **Developer
  Mode**, turn it on and restart when asked.
- **Trust the developer:** if the app won't open, go to **Settings**, **General**, **VPN & Device
  Management**, tap your Apple Account under *Developer App*, then **Trust**.

When you run it from Xcode, the trial and unlock use the test store built into the project, so you can try
them without paying anything.

### Staying up to date

Pull the latest code (`git pull` in the `towerscope-live` folder), run `xcodegen` again, and press **Run**.
Do the same every 7 days with a free account. A paid Apple Developer account removes the 7-day limit.

## Problems

| Problem | What to try |
|---|---|
| **The TestFlight link says the beta is full or not accepting testers** | Tell me; I'll send an email invite instead. |
| **"Unable to install" in TestFlight** | Check you're on iOS 16 or newer and have free space, then try again. |
| **The trial screen says the trial item isn't available** | The app falls back to a trial kept on the iPhone. Check your connection and tap **Retry**. |
| **No towers show up** | Add an [OpenCelliD key](Getting-an-OpenCelliD-Key), and check that location is allowed in **Settings**, **TowerScope**, **Location**. |
| **Xcode: "No account for team" or signing errors** | Check `DEVELOPMENT_TEAM` and the bundle ID in `Signing.local.xcconfig` (step 3). |
| **A self-built app stopped opening** | The free 7-day signing ran out. Build and run it again from Xcode. |
