---
title: "Home Assistant Finally Has a Real Installer"
date: 2026-12-29 14:13:00 +0700
categories: [Software, Linux]
tags:
  - home-assistant
  - self-hosting
  - smart-home
  - raspberry-pi
  - proxmox
  - open-source
description: "Home Assistant Installer 1.0 sets up a fresh install on a Pi, mini PC, or Proxmox from one app. No screwdriver, no flashing tool, no 20-minute wait."
author: jonas
image:
  path: /assets/img/posts/home-assistant-installer-lead.svg
  alt: "The Home Assistant Installer welcome screen with its Let's go button (Screenshot: Home Assistant)"
og_image: /assets/og/home-assistant-finally-has-a-real-installer.png
faq:
  - q: "Can the Home Assistant Installer upgrade or migrate my existing setup?"
    a: "No. Version 1.0 only sets up a fresh Home Assistant OS installation. It will not update or migrate an existing setup, and it does not cover running Home Assistant in a container."
  - q: "What hardware can it install on?"
    a: "Raspberry Pi and other boards such as ODROID, mini PCs and old laptops, a Proxmox server, a UTM virtual machine on an Apple silicon Mac, and Home Assistant Green, Yellow, or Blue hardware if you need to reinstall."
  - q: "What computer do I need to run the installer itself?"
    a: "Windows 10 or 11 on a 64-bit Intel or AMD processor, macOS 14.5 or newer on Apple silicon or Intel, or 64-bit Linux with packages for Ubuntu 22.04, Debian 12, and maintained Fedora releases, plus a portable build for other distributions."
  - q: "Does the installer need an account or send diagnostics?"
    a: "No account is required, and it sends no error reports or diagnostics. It goes online only to download Home Assistant, talk to your Proxmox server, find your new installation on the network, and check for its own updates."
---

The hardest part of Home Assistant was never the automations. It was the first hour, before a single light would turn on: find the right image for your board, flash it with some other tool, and if you were reviving a mini PC, unscrew the thing and pull its drive out so you could write to it in a USB enclosure. Then hunt through your router's DHCP leases to find the box, then sit through a 20-minute "preparing" wait on first boot.

I have walked people through that ritual. It is where beginners quietly give up, and honestly, I cannot blame them.

On December 21, the project shipped [the Home Assistant Installer](https://www.home-assistant.io/installer), version 1.0.0: a free, open source app for Windows, macOS, and Linux that does the whole first step for you. My verdict up front: this is the most important Home Assistant release in a while, not because it adds a feature, but because it removes the excuse. The catch, and it is a real one, is that it only does fresh installs.

## What it actually does

Open the app and it speaks your language and shows any Home Assistant already running on your network, which alone kills the router-hunting step. Hit **Let's go**, pick what you are installing on, and from there the installer picks the right download for your hardware, writes Home Assistant OS with Home Assistant already included (that is the 20-minute wait, gone), then watches your network until the new box comes online and takes you straight to onboarding.

![The installer asking what you would like to install on](/assets/img/posts/home-assistant-installer-targets.svg)
*Six targets on one screen: official hardware, boards, mini PCs, Proxmox, a Mac VM, and an "other options" door for Docker. (Screenshot: Home Assistant)*

That last part matters more than it sounds. The old flow failed at the seams between tools: the flashing app did not know if the board ever booted, and nothing told you where on your network it landed. One app owning the whole path, from download to first login, is exactly what Raspberry Pi Imager did for Raspberry Pi OS years ago. Which is not a coincidence. Developer Franck Nijhof built a prototype forked from Raspberry Pi Imager back in May 2020, shelved it, then picked the idea up again on Christmas Eve 2025, with AI help, by his own cheerful admission in [the announcement](https://community.home-assistant.io/t/meet-the-home-assistant-installer/1040692). A year of alpha and community beta testing later, it is 1.0.

## The mini PC route is the big one

Boards were already the easy case, and they stay easy: pick your Raspberry Pi or ODROID, pick the SD card, optionally type in Wi-Fi details (use a cable anyway, trust me on this), and the app tells you when to move the card over.

![Almost there screen after writing Home Assistant OS for a Raspberry Pi 5](/assets/img/posts/home-assistant-installer-pi.svg)
*After writing, it tells you the two things left to do, in order. No wiki tab required. (Screenshot: Home Assistant)*

Mini PCs are where the installer earns its keep. Instead of opening the case, you write the installer itself to a USB stick of 4 GB or more, plug that into the mini PC, boot from it, and follow the on-screen steps to install onto the internal drive. No screwdriver, no enclosure, and once the stick is made, the mini PC does not even need an internet connection. It even carries over the language from the computer that created the stick. The old routes are still there if you want them: write directly to a drive you have attached, or save an ISO for Rufus or balenaEtcher.

![Mini PC install options in the installer](/assets/img/posts/home-assistant-installer-minipc.svg)
*USB stick first, drive adapter second, ISO if you insist. That ordering is the whole point. (Screenshot: Home Assistant)*

One warning the friendly UI cannot soften: installing onto a drive replaces what is on it. Home Assistant OS is a dedicated operating system, not an app that shares a disk with Windows. If that old laptop still has photos on it, back them up before you boot the stick, not after.

## Proxmox and Mac users get a shortcut too

If you run Proxmox, the installer connects to your server and asks for the node, storage, network bridge, cores, and memory, then creates the virtual machine, uploads Home Assistant, starts it, and tells you where to find it. No helper scripts copied from a forum post, no commands you do not understand running on your hypervisor. I like that trade a lot.

![Configuring a Proxmox virtual machine in the installer](/assets/img/posts/home-assistant-installer-proxmox.svg)
*Storage, bridge, VM ID, cores, memory, disk size. Everything a helper script would have asked, minus the script. (Screenshot: Home Assistant)*

On an Apple silicon Mac, it can set up a UTM virtual machine in minutes, which is a genuinely good way to test whether Home Assistant is for you before buying hardware. The project still recommends dedicated, always-on hardware for a real home, and so do I. A smart home that sleeps when your laptop lid closes is a demo, not a system. And if you would rather skip installing entirely, the preinstalled Home Assistant Green remains the easiest start of all. The installer can also reinstall a Green, Yellow, or Blue you already own, which quietly makes it a recovery tool too.

## The limits, stated plainly

Version 1.0 is fresh installs only. It will not update or migrate the setup you already run, and it does not cover Home Assistant Container. If you are a Docker person, nothing here is for you yet, and the "Other options" card just points you back to the documentation. I would rather the project ship a narrow tool that works than a broad one that half-migrates someone's house, so I can live with that. But go in knowing it.

The host requirements are modest. Windows 10 or 11 on 64-bit Intel or AMD, a 10 MB download. macOS 14.5 or newer, one 24 MB app for Apple silicon and Intel. Linux on 64-bit Intel or AMD, with .deb and .rpm packages for Ubuntu 22.04, Debian 12, and maintained Fedora releases, plus a 103 MB portable build for other distributions. Once installed, it keeps itself up to date.

On Windows, expect a SmartScreen warning while the new release builds reputation. The [release notes](https://github.com/home-assistant/installer/releases) say the installer is signed by the Open Home Foundation: choose **More info**, check the publisher actually says Open Home Foundation, and only then choose **Run anyway**. If it says anything else, delete the file. That thirty-second check is the whole security model, so do it properly.

Privacy is clean, as it should be from this project: no account, no error reports, no diagnostics. It goes online to download Home Assistant, talk to Proxmox, find your new box, and check for its own updates. The code is Apache 2.0 on GitHub if you want to verify that yourself.

## Should you use it?

If you are starting fresh on a Pi, a mini PC, or Proxmox, yes, and I would not send a beginner down the old manual path anymore. The team is candid that 1.0 "won't be perfect" and that some board or setup out there will surprise them. Fair. But the failure mode has changed: instead of a newcomer alone with a screwdriver and a wiki, it is one app that either gets you to onboarding or tells you where it stopped.

That is how a local, private smart home stops being a hobbyist rite of passage. Took six years from prototype to 1.0. Worth the wait.

## Frequently asked questions

**Can the Home Assistant Installer upgrade or migrate my existing setup?**

No. Version 1.0 only sets up a fresh Home Assistant OS installation. It will not update or migrate an existing setup, and it does not cover running Home Assistant in a container.

**What hardware can it install on?**

Raspberry Pi and other boards such as ODROID, mini PCs and old laptops, a Proxmox server, a UTM virtual machine on an Apple silicon Mac, and Home Assistant Green, Yellow, or Blue hardware if you need to reinstall.

**What computer do I need to run the installer itself?**

Windows 10 or 11 on a 64-bit Intel or AMD processor, macOS 14.5 or newer on Apple silicon or Intel, or 64-bit Linux with packages for Ubuntu 22.04, Debian 12, and maintained Fedora releases, plus a portable build for other distributions.

**Does the installer need an account or send diagnostics?**

No account is required, and it sends no error reports or diagnostics. It goes online only to download Home Assistant, talk to your Proxmox server, find your new installation on the network, and check for its own updates.
