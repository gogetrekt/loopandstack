---
title: "Googlebooks Just Got a Real Linux App Store"
date: 2026-12-19 13:25:00 +0700
categories: [Linux]
tags: [googlebooks, linux, debian, apps-lab, google]
description: "Apps Lab puts 116 desktop Linux apps one click away on Googlebooks, with automatic Debian 13 setup and GPU acceleration. The catch list is short but real. Here is who should turn it on."
author: jonas
image:
  path: /assets/img/posts/googlebooks-appslab-lead.svg
  alt: "The Apps Lab catalog on a Googlebook, installing GIMP from Debian 13. Image: The Verge"
og_image: /assets/og/googlebooks-just-got-a-real-linux-app-store.png
faq:
  - q: "How many Linux apps does Apps Lab have?"
    a: "Android Authority counted 116 apps in the catalog at launch; Google says over 100. The exact list differs by model, because apps that do not match your chip architecture do not appear. Intel Googlebooks see x86_64 builds, Snapdragon models see ARM64 builds, and a few entries, like Android Studio, are x86 only."
  - q: "Does Apps Lab replace the Linux Terminal on Googlebooks?"
    a: "No, and Google says so explicitly. Apps Lab runs Linux apps directly on the device with Android sandboxing and per-app process isolation, but no full VM kernel, so Docker and KVM do not work in it. The Terminal app runs inside a hardware-backed AVF virtual machine and stays the right home for Docker, containers, and heavy command-line work."
  - q: "What happens if I turn Apps Lab off?"
    a: "It uninstalls Apps Lab along with your installed Linux apps and their local files. Before you flip that toggle, use the built-in Backup and restore tool, which exports your Linux home folder and app list as a .tar.gz archive you can bring back later."
  - q: "What do I need to try Apps Lab?"
    a: "A Googlebook on the December Googlebook OS update, build CL3B.260622.301.R2, and no managed or supervised account signed in anywhere on the device, even as a secondary account. Setup takes about five to ten minutes with a one-time download of roughly 230 MB, and there is no sign-up."
---

Two months ago, [Android Authority tried to run GIMP on a Googlebook](https://mobile.androidauthority.com/googlebooks-apps-lab-linux-3747898/) and found that even opening the app was an undertaking: install it from the Linux Terminal, then go back to the command line every single time you wanted to launch it. That is the Linux-on-Googlebook experience Google just replaced. Apps Lab, announced December 17 by Google's Mishaal Rahman on Reddit, is an app store for desktop Linux software, and it is the first experimental feature under the new Googlebook Labs umbrella.

My verdict up front: if you own a Googlebook and have ever wanted real desktop software on it, turn this on. It is an early preview with sharp edges, and I will name them, but the design is right. Linux apps run natively, in their own windows, next to your Android apps, with no virtual machine in the way.

## What Apps Lab actually is

Apps Lab sets up a Debian 13 environment for you automatically, then shows you a store. No partitioning, no VM configuration, no terminal commands. Android Authority counted 116 apps in the catalog at launch; Google's own wording is "over 100," and the list shifts by model, because apps built for the wrong chip architecture simply do not show up. The shelves cover Development, Graphics and Design, Office and Productivity, Engineering and CAD, and 3D Printing. The names you would hope for are there: LibreOffice, Blender, GIMP, Inkscape, Krita, Kdenlive, Shotcut, Audacity, and the desktop version of Spotify. Android Studio appears too, but only on x86 models.

Each listing shows a short description and an approximate download size before you commit. The lead image above is the install dialog for GIMP: about 64 MB, pulled from Debian 13's official signed repository at deb.debian.org. That detail matters more than it looks. Google is not repackaging random binaries; the catalog installs signed Debian packages, which is the boring, correct way to do this.

You are not locked into the catalog, either. Downloaded .deb files install directly, there is a built-in tabbed terminal with apt and sudo for anything outside the store, and whatever you add can be pinned to the launcher like a normal app.

## Turning it on takes one toggle and ten minutes

You need the December Googlebook OS update, build CL3B.260622.301.R2, checked under Settings, System, System update. From there:

1. Go to Settings, then System, then Advanced, then Googlebook Labs. If Labs is missing, restart the Googlebook and look again.
2. Switch on Apps Lab and confirm the installation.
3. Open Apps Lab from the app launcher, choose Get started, then Install Linux.
4. Leave the app open and stay online while setup runs. Google estimates five to ten minutes; Android Authority's test device showed a one-time download of around 230 MB.
5. Review the optional permissions, then open the Discover tab and start installing.

Two snags early testers hit are worth knowing before they confuse you. Advanced Device Protection can block the installation until you switch it off temporarily. Google Play Protect may also throw a warning during setup or an app install; expanding it and choosing "Install Anyway" gets you through. Neither means anything is broken. Both are the security machinery meeting a feature it has not seen before.

One hard gate: Apps Lab will not work while any managed or supervised account is signed in on the device, even as a secondary account. If your Googlebook carries a work or school account, this preview is not for you yet.

## The part Google got right: apps that feel native

Plenty of platforms can technically run Linux software. The usual failure is everything around the app: the window that will not resize, the clipboard that drops images, the file picker that cannot see your documents. Apps Lab's integration list is where Google spent its effort, and it shows.

Linux apps open in their own resizable windows beside your Android apps. Copy and paste works both ways for text and images, drag and drop crosses between the two worlds, and browser links hand off properly, so "Sign in with Google" flows work instead of dead-ending. Audio and microphone access, webcam support up to 1080p, screen sharing, printing, and Android notifications are all wired in. You can grant Linux apps access to your Downloads, Documents, and Pictures folders. Per-app settings let you adjust display scaling and zoom, touchpad scroll behavior, light or dark theming, and a storage cap.

Under the hood, both Wayland and X11 apps run natively with hardware GPU acceleration on Intel and Snapdragon models. There is no CPU translation layer, which is why Blender and Kdenlive are plausible here rather than decorative. I did not expect Google to skip the VM for this. The ChromeOS playbook was a container in a VM, and it worked, but it always felt like Linux visiting from next door. Apps Lab runs apps directly on the device, isolated by the Android app sandbox plus per-app process isolation. For everyday GUI software, that is the lighter, faster design. It is also the opposite of the translation-layer route we saw this week with [Linux gaming reaching M4 Macs](/posts/gravity-linux-brings-steam-to-m4-macs/): Google's answer is native or nothing, which brings me to the limits.

![GIMP running in its own window on a Googlebook through Apps Lab, with the full menu bar, canvas, and taskbar visible](/assets/img/posts/googlebooks-gimp-window.svg)
*GIMP in its own window on a Googlebook, launched from the taskbar like any other app. Image: The Verge*

## The limits are real, and one of them bites

Native-or-nothing cuts both ways. Because there is no CPU translation, an app must match your architecture: x86_64 on Intel models, ARM64 on Snapdragon. Software that only ships for the other side will not run, and the catalog hides it rather than letting you find out the hard way.

The bigger boundary is the missing VM kernel. Docker and KVM are not supported in Apps Lab, full stop. If your Linux life is containers and virtual machines, Apps Lab changes nothing for you, and Google is honest about that: Rahman stated plainly that Apps Lab is not a replacement for the Linux Terminal. The Terminal app runs in a hardware-backed virtual machine through the Android Virtualization Framework, and Google is still actively building it out, including VM-backed GUI apps and NPU acceleration on its roadmap. Note the tense there. GUI apps in the launcher from the Terminal side are roadmap, not shipped. Apps Lab is the one that exists today.

Then there is the toggle. Turning Apps Lab off uninstalls it along with your Linux apps and their local files. Not disables. Removes. Google built the mitigation in: Backup and restore exports your Linux home folder and app list as a .tar.gz archive. Use it before you experiment, not after. USB device passthrough, for microcontrollers, 3D printers, and serial adapters, is promised as "soon" and is not working yet. Some listings already carry known-issue warnings, and Google advises against relying on Apps Lab for critical work. Take that at face value. This is a preview that behaves like one.

![Chart comparing what Apps Lab gives you against its hard limits, including the 116-app count and the toggle-off wipe](/assets/img/posts/googlebooks-appslab-limits.svg)
*Apps Lab at a glance: a real catalog and native windows, against architecture matching, no Docker or KVM, and a toggle that wipes local Linux files. App count from Android Authority's launch hands-on.*

## Apps Lab or Terminal: pick by workload

| Apps Lab | Terminal app |
|---|---|
| App-store catalog: 116 apps counted by Android Authority at launch; Google says over 100. Catalogue differs by architecture. | No catalog; you install and launch software yourself from the command line. |
| Installs without the terminal; Debian 13 setup is automatic. Standalone .deb files and launcher pinning supported. | The terminal is the interface; setup and installs are manual. |
| Built for desktop GUI apps in native resizable windows, with hardware GPU acceleration, Files integration, text and image clipboard, drag and drop, webcam up to 1080p, audio and mic, screen share, printing, and browser link handoff. | Built for command-line and developer work. GUI apps in the launcher are on Google's Terminal roadmap, not shipped yet. |
| Runs directly on the device: Android app sandbox plus per-app process isolation, no full VM kernel. | Runs inside a hardware-backed AVF virtual machine, with host folders shared only when you explicitly allow it. |
| Docker and KVM are not supported; there is no VM kernel to run them on. | The recommended home for Docker, KVM, containers, and agentic coding workflows. |
| No CPU translation: apps must match your architecture (x86_64 on Intel, ARM64 on Snapdragon). | Native execution inside the VM; binaries still need to match your device architecture. |
| Has its own tabbed terminal with apt and sudo for software outside the catalog. | The full Linux environment itself, for development work. |
| Turning the Apps Lab toggle off uninstalls Apps Lab and wipes its Linux apps and local files. Back up first; a built-in Backup and restore tool exports the Linux home folder and app list as a .tar.gz. | A separate app and VM; the Apps Lab toggle does not remove it. |
| Early preview in Googlebook Labs. Google says do not rely on it for critical work. Blocked while any managed or supervised account is signed in, even as a secondary account. | Existing, separately developed feature. Google says Apps Lab is not a replacement for it. |

## My call

If your Googlebook is a personal machine and you want LibreOffice for real documents, GIMP or Krita for images, or Shotcut for a video project, Apps Lab is the feature that finally makes the hardware feel complete. Install it, export a backup once you have things set up the way you like, and treat the toggle as a delete key rather than a light switch.

If you live in Docker, need KVM, or carry a managed account, skip it and keep using the Terminal. You lose nothing by waiting, and Google has given no date for Apps Lab leaving Labs, so I will not invent one.

What I like most is that Google resisted making one tool pretend to be both. A store for desktop apps and a VM for developer work is the honest split, and after years of Linux on Google laptops feeling like a tolerated guest, it is good to see it get a front door.

## Frequently asked questions

**How many Linux apps does Apps Lab have?**

Android Authority counted 116 apps in the catalog at launch; Google says over 100. The exact list differs by model, because apps that do not match your chip architecture do not appear. Intel Googlebooks see x86_64 builds, Snapdragon models see ARM64 builds, and a few entries, like Android Studio, are x86 only.

**Does Apps Lab replace the Linux Terminal on Googlebooks?**

No, and Google says so explicitly. Apps Lab runs Linux apps directly on the device with Android sandboxing and per-app process isolation, but no full VM kernel, so Docker and KVM do not work in it. The Terminal app runs inside a hardware-backed AVF virtual machine and stays the right home for Docker, containers, and heavy command-line work.

**What happens if I turn Apps Lab off?**

It uninstalls Apps Lab along with your installed Linux apps and their local files. Before you flip that toggle, use the built-in Backup and restore tool, which exports your Linux home folder and app list as a .tar.gz archive you can bring back later.

**What do I need to try Apps Lab?**

A Googlebook on the December Googlebook OS update, build CL3B.260622.301.R2, and no managed or supervised account signed in anywhere on the device, even as a secondary account. Setup takes about five to ten minutes with a one-time download of roughly 230 MB, and there is no sign-up.
