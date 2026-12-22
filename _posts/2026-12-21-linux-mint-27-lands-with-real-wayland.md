---
title: "Linux Mint 27 Lands With Real Wayland"
date: 2026-12-21 13:23:17 +0700
categories: [Linux]
tags:
  - linux-mint
  - cinnamon
  - wayland
  - linux-desktop
  - ubuntu
description: "Linux Mint 27 makes Cinnamon's Wayland session fully supported, but X11 stays the default. Here is what changes, what to try first, and who should wait."
author: jonas
image:
  path: /assets/img/posts/linux-mint-27-lead-v2.svg
  alt: "The Linux Mint 27 Cinnamon desktop with the app menu open over the dark Mint wallpaper (Screenshot: OMG! Ubuntu)"
og_image: /assets/og/linux-mint-27-lands-with-real-wayland.png
faq:
  - q: "Is Wayland the default in Linux Mint 27?"
    a: "No. X11 is still the default session. Wayland is now fully supported in Cinnamon 6.8, but you pick it manually at the login screen. Project lead Clement Lefebvre said in June that Mint would keep X11 as the default for now, and Mint 27 follows through on that."
  - q: "Which Mint 27 edition gets Wayland?"
    a: "Only the Cinnamon edition. Wayland support lives in the Cinnamon desktop itself, so the Xfce and MATE editions of Mint 27 still run on X11. If Wayland is the reason you are upgrading, download the Cinnamon ISO."
  - q: "Can I upgrade to Mint 27 from an older version?"
    a: "The direct upgrade path runs from Linux Mint 22.3 only. You install the mintupgrade tool (version 2026.12.17.1 or later), take a Timeshift snapshot, and let it run, which Mint warns can take several hours. Anything older than 22.3 means a fresh install."
  - q: "Should I dual-boot Mint 27 with Windows?"
    a: "You can, but plan for manual partitioning. Mint 27 replaces the old Ubiquity installer with Live Installer, which has no simple install-alongside option. If you have never partitioned a disk by hand, do the upgrade in place instead, or wait until you can back up and take your time."
---

Linux Mint 27 "Adrien" shipped on December 18, and the headline is real: Cinnamon's Wayland session is no longer experimental. I want to be straight about the catch in the same breath, because the catch is the whole story. X11 is still the default. You get Wayland by choosing it at the login screen, on the Cinnamon edition only, and Mint is perfectly happy for you to never touch it.

That caution is Mint in miniature, and honestly it is why I trust this release. Under the hood this is the biggest jump Mint has made in years: a new Ubuntu 26.04 LTS base, kernel 7.0, a new installer, five new homegrown apps, and support until 2031. Mint even changed its numbering to match, skipping from 22.3 straight to 27 as it moves to one release a year. A distro willing to change that much, but unwilling to flip your display server behind your back, has its priorities in the right order.

My verdict up front: if you run Mint 22.3 with Cinnamon, upgrade this week and spend an evening in the Wayland session. Your X11 session is still there at the next login if anything misbehaves. If you are planning a fresh dual-boot install next to Windows, read the installer section first.

## Real Wayland, but you have to ask for it

Cinnamon 6.8 is what Mint calls its biggest Cinnamon release yet, and [the official feature list](https://www.linuxmint.com/rel_adrien_whatsnew.php) leads with Wayland for a reason. The session now covers 3D acceleration, HiDPI displays, fractional scaling, keyboard layouts, input methods, and touchpad and touchscreen gestures. That list matters because it is exactly the set of things that used to send people back to X11 within the hour.

Two pieces of plumbing made it possible. The screensaver and lock screen were rewritten from scratch and now live inside Cinnamon itself, so locking works the same way on both sessions. Gestures went one-to-one: swipe to switch workspaces and the next workspace slides in under your fingers, completing or canceling when you lift them, instead of firing blind at the end of the swipe. Small thing. You feel it every single time.

![Chart comparing Linux Mint 27 sessions: X11 is the default on first boot, Wayland is fully supported but picked manually at the login screen and only on the Cinnamon edition](/assets/img/posts/linux-mint-27-wayland.svg)
*The whole release in one picture. Everything new is available, nothing new is forced. (Chart: loop and stack)*

Here is how the two sessions stack up in practice:

| | X11 session | Wayland session |
|---|---|---|
| Status | Default | Fully supported, picked manually |
| Editions | Cinnamon, Xfce, MATE | Cinnamon only |
| What you feel | Same as before | 3D accel, HiDPI, fractional scaling, gestures |
| Best for | Odd hardware, VMs, caution | A modern session on common hardware |

One VM warning before you go testing: [Mint's release notes](https://www.linuxmint.com/rel_adrien.php) say the `xserver-xorg-video-vmware` package stops Wayland working correctly under VMware, and recommend removing it if you want the Wayland session there. Bare metal and other hypervisors do not need the tweak. And if you are weighing VM options generally, our look at [whether VirtualBox is dying](/posts/is-virtualbox-dying-plan-your-exit/) is worth ten minutes before you build a test setup around it.

## The quiet Cinnamon upgrades you will actually notice

Wayland gets the headline, but Nemo, the file manager, got the changes I would miss most if they vanished. Press F7 and a preview pane opens for images, audio, and video, complete with metadata like the camera and date a photo was taken. Folders open faster because Nemo dropped the fixed 200 millisecond delay it used to wait before showing contents. Type inside a folder and the view now filters to matching files instead of jumping you from one match to the next.

My favorite fix is the dullest one. When you copy files to a USB drive, Nemo now counts cached data honestly, so the progress bar reaching 100% means the data is on the drive, not still draining out of cache. Anyone who has yanked a stick at "100%" and corrupted a file knows why that matters. A clearer safe-to-unplug indicator in the sidebar backs it up.

![Nemo file manager in Linux Mint 27 with the new preview pane open, showing a photo of a horse and the camera metadata for the selected file](/assets/img/posts/linux-mint-27-nemo-v2.svg)
*Nemo's F7 preview pane, with the camera details for the selected photo. The transfer progress fix underneath is the change you will thank later. (Screenshot: Linux Mint)*

Around the edges: each monitor can carry its own wallpaper, notifications can be toggled per app, WPA3 and OWE Wi-Fi networks are supported, ambient light sensors work, and Fcitx5 joins IBus for input methods, with a new keyboard layout viewer to preview arrangements. The new screenshot tool captures single monitors or all of them and crops before saving, though OMG! Ubuntu's hands-on found the results screen clunky, with a "Take screenshot" button sitting where your cursor expects "Save" to be. First-release software. It will get better, and the old habits die hard in the meantime.

## Five new apps, and most of them earn their place

Mint 27 ships a batch of new XApp utilities, and the pattern is clear: Mint is replacing aging GNOME leftovers with tools it controls. Velocitty is the new terminal, with a tab overview, color palettes, and tabs that change color for superuser and remote sessions, red for root, blue for SSH. Superlight replaces GNOME System Monitor and goes well past it, graphing CPU, GPU, memory, network, disk I/O, temperatures, and fan speeds, with dedicated views for how much space your Steam games and Flatpaks eat.

![Superlight system monitor in Linux Mint 27 showing usage graphs, temperatures, and fan speeds](/assets/img/posts/linux-mint-27-superlight-v2.svg)
*Superlight graphs temperatures and fan speeds alongside the usual CPU and memory lines. The Steam and Flatpak storage views are the ones I did not know I needed. (Screenshot: Linux Mint)*

The rest of the set: Unfold, a lightweight archive manager built on 7-Zip with RAR and password-protected archive support, though it lacks drag and drop for now. Xepub, an EPUB reader that appears as "Book Reader," with dictionary, Wikipedia, and translation lookups plus highlights and notes. Clockenstein, a calendar that handles local, Google, and CalDAV calendars like Nextcloud, keeps syncing in the background through its own daemon, and honestly reports when a remote calendar is unreachable instead of failing silently. There is also Xenity, which restores the exact look and syntax of the old Zenity 3.44 for scripts that depend on it.

System Administration quietly became the control panel Mint always needed. Kernel management moved there from Update Manager: you pick a kernel series to track and how many old kernels to keep, cleanup runs weekly on its own, and you can protect individual kernels from deletion. Sleep Modes brings hibernation back, with hybrid sleep and suspend-then-hibernate for laptops that die in a bag. User accounts can now enable home directory encryption at creation time, not just during installation.

## The installer is the one real step backward

Fresh installs get Live Installer, the installer from Linux Mint Debian Edition, in place of Ubuntu's Ubiquity. Mint says it is faster and more stable, and I believe them. The cost lands on dual-booters: there is no simple "install alongside Windows" path anymore. You partition by hand or you do not dual-boot. For experienced users that is a shrug. For a newcomer following a five-year-old tutorial, it is a wall, and it is the one place where Mint 27 is less friendly than what it replaced.

Upgrading in place avoids all of that. The path runs from Mint 22.3 only, and Mint's [upgrade guide](https://linuxmint-user-guide.readthedocs.io/en/latest/upgrade-to-mint-27.html) is blunt about the terms: install all updates first, take a Timeshift snapshot, and expect the process to take several hours. The commands are short:

```
apt update
apt install mintupgrade
apt version mintupgrade
sudo mintupgrade
```

Check that mintupgrade reports version 2026.12.17.1 or later before you launch it, and switch to the official mirror if yours is behind. Two post-upgrade notes from the guide are worth knowing: Wine users with the multimedia codecs may need `apt install wine64` to get 64-bit Wine back, and Evolution Data Server is no longer used, so you can remove it if nothing depends on it. Minimum requirements stay friendly: 2 GB of RAM, 20 GB of disk, a 1024x768 display, and a roughly 3 GB ISO if you go the fresh route. Kernel 7.0 is the shipped kernel, a step behind the newest mainline work we covered in [our Linux 7.4 piece](/posts/linux-7-4-runs-24-faster-than-5-10/), which is exactly the conservatism you want from a distro you install on family laptops.

## Who should upgrade this week

Upgrade now if you are on 22.3 with Cinnamon and your hardware is ordinary. You get the new base, the new apps, and a Wayland session you can try at zero risk, since logging back into X11 undoes any experiment. Try Wayland first if you use a HiDPI display, fractional scaling, or a touchpad you actually gesture on. Those are the people this release was built for.

Wait if any of these sound like you: you are fresh-installing a dual-boot and have never partitioned manually, you test in VMware and do not want to remove packages, or your workflow depends on an X11-only tool you have not checked yet. Waiting costs you little. Mint 22.3 is not being switched off, and every week of other people's bug reports makes your eventual upgrade smoother.

I have run Mint on and off for years because it respects the person sitting at the keyboard, and 27 is that philosophy with the volume turned up: a modern session, modern apps, and a default that still asks permission. That is how you land Wayland without breaking trust. The distros that flipped the switch for everyone are still apologizing for it. Mint will not have to.

## Frequently asked questions

**Is Wayland the default in Linux Mint 27?**

No. X11 is still the default session. Wayland is now fully supported in Cinnamon 6.8, but you pick it manually at the login screen. Project lead Clement Lefebvre said in June that Mint would keep X11 as the default for now, and Mint 27 follows through on that.

**Which Mint 27 edition gets Wayland?**

Only the Cinnamon edition. Wayland support lives in the Cinnamon desktop itself, so the Xfce and MATE editions of Mint 27 still run on X11. If Wayland is the reason you are upgrading, download the Cinnamon ISO.

**Can I upgrade to Mint 27 from an older version?**

The direct upgrade path runs from Linux Mint 22.3 only. You install the mintupgrade tool (version 2026.12.17.1 or later), take a Timeshift snapshot, and let it run, which Mint warns can take several hours. Anything older than 22.3 means a fresh install.

**Should I dual-boot Mint 27 with Windows?**

You can, but plan for manual partitioning. Mint 27 replaces the old Ubiquity installer with Live Installer, which has no simple install-alongside option. If you have never partitioned a disk by hand, do the upgrade in place instead, or wait until you can back up and take your time.
