---
title: "Lawnchair 16 Finally Fits Foldables"
date: 2026-12-25 19:38:04 +0700
categories: [Mobile]
tags:
  - lawnchair
  - android-launcher
  - foldables
  - tablets
  - material-3-expressive
description: "Lawnchair 16 Beta 1 adapts to foldables and tablets instead of stretching a phone layout, adds a multi-row dock and 20+ icon shapes, and loses Google Discover."
author: marcus
image:
  path: /assets/img/posts/lawnchair-16-foldable-lead.svg
  alt: "Lawnchair 16 on an unfolded foldable, icons at their proper size above a six-icon dock and search bar (Image: Lawnchair team)"
og_image: /assets/og/lawnchair-16-finally-fits-foldables.png
faq:
  - q: "What is new in Lawnchair 16?"
    a: "Beta 1, released on 23 December, adds adaptive layouts for tablets and foldables, Material 3 Expressive styling with Google Sans Flex, background blur on supported devices running Android 12 or later, a dock with extra rows and pages, more than 20 icon shapes, app suggestions without root, and the return of icon swipe gestures and folder cover mode."
  - q: "How do I install Lawnchair 16 Beta 1?"
    a: "The beta is available now as a sideload from the Lawnchair team's GitHub releases page. The 23 December announcement coverage said a Play Store release was a few days away. It is a beta, so back up your current launcher layout before you switch."
  - q: "Does Lawnchair 16 work on tablets and foldables?"
    a: "Yes, that is the headline change. Lawnchair 16 adapts its layout to normal phones, small and large phones, tablets and foldables instead of stretching a phone layout and cropping icons. At a Glance misalignment on tablets is also mostly fixed."
  - q: "Why is Google Discover missing in Lawnchair 16?"
    a: "A recent Google app update broke Discover integration in third-party launchers, including Lawnchair's Lawnfeed. The team says downgrading the Google app is the only known workaround, Google has not publicly clarified its intentions, and there is no date for a fix."
---

If you own a foldable and hate your manufacturer's home screen, your options have been grim. Keep the stock launcher, or install a Pixel-style one and watch it stretch a phone layout across your inner display, cropping icons like it is embarrassed by the extra space. [Lawnchair 16 Beta 1](https://lawnchair.app/blog/lawnchair-16/), released on 23 December, finally fixes that. It is the most convincing reason in years to put a third-party launcher on a big-screen Android device, with one large asterisk: Google Discover is gone, and Google is the one who took it.

I will get to the asterisk. First, the good part, because there is a lot of it.

## Big screens stop being an afterthought

Lawnchair now adapts its layout to the device it is running on, whether that is a small phone, a large phone, a tablet, a foldable, or something in between. No stretched grids, no cropped icons. The team's own screenshots show a six-icon dock and properly proportioned icons on an unfolded display, and a tablet layout where the search bar and dock share the bottom row instead of fighting over it.

![Lawnchair 16 on a tablet, search bar and dock sharing the bottom row with icons at their proper size](/assets/img/posts/lawnchair-16-tablet.svg)
*The tablet layout in Lawnchair 16. The dock and search bar sit side by side instead of one pushing the other off screen. (Image: Lawnchair team)*

At a Glance, Lawnchair's take on the Pixel widget, also stops sitting crooked on tablets, which the team says was especially noticeable with Smartspacer. It gains a flashlight status indicator and onboarding tips, though the team is upfront that this is the last release adding At a Glance features. If you want more, they point you at Smartspacer. I respect a project that tells you where its own feature ends.

Under the hood, this release is a rebase. Lawnchair 16 is built on Launcher3 from Android 16, and getting there meant abandoning years of accumulated changes and reintroducing them file by file over several months. The team skipped Android 13's iconloaderlib overhaul in versions 14 and 15, which left the icon system inconsistent. Starting fresh is why this beta feels like a relaunch rather than a point update, and also why you should treat it as a beta. More on that below.

## The Pixel look, with more knobs than Pixel gives you

Material 3 Expressive now runs through the home screen, app drawer, folders, dialogs and settings, with Google Sans Flex as the default font. Background blur is back too, behind the app drawer, folders and drag operations, provided your device supports it and runs Android 12 or later. On weaker hardware it simply will not appear, which is the right way to fail.

![Lawnchair 16 search results floating over a blurred wallpaper background](/assets/img/posts/lawnchair-16-blur-search.svg){: width="350" }
*Search over blurred wallpaper. Blur needs Android 12 or later and hardware that can keep up. (Image: Lawnchair team)*

Where Lawnchair pulls ahead of the launcher it imitates is customization. The dock can take an extra row, span multiple pages, and adjust its padding, background color and grid with a live preview. Icon shapes pass 20, against the five Google offers on Pixel, and folders can use a different shape from your apps.

![Lawnchair 16 icon shape settings, listing shapes from Very sunny and Complex clover to Heart and Meow](/assets/img/posts/lawnchair-16-icon-shapes.svg){: width="350" }
*Part of the icon shape list. Yes, Meow is a real option. No, I will not be using it. (Image: Lawnchair team)*

Themed icons are also separated from icon pack settings and reworked to be simpler, with options like restyling every icon to match your device colors. Haptic feedback shows up in more places, from gestures to sliders, and if your vibration motor turns it into a buzzsaw you can dial it down in Experimental features.

![Lawnchair 16 home screen with two rows of dock icons above the search bar](/assets/img/posts/lawnchair-16-dock.svg){: width="350" }
*The two-row dock. Eight apps within thumb reach, or use dock pages if two rows feels like a lot. (Image: Lawnchair team)*

## Old favorites return, and suggestions lose the root requirement

Two Lawnchair Legacy features are back properly. Icon swipe gestures let you assign actions to four swipe directions on any app icon, on top of the normal tap, so one icon can do five things. Long-press the icon, tap Customize, pick your actions. Cover mode returns with it: a folder wears the icon of its first app, tap opens that app, swipe up opens the folder. If you have ever hidden a folder of banking apps behind your bank's icon, you already know why people missed this.

App suggestions now work without root. They sit at the top of the app drawer based on your usage patterns, can optionally replace your dock, and get more accurate if you grant usage access. The team jokes that this is less intelligent than an AI prediction system but considerably more predictable. Fair. I would rather have suggestions I can reason about than a black box rearranging my home screen.

The rest is quality-of-life work that adds up. App drawer folders load significantly faster when creating, editing and reordering. Search is reworked for speed and consistency, and dock search providers now include Cromite, Vivaldi and Waterfox. Two-finger swipe gestures and the Actions system are in, including system actions like opening Quick Settings or Recents. Work profile users get a fixed crash when customizing work app icons, plus the return of profile badges. Rooted users get experimental QuickSwitch support on Android 15 and 16, with the usual warning that results vary by device and ROM.

Compatibility is broad on paper, from a budget Xiaomi on Android 8 and MIUI to a Pixel 11 Pro on Android 17. The team is honest that it has not tested everything, and this is volunteer work with no promised timelines. Back up your current layout before installing. That is not boilerplate here, it is the difference between a fun evening and rebuilding your home screen from memory.

## The asterisk: Discover is broken, and it is not Lawnchair's fault

Here is the part that will stop some of you cold. A recent Google app update broke Google Discover integration in third-party launchers, including Lawnchair's Lawnfeed. The [GitHub release notes](https://github.com/LawnchairLauncher/lawnchair/releases/tag/v16.0.0-beta1.0) put it plainly: downgrading the Google app is currently the only known workaround. The team believes the change may have been intentional, Google has not publicly clarified, and nobody is offering a date for a fix.

That stings because Discover was half the Pixel illusion. Lawnchair gave you the Pixel home screen on a Galaxy Z Fold or a tablet, feed included. Now it gives you the home screen and a dead swipe. My take: if you live in Discover, wait. If you never swipe left, or you were already annoyed at Google deciding what your home screen shows you, this changes very little, and everything else in this release is a straight upgrade.

## Should you install it?

Beta 1 is on GitHub now for sideloading, with the Play Store release described as a few days away in the 23 December coverage. If you run a foldable or tablet and have been tolerating a stock launcher you dislike, this is the release you were waiting for, and I would try it this weekend with a backup in hand. If you are on a regular phone and happy with Lawnchair 15, the redesign and dock are tempting but the beta label is real. Wait for the Play Store build, let other people find the crashes, and keep your Discover feed a little longer.

Nine years in, through hiatuses and rewrites, Lawnchair is still the launcher that makes Android feel like yours. Version 16 just finally lets it fit the phone you actually bought.

## Frequently asked questions

**What is new in Lawnchair 16?**

Beta 1, released on 23 December, adds adaptive layouts for tablets and foldables, Material 3 Expressive styling with Google Sans Flex, background blur on supported devices running Android 12 or later, a dock with extra rows and pages, more than 20 icon shapes, app suggestions without root, and the return of icon swipe gestures and folder cover mode.

**How do I install Lawnchair 16 Beta 1?**

The beta is available now as a sideload from the Lawnchair team's GitHub releases page. The 23 December announcement coverage said a Play Store release was a few days away. It is a beta, so back up your current launcher layout before you switch.

**Does Lawnchair 16 work on tablets and foldables?**

Yes, that is the headline change. Lawnchair 16 adapts its layout to normal phones, small and large phones, tablets and foldables instead of stretching a phone layout and cropping icons. At a Glance misalignment on tablets is also mostly fixed.

**Why is Google Discover missing in Lawnchair 16?**

A recent Google app update broke Discover integration in third-party launchers, including Lawnchair's Lawnfeed. The team says downgrading the Google app is the only known workaround, Google has not publicly clarified its intentions, and there is no date for a fix.
