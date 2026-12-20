🌐 **English** · [Español](README.es.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Български](README.bg.md) · [Українська](README.uk.md)

# 🏍️ SmartZT, Unofficial Zontes companion app

[![Latest release](https://img.shields.io/github/v/release/drkbcn/SmartZT)](https://github.com/drkbcn/SmartZT/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/drkbcn/SmartZT/total)](https://github.com/drkbcn/SmartZT/releases)

An unofficial companion app for Zontes motorcycles, built to replace the
manufacturer's own app with something faster and more reliable. It talks to the
bike's onboard DVR over Wi-Fi and to its PKE keyless module over Bluetooth Low
Energy. It runs on Android, iPhone and iPad.

> 🚀 **Available now: [OpenLauncher](#openlauncher)**, a whole new dashboard for your Zontes, installed from this app.

| Moto | Camera | Fuel | Screen | Settings | About |
|:-:|:-:|:-:|:-:|:-:|:-:|
| <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-moto.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-camera.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-fuel.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-screen.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-settings.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-about.png" width="130"> |
| <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-moto.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-camera.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-fuel.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-screen.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-settings.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-about.png" width="130"> |

Light, dark or system theme can be chosen in **Settings › Theme**.

## What it does

- **Moto** — your bike and its connection state first, with one Connect
  button. Lock, unlock, fuel cap and seat controls show progress while a
  command is being sent, and ambient lighting is controlled through the PKE
  module, using the same AES challenge-response scheme as the original app.
- **Camera** — lists and downloads front/rear DVR videos and photos, and plays
  them back in-app.
- **Fuel** — a fill-up log with consumption stats and charts over time.
- **Screen** — the dashboard (TFT) status and ways to use it:
  - **Screen mirroring**: casts the phone's screen to the bike's dashboard
    over Wi-Fi, with adjustable frame rate and bitrate.
  - **Android Auto** (Android): runs Android Auto on the dashboard, for
    maps and music apps such as Waze or Spotify. See below.
  - **CarPlay** (iOS): projects CarPlay to the dashboard and offers a
    touch-enabled viewer on the iPhone. See below.
- **Vehicle settings** — reads and writes parameters stored on the bike's MCU
  (key method, auto-lock timeout, ESS alarm, handbrake alarm, etc.).
- **Garage** — manage more than one motorcycle and switch between them.
- **QR-based setup** — pairing and Wi-Fi credentials are provisioned by
  scanning a QR code, matching how the bike/dealer configuration works.
- **Config export/import** — back up and restore app configuration via an
  encrypted QR code.
- **Updates** — the app checks this page for new releases (at most once a day)
  and lets you download, postpone or skip a version. **Settings › About** also
  shows the release notes. Android builds never expire.

## OpenLauncher

<p align="center"><a href="https://youtu.be/_W7RLz9z7lI"><img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/openlauncher.png" width="820" alt="OpenLauncher skins"></a></p>

<p align="center">▶️ <b><a href="https://youtu.be/_W7RLz9z7lI">Watch it in action on YouTube</a></b></p>

**A whole new dashboard for your Zontes, installed from SmartZT.** OpenLauncher is a new, open-source interface for the bike's TFT dashboard, written from scratch. It shows the same live data as the factory screen (speed, revs, gear, fuel, temperatures, tyre pressures, lights and warnings, ride mode, trip), and everything on screen comes from a **skin**, so the dash can look however you like.

- **RAM only, nothing to break.** Nothing is flashed or written to the bike: switch the ignition off and on and the factory dashboard is back, exactly as it was.
- **Installed from the Screen tab** over the bike's Wi-Fi, in seconds. No dealer, no cables, no firmware update.
- **7 skins built in** (OpenLauncher, Night Line, Twin Dials, Dual View, Cockpit, Race and Break My Wallet (BMW)). Change skins on the bike itself, or upload your own from the phone.
- **Skins are plain files**: gauges, pictures, your own fonts, animations, intros and old-school demoscene effects. The guide to making your own comes with it.
- **Extras**: a lap timer driven by flashing the high beam (last lap, best lap and live delta), a 0–100 km/h timer, top speed, and a DVR camera window (still in testing).

**It keeps itself up to date.** SmartZT checks for a new OpenLauncher at most once a day, downloads it once and verifies its SHA-256 checksum before sending it to the dash; an out-of-date version is never sent when a newer one exists. The screen shows the installed version and what's new. The first time, you must read and accept a disclaimer: OpenLauncher is for testing on a closed circuit, not for public roads, and is provided as is. Binaries, skins and the full terms: [OpenLauncher_ZT](https://github.com/drkbcn/OpenLauncher_ZT).

## Android Auto

The phone acts as the car's head unit: Android Auto's picture is re-encoded to
the dashboard and touches on the dashboard are sent back to it. The sound of
navigation prompts and music keeps playing through the phone (for example to a
Bluetooth helmet).

- Android Auto must be installed, and its developer *head unit server* started
  by hand: open Android Auto's settings, tap **Version** about ten times, then
  use the ⋮ menu › **Start head unit server**. The app has a shortcut to those
  settings. Android does not let another app start it for you.
- The Android Auto screen also opens on the phone, where you can touch it to
  open apps and menus. A ✕ button takes you back to SmartZT without stopping
  the projection.
- **Try Android Auto on this phone** runs it with no bike connected.
- The picture size (800×480, 1280×720 or 1920×1080) is chosen on the Screen
  tab. Larger sizes cost more CPU and battery.
- Handlebar buttons are not supported: these bikes do not send them.

## CarPlay on iOS

On iOS 16 or later, SmartZT can project CarPlay to the dashboard over the
bike's Wi-Fi. Save the bike's QR credentials, join its Wi-Fi when prompted,
and choose **CarPlay → TFT** on the Screen tab. **CarPlay on phone** opens a
touch-enabled view of the same session; use its close button to stop the session. The share button on the CarPlay card exports diagnostics if needed.

## iOS

- **Works on iOS:** Moto, Camera, Fuel, Garage, Vehicle settings, QR setup,
  config export/import, screen mirroring and CarPlay.
- **Not available on iOS:** Android Auto, the navigation HUD and Wi-Fi Direct.
  Join the DVR's Wi-Fi in iOS Settings if prompted; SmartZT shows its name and
  password. Touch from the dashboard is not available for iOS screen
  mirroring; the CarPlay viewer on the phone supports touch.
- **Requirements:** iOS 15 or later; screen mirroring and CarPlay require iOS
  16 or later. Installation requires an Apple ID and a computer.

### Installing on iPhone or iPad (sideloading)

SmartZT is not on the App Store. You install the `.ipa` from the
[Releases](https://github.com/drkbcn/SmartZT/releases) page with your own
Apple ID, using **[Impactor](https://github.com/claration/Impactor)**, a free,
open-source sideloading tool:

1. Download `SmartZT-<version>.ipa` from the latest release.
2. Install Impactor from its
   [releases page](https://github.com/claration/Impactor/releases):
   - **Windows:** install [iTunes](https://support.apple.com/en-us/106372)
     first; Impactor uses its drivers to talk to the iPhone.
   - **macOS:** `brew install --cask impactor`, or download it.
   - **Linux:**
     [Flathub](https://flathub.org/apps/dev.khcrysalis.PlumeImpactor). It needs
     `usbmuxd`, which most distributions already include.
3. Connect the iPhone by USB, unlock it and tap **Trust** when it asks about
   the computer.
4. Open Impactor, sign in with your Apple ID, choose the SmartZT `.ipa` and
   install it.
5. On iOS 16 or later, turn on **Settings › Privacy & Security › Developer
   Mode** and restart the phone when asked.
6. If iOS says the developer is not trusted, open **Settings › General › VPN
   & Device Management**, tap your Apple ID and **Trust** it.

**If Impactor shows** `An Application Group with Identifier
'group.com.vitapps.smartzt.…' is not available`, install it again: it can
happen on the first install and the second attempt finds the group already
created.

**To update**, download the new `.ipa` and install it over the current one
the same way.

### How long the install lasts

| Option | Keeps opening for | Cost | Tried with SmartZT |
|---|---|---|---|
| Free Apple ID (Impactor) | 7 days, then refresh | Free | Yes |
| SideStore (free Apple ID) | 7 days, refreshed on the iPhone | Free | No |
| Paid Apple Developer account | 1 year | 99 USD a year | No |
| TrollStore | Never expires | Free | No (older iOS only) |

**Free Apple ID (7 days).** Apple makes the app stop opening 7 days after it
was signed. Refresh it before then, or install it again; your garage, settings
and fuel log are kept.

- Impactor can refresh it for you: turn on its refresh option when you
  install. On Windows and macOS it then refreshes in the background while the
  computer is on and the iPhone is on the same Wi-Fi; on Linux, only while the
  iPhone is plugged in.
- At most 3 sideloaded apps can be installed at once, and only 10 app IDs can
  be registered per week. SmartZT uses 2: the app and its screen broadcast
  extension.
- AltStore and Sideloadly work the same way, but have not been tried yet.

**SideStore (7 days, no computer).** [SideStore](https://sidestore.io) lives on
the iPhone and re-signs your apps there, through a local VPN on the phone itself
(LocalDevVPN). You need a computer once to install it (Impactor can do it);
after that it refreshes SmartZT every week by itself over Wi-Fi. It still uses
a free Apple ID, so the 7-day and 3-app limits stay, and SideStore itself counts
as one of the 3.

**Paid Apple Developer account (1 year).** With an
[Apple Developer Program](https://developer.apple.com/programs/) membership
(99 USD a year), sign in to Impactor with that account: the app lasts a year
(less if the membership ends sooner) and the 3-app and 10-ID limits go away.
The steps are the same.

**TrollStore (permanent, older iOS only).**
[TrollStore](https://github.com/opa334/TrollStore) uses an iOS bug to install
apps that never expire, with no Apple ID. Apple fixed the bug, so it only works
on iOS 14.0 to 16.6.1, 16.7 RC and 17.0, and never on 16.7.x or 17.0.1 and
later. Screen mirroring needs iOS 16, so for the whole app that means iOS 16.0
to 16.6.1, 16.7 RC or 17.0. Install TrollStore with the
[ios.cfw.guide](https://ios.cfw.guide/installing-trollstore) guide, then open
the SmartZT `.ipa` with it. Untested: screen mirroring needs the app and its
broadcast extension to share data, and that may not work under TrollStore.

Avoid paid "signing certificate" services: Apple revokes them often, and the app
stops opening without warning.

### Screen mirroring on iOS

1. Join the bike's Wi-Fi in the iOS Settings app (SmartZT shows its name and
   password), then come back to SmartZT.
2. On the **Screen** tab, start mirroring.
3. In the iOS screen broadcast sheet, choose **SmartZT** and tap **Start
   Broadcast**.
4. Keep the phone unlocked. While it is locked the dashboard shows a "Phone
   locked" picture. **Keep running when locked** plays inaudible audio so iOS
   keeps the mirror alive; it uses more battery.

## Before you start

BLE control (lock/unlock, seat, fuel cap, ambient light) requires a
16-character Zontes encryption key to authenticate with the PKE module. This
key is **not distributed with the app** — without it, BLE control won't work.

## Status

This is a reverse-engineered client: the BLE frames, crypto, and DVR HTTP API
were derived from the original app rather than from official documentation.
Expect some rough edges around less common vehicle/firmware combinations.

## Installing

This repository does not host the source code — only signed builds.

- **Android:** grab the latest APK from the
  [Releases](https://github.com/drkbcn/SmartZT/releases) page and install it
  over your current version; your garage, settings and fuel log are kept.
  Releases marked *Pre-release* are betas and are not offered by the in-app
  update check.
- **iPhone and iPad:** see [Installing on iPhone or iPad](#installing-on-iphone-or-ipad-sideloading).

## Supported languages

English, Spanish, Italian, Portuguese, French, German, Greek, Bulgarian and
Ukrainian. (Greek, Ukrainian and Bulgarian use the system font.)

## Acknowledgements

Thanks to **crevi666** for testing CarPlay throughout its development.

## Disclaimer

This project is not affiliated with, endorsed by, or supported by Zontes. Use
it at your own risk.
