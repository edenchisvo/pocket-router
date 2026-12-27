# Pocket Router

Turn a spare Android phone into a Wi-Fi router you can actually manage. No root needed.

Made by Eden Chisvo. This is an early version: it has been tested on one phone model so far (itel S665L, Android 12), so expect rough edges on others.

**[Download the latest version](https://github.com/edenchisvo/pocket-router/releases/latest)**

## What it does
- Turns the hotspot on and off, and brings it back after a restart
- Shows who is connected, and lets you name, block or approve devices
- Guest access that ends by itself, bedtimes, and daily time limits for each device
- Tracks your data bundle, with daily and monthly limits and warnings
- Pauses when the battery is low or the phone is hot
- Turns on by itself when plugged in or when your car connects
- An admin page you can open from any device on the hotspot, protected by a password

Some features depend on the phone. Blocking devices, for example, needs support from its Wi-Fi chip, and the app tells you if it is missing.

## Which one to download
Both do the same things. If you are not sure, choose the standard edition.

| | Standard edition | Shizuku edition |
|---|---|---|
| File | `PocketRouter-0.1.0.apk` | `PocketRouter-0.1.0-shizuku.apk` |
| Needs another app | No | Yes, [Shizuku](https://shizuku.rikka.app/) |
| Setup | Three guided steps and a 6-digit code | Start Shizuku, then allow Pocket Router |
| After a phone restart | Reconnects by itself on a Wi-Fi network it knows | Shizuku usually has to be started again |

You can switch later by installing one over the other. Your settings are kept.

## Install
You need Android 11 or newer.
1. Download the file on the phone and open it. Android will ask you to allow installs from your browser.
2. Open Pocket Router and follow the steps on the screen. The phone has to be on Wi-Fi during setup. Another phone's hotspot will do.
3. In Settings > Phone protection, tap **Let it run without battery limits**. If you also see **Allow auto-start** there, tap that too and turn Pocket Router on.

## Good to know
- **The standard edition leaves three Android settings on:** Developer options, USB debugging and "Disable adb authorization timeout". It cannot keep working without them. They also mean that computers you have approved for debugging stay approved. Some banking apps refuse to run while Developer options or USB debugging is on. Turning Developer options off undoes this, and stops Pocket Router.
- **After a restart, the phone has to join a Wi-Fi network for a moment** before Pocket Router can turn the hotspot on again.
- **Your network's rules still apply.** Some mobile plans limit or charge for hotspot use.

## Privacy
There are no accounts, adverts or tracking, and your settings stay on the phone. Once a day the app downloads one small file from this page to see if there is a new version. You can turn that off in About.

Reading and sending texts from the admin page is off unless you turn it on. While it is on, anyone with the admin password can read the phone's texts, including bank codes.

## Problems
Open an issue here with your phone's model, its Android version and what happened. Please leave out passwords and phone numbers, because issues are public.

Copyright 2026 Eden Chisvo. All rights reserved. The app includes open-source parts, whose licences are listed under About.
