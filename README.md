# MinLauncher — Full / Community Build

A minimalist, focus-first Android launcher that helps you break the doom-scroll
loop. This repository hosts the **free community build** of MinLauncher for
direct download (sideloading).

> **Downloads:** grab the latest signed APK from the
> [**Releases**](https://github.com/RahulIPEM/MinLauncher-Full/releases) page.

This is a **binary distribution repository** — it contains release downloads and
documentation only. The app's source code is maintained separately.

---

## What is the "Full / Community" build?

MinLauncher ships in two editions:

| | Play Store build | **Full / Community build (this repo)** |
|---|---|---|
| Price | Paid Pro (in-app purchase) | **Free — all Pro features unlocked** |
| Reels/Shorts detection | App-level (no Accessibility Service) | **Precision engine** (per-reel counting + milestone haptics) |
| Ads | None | One unobtrusive native ad in the app drawer |
| Distribution | Google Play | Sideload (this repo) |
| App ID | `com.thecybertools.minlauncher` | `com.thecybertools.minlauncher.full` |

Because the two use **different application IDs, both can be installed side by
side** on the same device.

---

## Features

- **Minimalist home** — a clean, distraction-free launcher.
- **Reels/Shorts focus HUD** — a gentle on-screen heads-up display that surfaces
  how long you've been scrolling short-form video, with milestone haptics to
  nudge you out of the loop.
- **Precision tracking engine** — accurate per-reel counting on supported apps
  (YouTube Shorts, Instagram, Facebook), powered by an Accessibility Service.
- **Speed bumps** — add an intentional pause before opening distracting apps.
- **Focus / Zen lock** — a focus mode that doesn't get in the way of your alarms.
- **Dopamine analytics** — see your short-form usage trends over time.
- **Digest scheduling** — batch your notifications into scheduled digests.
- **All Pro features included, free** in this community build.

---

## Requirements

- **Android 10 (API 29) or newer.**
- Permission to install from unknown sources (see below).
- Optional: Accessibility access, for the precision Reels/Shorts engine.

---

## Installing

1. Download the latest `MinLauncher-x.y.z-full.apk` from
   [**Releases**](https://github.com/RahulIPEM/MinLauncher-Full/releases).
2. On your phone, allow installing apps from your browser / file manager
   (**Settings → Apps → Special access → Install unknown apps**).
3. Open the downloaded APK and tap **Install**.
4. Optionally set MinLauncher as your default launcher
   (**Settings → Apps → Default apps → Home app**).

The APK is signed with a stable release key, so in-place updates from this repo
will install over previous community builds without uninstalling.

---

## Permissions this build uses, and why

- **Internet / network state** — to request the single in-app ad. (The Play
  Store build requests no internet access.)
- **Accessibility service** — *optional*, enables the precision Reels/Shorts
  engine (reads the active short-video surface to count reels). You choose
  whether to turn it on; the app works without it using app-level detection.
- **Usage access** — to detect which app is in the foreground for the focus HUD.
- **Notification listener** — for notification digests.
- **Display over other apps** — to draw the focus HUD.

MinLauncher does not sell your data. The precision engine runs entirely
on-device.

---

## About ads

The community build is supported by **exactly one** native ad card, shown only
inside the app drawer (the searchable app list). There are **no ads** on the
home screen, lock screen, or the focus HUD. The slot collapses cleanly when
offline or unfilled.

---

## Support & issues

Found a bug or have a feature request? Open an
[issue](https://github.com/RahulIPEM/MinLauncher-Full/issues).
