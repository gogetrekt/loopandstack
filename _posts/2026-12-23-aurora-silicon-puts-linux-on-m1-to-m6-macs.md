---
title: "Aurora Silicon Puts Linux on M1 to M6 Macs"
date: 2026-12-23 14:44:28 +0700
categories: [Hardware, Linux]
tags:
  - aurora-silicon
  - apple-silicon
  - linux-on-mac
  - asahi-linux
  - macbook-neo
description: "Aurora Silicon's public beta dual-boots Linux on most M1 to M6 Macs and the MacBook Neo. The catch is per-model support, so check yours before installing."
author: elena
image:
  path: /assets/img/posts/aurora-silicon-linux-mac-lead.svg
  alt: "The Aurora Installer choosing a Linux distribution on a MacBook Neo (Image: Aurora Silicon)"
og_image: /assets/og/aurora-silicon-puts-linux-on-m1-to-m6-macs.png
faq:
  - q: "Does Aurora Silicon replace macOS?"
    a: "No. Aurora installs Linux alongside macOS as a native dual-boot, not in a virtual machine. You pick the system at startup, and macOS stays where it was. You need macOS 27.2 or later and a backup before you install."
  - q: "Which Linux distributions can Aurora install?"
    a: "Six families across 15 profiles: Omarchy with Hyprland, Fedora, Arch Linux ARM, Debian and NixOS with GNOME, KDE Plasma or a minimal shell, and an Ubuntu-based edition with GNOME or minimal. They all share one Linux 7.3 kernel in Beta 3, so hardware support is nearly the same whichever you pick."
  - q: "Is every M1 to M6 Mac fully supported?"
    a: "No. The beta reaches most M1 to M6 Macs and the MacBook Neo, but support is per exact model. Aurora's validation board lists 2,812 of 4,259 model and feature cells as untested, and a few machines, including the M3 Ultra and M5 Ultra Mac Studio, should not install it yet."
  - q: "Should I install the Aurora beta on my main Mac?"
    a: "Only if your exact model shows good results on the validation board, you have a current backup, and you can live with beta bugs around sleep, speakers and docks. If it is your only work machine, or your model is untested, wait."
---

Linux on a modern Mac has meant one thing for years: Asahi Linux, excellent on M1 and M2, and a long wait for everything newer. That wait just got shorter. On December 22, [Aurora Silicon opened a public beta](https://aurorasilicon.org/blog/aurora-beta/) that installs Linux natively alongside macOS on most Macs with M1 through M6 chips, plus the A18 Pro MacBook Neo.

I want to be excited, and mostly I am. But the honest version of this story lives in a spreadsheet. Aurora publishes a hardware validation board with a result for every feature on every model, and that board says something more interesting than the headline: the installer reaches six chip generations, while proven support still depends on the exact Mac sitting on your desk.

## What Aurora actually is

Aurora is not another distribution. It is an installer, a shared kernel and a driver stack, built on Asahi Linux, that sets up the distribution you already like. The current installer, version 0.2.0 Beta 3, offers 15 profiles: Omarchy with Hyprland as the flagship, Fedora, Arch Linux ARM, Debian and NixOS each with GNOME, KDE Plasma or a minimal shell, and an Ubuntu-based edition with GNOME or minimal. The Ubuntu build is not provided or endorsed by Canonical, and Aurora says so plainly.

Every profile rides the same Linux 7.3 kernel in Beta 3, which matters more than it sounds. Your distro choice becomes a desktop and package-manager choice, not a hardware gamble. Pick Fedora because you like Fedora. The Wi-Fi does not care.

![The Aurora Installer showing distribution and desktop choices for a MacBook Neo](/assets/img/posts/aurora-silicon-installer-light.svg)
*Six distro families, one kernel. The choice is about taste, not drivers. (Image: Aurora Silicon)*

You install from inside macOS, after backing up, on macOS 27.2 or later. Linux sits next to macOS rather than replacing it, and you choose at startup by holding the power button. Coming from Asahi, Aurora says one command moves you over without a reinstall. Windows drivers for Apple Silicon are also in development, though that part is still a promise, not a download.

## The feature list is real, and attributed

Aurora claims its own Vulkan 1.4 and OpenGL 4.6 drivers, with hardware ray tracing and mesh shading on most M3 and newer Macs. Steam, Proton and Windows games run without a virtual machine, sped up by the same processor features Rosetta uses. Add ProMotion and HDR on MacBook Pro screens, hardware video decode and ProRes encode, Touch ID and the Secure Enclave next to macOS, the Neural Engine, and Thunderbolt 5 at up to 80 Gb/s where the hardware has it.

Sleep is the claim I care about most, because bad sleep is what kills Linux laptops in practice. Aurora reports real deep sleep on most Macs and about 0.05 W with the lid closed on a MacBook Neo. That is a project measurement, not mine, and the known-issues list below shows sleep is also where the sharp edges are. Both things can be true in a beta.

## Support is per model, not per chip

Here is the part to read before downloading anything. Aurora's [validation board](https://github.com/aurora-silicon/hardware-validation) tracks 66 Macs. Counted by chip, the picture looks strong: features working on at least one Mac reach 90% on M5, 87% on M4, 86% on M1 and 82% on the Neo's A18 Pro. M6 trails at 59%, which is what you would expect from the newest silicon.

![Bar chart of Aurora feature support by chip, from 90 percent on M5 down to 59 percent on M6](/assets/img/posts/aurora-silicon-chip-support.svg)
*Aurora's board, checked December 23. A chip score means it works on at least one Mac with that chip.*

Counted by exact model, the same board looks humbler. Of 4,259 model and feature cells, 1,200 are marked working, 217 partial, 30 not working, and 2,812 untested. Untested does not mean broken. It means nobody has reported that exact machine yet, and Aurora only marks what someone tested on real hardware. I respect the honesty. It also means "supports M6" and "supports your M6" are different sentences.

![Stacked bar of Aurora validation results: 1,200 working, 217 partial, 30 not working and 2,812 untested cells](/assets/img/posts/aurora-silicon-validation-cells.svg)
*The per-model view is the one that decides your weekend.*

The lab testing in the [Beta 3 notes](https://github.com/aurora-silicon/aurora-installer/releases/tag/v0.2.0-beta.3) covers eight Macs, from a 16-inch M1 Pro MacBook Pro to the Neo, with 78 of 80 desktop combinations passing a boot, restart, network and Bluetooth check. Macs outside that lab, including every M6, rely on community rows. A 14-inch M6 MacBook Pro has booted Linux, but its installer path is not yet tested. That is a fine place for a beta to be. It is not a fine place to discover things on a work laptop the night before a deadline.

## The known issues deserve a skim

Aurora's known-issues list is long, specific and refreshingly unembarrassed. A few entries should change your plans outright. Do not install yet on a Mac Studio with M3 Ultra or M5 Ultra, an M6 iMac, or an M5 Pro Mac mini; Aurora says it does not start properly on those. New installs are also paused on some M3 Max MacBook Pro models until a boot loader update lands.

Then there is the everyday stuff. M4 MacBook Air models can restart at the KDE login screen, so the installer hides KDE there and points you at GNOME. Some 13-inch M4 Air units lose the built-in keyboard and trackpad, which is why Aurora suggests keeping a USB keyboard and mouse nearby for first boot. Deep sleep can restart certain M1 Pro, M2 and M4 machines, USB disks can disconnect during deep sleep without the December 23 updates, and a Thunderbolt dock can wake an M5 Pro MacBook Pro into a restart that eats unsaved work.

Even the flagship has a footnote. MacBook Neo installs of Omarchy from before December 22 at 19:40 UTC could not join Wi-Fi; the current image fixes that, and older installs can update over USB Ethernet or reinstall. Beta 3 also shipped with a December 22 GNOME security update that Aurora tells every GNOME user to install immediately, including right after a fresh install. None of this scares me off. All of it says: read your model's row first, then decide.

## Who should try it now

Try it if your exact model shows solid results on the board, you have a backup you trust, and the Mac is a spare, a second machine, or a Neo you bought partly to tinker with. The Neo is quietly the best-supported story here: installer-tested, deep sleep measured, and every desktop passing in lab tests, with one NixOS GNOME caveat about an external monitor staying dark at startup.

Wait if your model is untested, if you depend on a dock and deep sleep behaving every single night, or if this Mac earns your living. Asahi users on M1 and M2 already have a mature setup and can move over with one command when they feel like it, rather than on launch week.

My verdict: Aurora is the first project that makes Linux on a current Mac feel like a download instead of a research project, and the validation board is exactly how a beta should talk about itself. Just believe the board over the headline. It is the rare case where the fine print is the most encouraging part.

## Frequently asked questions

**Does Aurora Silicon replace macOS?**

No. Aurora installs Linux alongside macOS as a native dual-boot, not in a virtual machine. You pick the system at startup, and macOS stays where it was. You need macOS 27.2 or later and a backup before you install.

**Which Linux distributions can Aurora install?**

Six families across 15 profiles: Omarchy with Hyprland, Fedora, Arch Linux ARM, Debian and NixOS with GNOME, KDE Plasma or a minimal shell, and an Ubuntu-based edition with GNOME or minimal. They all share one Linux 7.3 kernel in Beta 3, so hardware support is nearly the same whichever you pick.

**Is every M1 to M6 Mac fully supported?**

No. The beta reaches most M1 to M6 Macs and the MacBook Neo, but support is per exact model. Aurora's validation board lists 2,812 of 4,259 model and feature cells as untested, and a few machines, including the M3 Ultra and M5 Ultra Mac Studio, should not install it yet.

**Should I install the Aurora beta on my main Mac?**

Only if your exact model shows good results on the validation board, you have a current backup, and you can live with beta bugs around sleep, speakers and docks. If it is your only work machine, or your model is untested, wait.
