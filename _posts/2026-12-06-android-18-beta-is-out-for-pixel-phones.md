---
title: "Android 18 Beta Is Out for Pixel Phones"
date: 2026-12-06 20:57:00 +0700
categories: [Mobile]
tags: [android-18, android-beta, pixel, google, beta]
description: "Android 18 Beta 1 is live for Pixel 7 and newer. Here is what is actually new, which phones can run it, and how to install it without wiping your data."
author: marcus
image:
  path: /assets/img/posts/android-18-beta-lead.svg
  alt: "A Google Pixel phone in hand, showing the camera bar and G logo (Photo: b2c-contenthub)"
og_image: /assets/og/android-18-beta-is-out-for-pixel-phones.png
faq:
  - q: "Which Pixel phones can install Android 18 Beta 1?"
    a: "Pixel 7 and everything newer, including the Pixel Fold, Pixel Tablet, and the Pixel 11 series. The Pixel 6 series is out: it got its promised five years of OS updates and stops at Android 17."
  - q: "Will installing the beta wipe my phone?"
    a: "Not if you use the over-the-air route through the Android Beta Program, or sideload the OTA file by hand. The Android Flash Tool installs a factory image and does wipe the phone. Leaving the beta later normally wipes it too, so back up first either way."
  - q: "I am on the Android 17 QPR3 Beta. Should I install it?"
    a: "Not if you want the stable QPR3 release without wiping your phone. Skip the Android 18 update, opt out of the beta program, ignore the downgrade update it offers, and wait for stable QPR3, which Google expects in the first quarter of 2027."
  - q: "When does the stable Android 18 arrive?"
    a: "Google is targeting Platform Stability for February 2027, when the SDK and app-facing behavior are final, with the stable release expected in the second quarter of 2027."
---

Android 17 barely finished rolling out and Google already announced the first Android 18 beta. Google put Beta 1 out on December 4 for Pixel 7 and newer, about two months earlier than the Android 17 beta started this year, and from here the updates come roughly every two weeks instead of monthly.

Here is my honest read: if you were hoping for a flashy new feature to show off, this is not that beta. The headline work is invisible. It is Google going after the thing that quietly ruins phones, apps getting kicked out of memory and reloading when you switch back to them. That is a boring sentence and also the most useful thing a beta can fix. If that sounds worth a little instability to you, the install takes about ten minutes. If it does not, wait for the stable release in the second quarter of 2027 and lose nothing.

## What is actually new

Beta 1 is a memory release, and Google says so plainly. The big addition is per-process soft memory limits for background services. A lot of apps keep a background service running, syncing, playing music, tracking location, while their whole user interface sits in memory behind it doing nothing. Android 18 now puts a soft cap on how much RAM that process can hold once its screen is gone, sized by what the service does and how much RAM the phone has. Cross the cap and the system quietly evicts cold files from RAM and compresses idle data into zRAM instead of killing the app, which is the whole point of a soft limit. The payoff Google is chasing: more of your apps stay warm in memory, so switching back to one opens where you left it instead of a cold splash screen. The limits roll out gradually during the beta, so your phone may not have them on day one.

The rest of Beta 1 follows the same theme. Time-based garbage collection is now the default in the Android Runtime, and the lock-free MessageQueue from Android 17 now covers every app regardless of target SDK. Google's beta traces put numbers on it: 15% less main-thread time stuck in lock contention, 4% fewer missed frames in apps, 7.7% fewer in System UI and the launcher. Google's numbers, from its own testing, not independent benchmarks.

The one change you will actually notice is in Photo Picker. Open a HEIF or HEIC photo and a new Use supported format option converts it to JPEG on the fly. The original stays untouched, key EXIF data carries over, and the app gets a normal JPEG. There is also an inline camera tile, and desktop windowing now keeps freeform windows in place when you rotate a tablet or a phone plugged into a display.

## Will it run on yours?

The cutoff is clean: Pixel 7 and newer. Google promised five years of OS updates for the Pixel 6 series, and that promise ends at Android 17, so the Pixel 6, 6 Pro, and 6a sit this one out. Everything else is in.

| Family | Models |
| --- | --- |
| Pixel 7 | Pixel 7, Pixel 7 Pro, Pixel 7a |
| Pixel 8 | Pixel 8, Pixel 8 Pro, Pixel 8a |
| Pixel 9 | Pixel 9, Pixel 9 Pro, Pixel 9 Pro XL, Pixel 9 Pro Fold, Pixel 9a |
| Pixel 10 | Pixel 10, Pixel 10 Pro, Pixel 10 Pro XL, Pixel 10 Pro Fold, Pixel 10a |
| Pixel 11 | Pixel 11, Pixel 11 Pro, Pixel 11 Pro XL, Pixel 11 Pro Fold |
| Tablet and foldable | Pixel Tablet, Pixel Fold |

That is 22 devices in total. No Pixel? The emulator in Android Studio is your route in, and Google recommends the Stingray preview for testing against Android 18.

![A black Google Pixel 10 held in a hand, showing the camera bar and power button](/assets/img/posts/android-18-pixel-10.svg){: width="350" }
*The Pixel 10 is one of the 22 devices that can run the beta. (Photo: philipmetzger.com)*

## Before you tap anything

Back up the phone first. Beta software has bugs by definition, and the way out of this beta normally wipes the device, so a backup is the only thing standing between you and a very annoying weekend. Second, check whether you are on the Android 17 QPR3 Beta. If you are, and you would rather have the stable QPR3 release than jump to Android 18, do not install this update. Google is explicit about it: opt out at the beta page, ignore the downgrade update it offers you, and wait for stable QPR3, expected in the first quarter of 2027. Install Android 18 Beta 1 and that clean path is gone.

One more expectation to set. This is Beta 1 of an annual major release, API level 38, with planned app-breaking behavior changes baked in. Some apps will misbehave, banking apps first among them. That is what a beta is for, and why your only phone is the wrong test device. A spare Pixel is the right one.

## Install it the easy way

The over-the-air route needs no computer and keeps your data. It is the one I would pick.

1. On any browser, open [google.com/android/beta](https://www.google.com/android/beta) and sign in with the same Google account that is on your Pixel.
2. Find your Pixel under Your eligible devices and tap **Opt in**. If you are already enrolled in the beta program, the update should simply be offered to you.
3. On the phone, go to **Settings > System > Software updates > System update** and tap **Check for update**.
4. When Android 18 Beta 1 appears, tap **Download and install**, then restart when it asks.

The update can take a little while to show up after you enroll, so give it time before assuming something broke. Keep the phone charged and on Wi-Fi while it installs. Later beta builds then arrive automatically every couple of weeks until you unenroll.

![The Android Beta Program page with the Opt in button next to a Pixel](/assets/img/posts/android-18-beta-program.svg){: width="350" }
*Enroll at google.com/android/beta, then the update arrives over the air. (Illustration: loop and stack)*

## The other two ways in

If the OTA has not shown up and you do not want to wait, Google publishes the files for a manual install. The Android Flash Tool at flash.android.com installs the beta from your browser over USB, but it flashes a factory image, which wipes the phone. Only go this way if you have a backup and you mean it.

The middle path is sideloading the OTA file by hand: download Beta 1 from Google's Full OTA Image page, boot into recovery, pick ADB sideload, and run the command from a computer with the platform tools installed. This keeps your data, but it is the developer route, so follow Google's instructions closely. Whichever manual route you pick, turn on OEM unlocking in Developer options first. It is your recovery hatch if something goes wrong, and you cannot enable it after the phone refuses to boot.

![A Pixel phone in Settings showing the Android 18 Beta 1 system update](/assets/img/posts/android-18-system-update.svg){: width="350" }
*Once enrolled, the beta shows up as a normal system update. (Illustration: loop and stack)*

## How to leave

Opt out at the same beta page, and the phone gets offered a downgrade back to stable. That downgrade wipes your data, which is why the backup matters even if the beta runs perfectly. The one exception is the QPR3 path above: if you never installed Android 18 in the first place, opting out and ignoring the downgrade update lets you ride out to stable QPR3 with your data intact.

## My take

I like this beta more than most first betas, and not because of anything in it. Shipping in December, two months early, on a biweekly cadence, tells me Google wants feedback while there is still time to act on it before Platform Stability in February. The memory work is the right priority too. Nobody asked for another settings page, but everybody has watched an app reload and lost their place.

Would I install it? On a spare Pixel, yes, today. The OTA route is painless, the worst case is a wipe I can recover from, and the biweekly drops mean a bad build does not linger. On my only phone, no. Beta 1 is early, a few apps will break, and the visible payoff for a regular user right now is basically a faster photo conversion. Stable lands in the second quarter of 2027. Your apps will still be there, warm in memory, when it arrives.

## Frequently asked questions

**Which Pixel phones can install Android 18 Beta 1?**

Pixel 7 and everything newer, including the Pixel Fold, Pixel Tablet, and the Pixel 11 series. The Pixel 6 series is out: it got its promised five years of OS updates and stops at Android 17.

**Will installing the beta wipe my phone?**

Not if you use the over-the-air route through the Android Beta Program, or sideload the OTA file by hand. The Android Flash Tool installs a factory image and does wipe the phone. Leaving the beta later normally wipes it too, so back up first either way.

**I am on the Android 17 QPR3 Beta. Should I install it?**

Not if you want the stable QPR3 release without wiping your phone. Skip the Android 18 update, opt out of the beta program, ignore the downgrade update it offers, and wait for stable QPR3, which Google expects in the first quarter of 2027.

**When does the stable Android 18 arrive?**

Google is targeting Platform Stability for February 2027, when the SDK and app-facing behavior are final, with the stable release expected in the second quarter of 2027.
