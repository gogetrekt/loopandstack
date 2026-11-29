---
title: "Android 17 Just Landed on Your Spare Laptop"
date: 2026-11-29 08:05:00 +0700
categories: [Mobile]
tags: [android-17, lineageos, capivaos, android-pc, usb-boot]
description: "A new project called CapivaOS puts Android 17 on ordinary laptops from a USB stick. It runs on 4GB of RAM, but it is early, so test it live before you install anything."
author: marcus
image:
  path: /assets/img/posts/android-17-laptop-lead.svg
  alt: "A laptop on a wooden desk, ready for a second life (Photo: Vecteezy)"
og_image: /assets/og/android-17-just-landed-on-your-spare-laptop.png
faq:
  - q: "Do I need to wipe Windows or Linux to try it?"
    a: "No. The live USB boots Android 17 from the stick and leaves your internal drive alone. You can also pick a persistent live entry that saves your apps and settings back to the USB stick, so nothing on the laptop itself ever changes until you decide to install."
  - q: "Will my Android apps work on it?"
    a: "Most ARM64 apps run through Google's libndk_translation bridge, which the project pulls from the Android 17 emulator image. The public build ships microG and F-Droid instead of Google Play, and some ISOs carry a GApps label, but Play functionality is still unverified, so do not count on it yet."
  - q: "Can I use it as my daily laptop OS?"
    a: "Not yet. SELinux runs in permissive mode, sleep and suspend do not work reliably, and the Wi-Fi, Bluetooth and camera code has mostly been tested in a virtual machine rather than on real laptops. Treat it as a second machine or a weekend experiment, not the laptop your banking lives on."
  - q: "What hardware do I need?"
    a: "A 64-bit Intel or AMD CPU with SSE4.2 support, which covers nearly every laptop made since about 2011, plus 4GB of RAM at minimum and 8GB for a smooth time. Graphics matter more than the CPU: Intel Broadwell (5th gen) or newer, or AMD Radeon HD 7000 series or newer. NVIDIA cards and older Intel graphics are the weak spot."
---

That laptop in your closet, the one with the sticky hinge and a battery that lasts forty minutes, can run the newest version of Android today. Not a five-year-old build, not a fork frozen in 2021. Android 17, by way of a project called CapivaOS, and you can try it without touching the drive inside the machine.

The project is one developer, Mateus Seiboth, porting LineageOS 24.0 to ordinary x86-64 PCs. LineageOS 24 landed on October 11, 2026, built on Android 17, and Seiboth shared the PC port on Reddit on November 26. The code is open source under Apache 2.0 on GitHub, and the prebuilt ISO lives on SourceForge. I have not installed it myself, and neither has almost anyone else on real hardware yet, which is exactly why the live USB matters.

## Why this one is different

Android on a PC is an old idea with a stale shelf. Android-x86, the original project, still sits on Android 9. BlissOS, the friendlier fork, has paused its public images. So for years the honest answer to "put Android on my laptop" was "you can, but you will be running an OS from 2018."

CapivaOS breaks that pattern. It tracks LineageOS 24, which tracks Android 17, and it is built on a Linux 7.2 kernel with Mesa 26.1 graphics drivers. That is current software, not a museum piece. It also arrives as desktop Android turns into a real category: Google's own Android laptops are reaching store shelves this holiday season, and the desktop interface in Android 17, with resizable windows and a taskbar, is the same one this port builds on.

The catch, and it is a real one, is maturity. Most of the testing so far happened in QEMU and KVM virtual machines. The Wi-Fi, Bluetooth, and camera code starts in a VM; on real hardware, the developer's own README says "not yet." That is not a reason to skip it. It is a reason to test it the way the project wants you to: from a USB stick, before you commit anything.

## Will it run on yours?

The bar is low on purpose. You need a 64-bit Intel or AMD CPU with SSE4.2 support, which covers nearly every laptop made since about 2011. RAM is 4GB at minimum, 8GB if you want it to feel smooth. The installer wants about 10GB of free disk space, and the live stick should be 8GB or bigger. The ISO itself is about 4.8GB.

Graphics decide whether your afternoon is fun or frustrating. Intel Broadwell, the 5th generation chips, or newer works. AMD Radeon HD 7000 series or newer, the GCN cards, works. Older Intel integrated graphics, Ivy Bridge and Haswell, and NVIDIA cards on the open source Nouveau driver are the known trouble spots. If your spare laptop has NVIDIA graphics, boot the live USB and find out in five minutes rather than arguing with forum posts.

ARM laptops are out. This build targets x86-64 only, so a Snapdragon-powered Windows laptop need not apply.

## Try it without installing anything

This is the whole trick, and it is why I like the project. The live USB changes nothing on the laptop.

1. Download the ISO from the [CapivaOS page on SourceForge](https://sourceforge.net/projects/capivaos/files/android-17/) and check the SHA-256 checksum the developer publishes next to it. A 4.8GB download with a bad byte is a wasted afternoon.
2. Write it to an 8GB or larger USB stick. Rufus in ISO mode works on Windows, and the ISO also boots from a Ventoy multiboot stick if you already carry one.
3. Plug the stick into the spare laptop, open the boot menu, and pick the USB drive. The GRUB menu offers a plain live entry and a persistent one. Pick persistent if you want your apps and settings saved back to the stick; the first boot asks how big a data file to create and defaults to 8GB.
4. If Secure Boot is on, the first start opens MokManager instead of booting. Enroll the key from disk, pick the LINEAGE_PC volume and the file named ENROLL_THIS_KEY_IN_MOKMANAGER.der, confirm, and reboot. You do this once per machine.
5. Walk through first boot, then test the things that actually matter on your hardware: Wi-Fi, Bluetooth, sound, and the trackpad. Open F-Droid, install something ordinary, and see if it runs.

If anything important fails, pull the stick out and reboot. Your old OS is exactly where you left it. That is the correct way to evaluate a project this young.

![The CapivaOS desktop after first boot, with a taskbar and windowed apps](/assets/img/posts/capivaos-03-desktop.svg){: width="350" }
*The desktop after setup, running in a virtual machine. (Screenshot: CapivaOS project)*

## What you actually get

This is not Android stretched awkwardly across a laptop screen. The port includes a real desktop interface: resizable app windows, a taskbar, a launcher, keyboard shortcuts, and a login screen with separate accounts, each with its own PIN or password. Seiboth also wrote a set of native desktop apps instead of leaving you with phone apps and hope: a tabbed file manager, a text editor, a task manager, a diagnostics tool, a disk manager, a printer tool, and even an RDP client and server.

Your apps mostly work. Android apps built for ARM64 run through Google's libndk_translation bridge, which the project takes from the Android 17 emulator image. The public build ships microG and F-Droid instead of Google services. Some ISO files carry a GApps label, but Play functionality is unverified, so plan your app life around F-Droid and sideloading until someone proves otherwise.

The part that made me sit up is the Linux side. Android 17's Terminal app runs a Debian virtual machine through the Android Virtualization Framework, and this port wires that up on real PCs, provided your CPU has VT-x or AMD-V enabled, with at least 4GB of RAM and 16GB of storage. The developer is also building PcTerminal, which runs Linux containers for Debian, Ubuntu, Fedora, and Arch, and PcWayland, which runs Linux apps in their own windows. A laptop that runs Android apps and a Debian container at the same time is a genuinely interesting machine, even if the container work is still in progress.

![The boot log, shown live as a terminal instead of a boot animation](/assets/img/posts/capivaos-01-bootlog.svg){: width="350" }
*The boot animation is a live log, which tells you a lot about who this is built for. (Screenshot: CapivaOS project)*

## The honest catches

SELinux runs in permissive mode, which logs policy violations instead of enforcing them. That is weaker protection than a stock Android install, and the single biggest reason this is not a daily driver yet. Sleep and suspend do not work reliably, and the hardware code has mostly been proven in a VM, so your Wi-Fi chip might work perfectly or you might be the first person to discover it does not.

Then there is the one-developer reality. The repo went up on November 23 and has 165 stars and 108 commits as I write this. A healthy start for a week-old project, but not a foundation with a support team. If you install this on the only laptop you own, you are volunteering as a tester. None of that dims the achievement: a single developer got current Android booting on generic PC hardware with Secure Boot, a desktop UI, and a Linux terminal, weeks after LineageOS 24 itself shipped.

![The login screen of an installed system](/assets/img/posts/capivaos-08-login.svg){: width="350" }
*The login screen, with separate accounts for a shared machine. (Screenshot: CapivaOS project)*

## My take

I keep a spare laptop around for exactly this kind of Sunday experiment, and this is the first Android-on-PC build in years worth the USB stick. The live boot is the whole deal: five minutes to find out if your hardware works, zero risk to the OS already on the drive, and a persistent mode if you want to live with it for a week first.

Install it only after the live session proves your Wi-Fi, sound, and graphics all behave, and only on a machine you can afford to tinker with. Check the [project on GitHub](https://github.com/mateusseiboth/android_device_pc_x86_64) for the README, the known limitations, and the installer docs before you go further. If your spare laptop boots it cleanly, you have a genuinely modern Android desktop for the price of a USB stick. If it does not, you have lost an afternoon and learned something, which is the correct price for a project this new.

## Frequently asked questions

**Do I need to wipe Windows or Linux to try it?**

No. The live USB boots Android 17 from the stick and leaves your internal drive alone. You can also pick a persistent live entry that saves your apps and settings back to the USB stick, so nothing on the laptop itself ever changes until you decide to install.

**Will my Android apps work on it?**

Most ARM64 apps run through Google's libndk_translation bridge, which the project pulls from the Android 17 emulator image. The public build ships microG and F-Droid instead of Google Play, and some ISOs carry a GApps label, but Play functionality is still unverified, so do not count on it yet.

**Can I use it as my daily laptop OS?**

Not yet. SELinux runs in permissive mode, sleep and suspend do not work reliably, and the Wi-Fi, Bluetooth and camera code has mostly been tested in a virtual machine rather than on real laptops. Treat it as a second machine or a weekend experiment, not the laptop your banking lives on.

**What hardware do I need?**

A 64-bit Intel or AMD CPU with SSE4.2 support, which covers nearly every laptop made since about 2011, plus 4GB of RAM at minimum and 8GB for a smooth time. Graphics matter more than the CPU: Intel Broadwell (5th gen) or newer, or AMD Radeon HD 7000 series or newer. NVIDIA cards and older Intel graphics are the weak spot.
