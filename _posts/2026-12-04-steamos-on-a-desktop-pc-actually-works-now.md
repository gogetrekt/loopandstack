---
title: "SteamOS on a Desktop PC Actually Works Now"
date: 2026-12-04 09:00:00 +0700
categories: [Linux]
tags: [steamos, steam-deck, valve, linux-gaming, proton, amd]
description: "Valve's SteamOS 3.8 finally runs on a regular desktop PC. If you have an AMD graphics card and a spare drive, your gaming PC can boot straight into Steam."
author: jonas
image:
  path: https://www.pczone.co.uk/wp-content/uploads/2026/03/pc-gaming-tv-1-1024x572.png
  alt: "A gaming PC hooked up to a living room TV (Photo: PC Zone)"
og_image: /assets/og/steamos-on-a-desktop-pc-actually-works-now.png
faq:
  - q: "Can I install SteamOS on any PC?"
    a: "Not yet. SteamOS 3.8 supports AMD graphics cards, with discrete AMD GPU support still in beta. Valve says it is working closely with Nvidia on support, with a full release targeted for 2027, so Nvidia owners should wait."
  - q: "Will installing SteamOS erase my files?"
    a: "Yes. The installer only offers a Wipe Device and Install SteamOS option, which fully wipes the target drive. There is no dual-boot option, so back up everything first or install on a spare drive."
  - q: "Do I need to disable Secure Boot?"
    a: "For most non-Steam Deck devices, yes. Valve's installation guide says Secure Boot must be off before you boot the installer, and the setting lives in your motherboard's BIOS or UEFI setup."
  - q: "Will my Windows games run on SteamOS?"
    a: "Most Steam games run through Proton, Valve's compatibility layer, and many perform about as well as on Windows. Competitive multiplayer games with kernel-level anti-cheat and PC Game Pass titles that need the Xbox app do not work."
---

For years, putting SteamOS on a desktop PC meant hacking a Steam Deck recovery image onto hardware Valve never promised to support. That era ended in June, when Valve shipped SteamOS 3.8 as a public download and said, in so many words, go ahead and build your own Steam Machine. I have been waiting for this since the Deck launched, and the short version is this: it works, it feels like a console, and it will delete everything on the drive you point it at. That last part is not a footnote. It is the whole decision.

## The Deck finally escaped the handheld

SteamOS 3.8 was the release that changed the story. Before it, Valve's OS lived on the Steam Deck and a handful of handhelds, and getting it onto a desktop meant the Deck recovery image and a lot of patience. With 3.8, Valve published a proper image for Deck, Steam Machine, and PC, and a follow-up 3.8.10 release improved compatibility with recent Intel and AMD platforms. The official "Powered by SteamOS" list is still short, Steam Deck, Steam Machine, Steam Frame, and the Lenovo Legion Go S, but the same installer now covers beta hardware too: the Legion Go, the ROG Ally and Ally X, other AMD handhelds, and AMD discrete GPUs. That last item is the one that matters for desktop owners.

Valve launched its own Steam Machine the same day, starting at $1,049 for the 512GB model. If that price put you off, the free download is the same operating system, minus the box.

![The Steam Deck, where SteamOS started](https://files.tecnoblog.net/wp-content/uploads/2021/07/steam-deck-8-1060x596.jpg){: width="350" }
*The Steam Deck, where SteamOS started (Photo: Valve)*

And it is not just Valve saying it works. This week [How-To Geek's Umair Khurshid wrote](https://www.howtogeek.com/installed-steamos-on-desktop-pc-stopped-booting-windows-for-games/) that he installed SteamOS on his desktop gaming PC and stopped booting into Windows for games. His reasoning stuck with me: his library lives on Steam, Proton handles the Windows games, and Windows had become an extra operating system he maintained out of habit.

## Installing it takes twenty minutes and one brave click

Valve's own [installation guide](https://help.steampowered.com/en/faqs/view/65B4-2AA3-5F37-4227) is refreshingly short. There is no partition editor, no package selection, no twenty questions. The whole process is this:

1. Download the SteamOS image from Valve. The file is called steamdeck-recovery-4.img.bz2, and it covers Deck, Steam Machine, and PC.
2. Write it to a USB stick of at least 8GB. On Windows, Valve recommends Rufus. On Mac or Linux, use Balena Etcher. Linux users can also write it straight from the command line with dd.
3. Disable Secure Boot in your motherboard's BIOS or UEFI settings. Valve says this is required for most non-Steam Deck devices.
4. Boot from the USB stick. The screen goes dark for a minute, then you land on a desktop.
5. Click "Wipe Device and Install SteamOS", then reboot into the welcome experience.

Step 5 is the one to sit with. The button does exactly what it says: it fully wipes the device and installs SteamOS. Valve's guide says so twice, and it recommends backing up your data first. There is no dual-boot option in the installer, no "keep my files" path, no partition picker. My advice, and How-To Geek's too, is to use a separate SSD if you are trying this for the first time. Pull your Windows drive out of the machine entirely if you can. That way the worst case is a wasted afternoon, not a lost library.

## What you give up

First, the graphics card. Right now, only AMD GPUs are supported, and discrete AMD GPU support is still labeled beta. Valve engineer Pierre-Loup Griffais [told The Verge](https://www.theverge.com/games/953411/valve-steamos-desktop-nvidia) that the company has a growing team working on Nvidia driver support and is collaborating with Nvidia closely, but he also said it might not arrive this year. Reports put the official Nvidia release in 2027, and preview builds of SteamOS 3.10 are already showing Nvidia driver work, so the direction is clear. It is just not here yet. If your rig has an Nvidia card, this article is a bookmark, not a weekend project.

Second, the wipe. SteamOS takes the whole drive and offers nothing else. Griffais has said he envisions a time when SteamOS coexists with another operating system on a desktop, but that time is not now. If your PC has one drive and a Windows install you care about, do not do this on that drive.

Third, the games that will not follow you. Competitive multiplayer titles with kernel-level anti-cheat stay out of reach, partly because SteamOS runs with Secure Boot off, and PC Game Pass games that need the Xbox app cannot be installed natively. Check the games you actually play before you wipe anything. Proton covers a huge share of a typical Steam library, but "huge share" is not "all of it", and the exceptions tend to be the games people play every night.

## Living with it

What you get in return is the part that surprised me most. SteamOS boots into Gaming Mode, a full-screen library you can drive entirely with a controller, and it stays there. Windows can imitate this with Big Picture launching at startup, but Windows is still underneath, and sooner or later it wants your attention. SteamOS is built around the console interface instead of bolting it on, and that difference shows up every time you turn the machine on.

![Gaming Mode on a TV, the whole point of SteamOS on a desktop](https://i0.wp.com/www.stuff.tv/wp-content/uploads/sites/2/2026/04/JSAUX-Docking-station-games.jpg?ssl=1){: width="350" }
*Gaming Mode on a TV, the whole point of SteamOS on a desktop (Photo: Stuff)*

Underneath, it is Arch Linux, but you would barely know it. Updates arrive as system images rather than a pile of packages, the system partition is largely read-only, and graphics driver improvements come along with OS updates. You install updates from Gaming Mode and get on with playing. Valve has kept shipping improvements since June too: a September 3.8.28 update brought a major Mesa driver release and much better VRAM management.

Proton does the heavy lifting for your library. Windows games install the same way they do on Windows, and performance is often comparable, sometimes a little better, sometimes a little worse depending on the game and the driver. A built-in performance overlay shows frame rates and frame times without installing anything extra. And when you do need a desktop, it is there: a KDE Plasma session sits behind Gaming Mode for the odd file transfer or browser tab. It is a gaming OS with a desktop attached, not the other way around.

## My call

Here is where I land. If you have an AMD graphics card and a spare drive, or a second machine sitting around doing nothing, install it this weekend. A [cheap mini PC](/posts/this-mini-pc-costs-less-than-a-phone/) with an AMD chip makes a genuinely good living-room box, and the experience is close enough to a console that guests will not know or care what operating system it runs. If your only PC is a Windows machine with one drive and a library you would miss, wait. Dual-boot is coming eventually, Nvidia support is coming, and SteamOS on a desktop is still beta for hardware outside Valve's own list. The console dream is real now. It is just picky about whose hardware it dreams on.

## Frequently asked questions

**Can I install SteamOS on any PC?**
Not yet. SteamOS 3.8 supports AMD graphics cards, with discrete AMD GPU support still in beta. Valve says it is working closely with Nvidia on support, with a full release targeted for 2027, so Nvidia owners should wait.

**Will installing SteamOS erase my files?**
Yes. The installer only offers a Wipe Device and Install SteamOS option, which fully wipes the target drive. There is no dual-boot option, so back up everything first or install on a spare drive.

**Do I need to disable Secure Boot?**
For most non-Steam Deck devices, yes. Valve's installation guide says Secure Boot must be off before you boot the installer, and the setting lives in your motherboard's BIOS or UEFI setup.

**Will my Windows games run on SteamOS?**
Most Steam games run through Proton, Valve's compatibility layer, and many perform about as well as on Windows. Competitive multiplayer games with kernel-level anti-cheat and PC Game Pass titles that need the Xbox app do not work.
