---
title: "Give Your Pixel Samsung-Style Automations"
date: 2026-12-07 15:15:00 +0700
categories: [Mobile]
tags: [pixel, moodyroutine, android, automation, samsung, f-droid]
description: "MoodyRoutine brings Samsung-style Modes and Routines to Pixel phones, free and open source. Here is how to install it from F-Droid, build your first routine, and where it still falls short."
author: marcus
image:
  path: /assets/img/posts/pixel-moodyroutine-lead.svg
  alt: "A Google Pixel 8 held in a hand, showing the camera bar and G logo (Photo: b2c-contenthub)"
og_image: /assets/og/give-your-pixel-samsung-style-automations.png
faq:
  - q: "Is MoodyRoutine on the Google Play Store?"
    a: "No. You install it from F-Droid or from its GitHub repository. It runs on any phone with Android 8.0 or newer, not just Pixels."
  - q: "Does MoodyRoutine cost anything or collect data?"
    a: "No to both. It is free and open source under GPL-3.0, with no trackers, ads, or analytics, and it works fully offline with no account or registration."
  - q: "Can it fully replace Samsung Modes and Routines?"
    a: "Not quite. It has no NFC triggers, no mobile network state triggers, and no smartwatch control. For the common setups, schedules, locations, Bluetooth, and headphones, it covers the ground well."
  - q: "What does Pixel Rules do by comparison?"
    a: "Very little. Rules only changes your ringer based on a Wi-Fi network or a location. MoodyRoutine adds more than 40 triggers and actions, proper modes, and a revert option that puts your settings back when a routine ends."
---

Samsung owners have had Modes and Routines for years, and it is the one Galaxy feature I hear Pixel owners envy out loud. Google's answer on Pixel is called Rules, and Rules changes your ringer when you join a Wi-Fi network. That is the whole trick. MoodyRoutine is the app that finally closes the gap: a free, open-source take on Samsung's automation tool that runs on any phone with Android 8.0 or newer, Pixels included.

My verdict up front: if you own a Pixel and you have ever wished your phone would just handle the boring stuff by itself, install this before you pay for anything else. The honest catch is that MoodyRoutine is a regular app, not part of the system, so it cannot do everything Samsung's version does. What it can do covers the automations most people actually build, and it does them without charging a cent or sending your data anywhere.

## What you actually get

Open the app and the first screen is Modes, which will look familiar to anyone who has used a Galaxy. Five modes come preloaded: Sleep, Driving, Exercise, Relax, and Work. Each one is a bundle of settings that switches on when its conditions are met, and you can edit every one of them or build your own with a custom name, color, and one of more than 30 icons.

![The MoodyRoutine Modes screen on a Pixel, with Sleep, Driving, Exercise, Relax and Work toggles](/assets/img/posts/pixel-moodyroutine-modes.svg){: width="350" }
*The five preloaded modes. Each one is editable, and you can add your own. (Photo: Android Authority)*

The second screen is Routines, the classic if-this-then-that builder. Between the two screens you get more than 40 triggers and actions to combine: time schedules, battery and charging levels, Wi-Fi connections down to a specific network name, Bluetooth devices, apps opening or closing, headphones connecting, and location geofences built on OpenStreetMap. Actions cover ringer modes, volume sliders, Do Not Disturb, brightness, dark mode, auto-rotate, wallpapers, launching apps, locking the screen, and turning on the flashlight, among others.

Two details make it feel finished rather than like a weekend project. First, every mode and routine has a revert option that snapshots your volume, ringer, and display settings before it runs and puts them back when it ends. Second, there is a Stay Focused app blocker built in: while a mode is active it can restrict apps you pick, with the choice to close the app, snooze the block for five minutes, or switch the mode off.

## Install it from F-Droid

MoodyRoutine is not on the Google Play Store. You get it from [F-Droid](https://f-droid.org/en/packages/com.ndev.moodyroutine/) or from its GitHub repository, and F-Droid is the easier route for most people.

1. Install the F-Droid app on your phone, or F-Droid Basic if you prefer the lighter client.
2. Open F-Droid, search for "MoodyRoutine", and tap **Install**.
3. Open the app and grant the permissions it asks for. You can skip any you do not need, but each one unlocks something: notifications keep the automation service alive in the background, location powers geofences, Do Not Disturb access lets modes silence the phone, and modify system settings covers brightness, volume, and rotation.
4. The one permission I would not skip is unrestricted battery use. Android's battery optimization will happily put an automation app to sleep, and a routine that never fires because the system dozed it is worse than no routine at all.

Updates arrive the same way: open F-Droid, go to My apps, and tap Update when a new version appears. It runs on every Pixel still getting updates, including the [Android 18 beta](/posts/android-18-beta-is-out-for-pixel-phones/), and on any other Android phone back to version 8.0.

## Build your first routine

Modes and routines work the same way, so one example covers both: Sleep, the mode most people set up first.

1. Open the **Routines** tab and tap the plus button.
2. Tap the **If** box and pick your triggers. A routine can have more than one, and you choose whether all of them or any one of them has to be true.
3. Tap the **Then** box and pick your actions.
4. Turn on **Revert actions** under "When routine ends" so your settings go back to normal in the morning.
5. Give the routine a name and tap **Save**.

![Creating a routine in MoodyRoutine, with If and Then boxes and a Revert actions toggle](/assets/img/posts/pixel-moodyroutine-add-routine.svg){: width="350" }
*The routine builder is one screen: a trigger, an action, and a revert toggle. (Photo: Android Authority)*

For the Sleep mode itself, [Android Authority's Andy Walker](https://mobile.androidauthority.com/get-samsung-modes-and-routines-on-pixel-moodyroutine-3736454/) runs a version I like: it fires at 8:30 PM, but only while the phone is charging, so it never kicks in on a night he is still out. It turns on Do Not Disturb and dark mode and drops brightness to zero. The charging condition is the clever part. A plain time trigger fires whether you are in bed or halfway through a movie; pairing it with charging means the mode only starts when the phone is on the nightstand.

![The Sleep mode in MoodyRoutine, triggered at 8:30 PM while charging](/assets/img/posts/pixel-moodyroutine-sleep.svg){: width="350" }
*Sleep, set to fire at 8:30 PM while charging, with Do Not Disturb, dark mode, and brightness at zero. (Photo: Android Authority)*

Once you have the shape of it, the same pattern covers the rest of your day. A Driving mode tied to your car's Bluetooth can raise media volume and open navigation, and a simple schedule can flip dark mode off in the morning and back on at night. One neat trick from How-To Geek's Android Auto guide: tie a Driving mode to your car's head unit and have it change the wallpaper when you get in, then revert it when you get out.

## Where it stops short

I said there was a catch, so here it is in full. Because MoodyRoutine is a third-party app and not part of the system, a few Samsung tricks stay out of reach. There are no NFC triggers yet, so you cannot tap your phone on a tag by the front door and fire off a chain of actions. There are no mobile network triggers either, so a routine cannot switch 5G on when you leave the house. And if you use Modes and Routines to control a Galaxy Watch, expect nothing like that here.

None of that bothers me much, because the gap between this and Pixel Rules is enormous and the price is zero. But if you are coming from a Galaxy and your whole setup runs on NFC tags, you will feel the missing pieces on day one. This is also a young project, so the honest read is that some of those gaps may close and some may not. Judge it on what it does today.

## My take

Here is how it stacks up. Tasker is far more powerful and far harder to learn, and its best features are not free. MacroDroid is simple and powerful but not free. Automate is powerful and free but not simple. MoodyRoutine is the rare one that is [simple, powerful, and free](https://www.howtogeek.com/moodyroutine-brings-samsungs-modes-and-routines-to-pixel-and-its-free/), with the trade-off that it only does automation and nothing else. For a lot of people that focus is the point.

Install it if you own a Pixel, or any Android phone, and you want the routine stuff handled without learning a scripting tool or paying a subscription. Skip it if you already live in Tasker, and skip it if you own a Galaxy, since you already have the real thing built in.

What I keep coming back to is how strange it is that Google never built this. Pixel owners got a ringer toggle and a shrug, while Samsung owners got a whole automation system. A free app from F-Droid should not be the thing that fixes that, but right now it is, and I would start here before spending money anywhere else.

## Frequently asked questions

**Is MoodyRoutine on the Google Play Store?**

No. You install it from F-Droid or from its GitHub repository. It runs on any phone with Android 8.0 or newer, not just Pixels.

**Does MoodyRoutine cost anything or collect data?**

No to both. It is free and open source under GPL-3.0, with no trackers, ads, or analytics, and it works fully offline with no account or registration.

**Can it fully replace Samsung Modes and Routines?**

Not quite. It has no NFC triggers, no mobile network state triggers, and no smartwatch control. For the common setups, schedules, locations, Bluetooth, and headphones, it covers the ground well.

**What does Pixel Rules do by comparison?**

Very little. Rules only changes your ringer based on a Wi-Fi network or a location. MoodyRoutine adds more than 40 triggers and actions, proper modes, and a revert option that puts your settings back when a routine ends.
