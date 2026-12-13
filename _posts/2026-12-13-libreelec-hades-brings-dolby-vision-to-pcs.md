---
title: "LibreELEC Hades Brings Dolby Vision to PCs"
date: 2026-12-13 20:46:00 +0700
categories: [Linux]
tags: [libreelec, kodi, dolby-vision, hdr10-plus, home-theater, linux]
description: "LibreELEC Hades sends native Dolby Vision, including Profile 7 FEL, from a PC to your TV. Here is the hardware it needs, how to try it from USB, and who should wait."
author: jonas
image:
  path: /assets/img/posts/libreelec-hades-lead.svg
  alt: "LibreELEC Hades player information showing a Dolby Vision FEL film sent native TV-led to an LG C5 (Screenshot: LibreELEC Hades project)"
og_image: /assets/og/libreelec-hades-brings-dolby-vision-to-pcs.png
faq:
  - q: "Is LibreELEC Hades official?"
    a: "No. Hades is an unofficial build by one developer. It is not made, supported, endorsed, or certified by Team LibreELEC, Team Kodi, Dolby, or HDR10+ Technologies, and it carries no Dolby certification. Report problems to the Hades project, not to LibreELEC or Kodi."
  - q: "Which Dolby Vision profiles does Hades support?"
    a: "Profiles 5, 7 with the full enhancement layer (FEL), 7 with the minimal enhancement layer (MEL), and 8.1. Profile 7 FEL is the format used on many 4K Ultra HD Blu-ray discs, and it is the profile most PC players and streaming boxes handle incompletely."
  - q: "What graphics hardware do I need for Dolby Vision in Hades?"
    a: "NVIDIA GeForce GTX 16 or RTX 20 series and newer, or GTX 900 and GTX 10 cards and the TITAN V with NVIDIA driver 580. AMD Radeon graphics with DCN 1.0 or newer, from Raven and Picasso APUs to the RX 9000 series. Intel graphics of display version 9 or newer, meaning UHD 6xx and later. Your TV also has to offer Dolby Vision Standard (TV-led) on the HDMI input you use."
  - q: "Can I try Hades without changing my Windows install?"
    a: "Yes. Write the Hades image to an 8 GB or larger USB drive with the Windows installer, boot the PC from that drive, and choose Run. Started from USB, Hades changes nothing in Windows and hides the PC's internal disks by default. Shut down and boot normally to return to Windows."
---

If you keep a local library of 4K Blu-ray rips, you already know the dirty secret of PC home theater: the most expensive part of the chain, your PC, is usually the worst at playing them properly. Dolby Vision Profile 7, the flavor on Ultra HD Blu-ray discs, carries a full enhancement layer (FEL) with extra picture data, and most PC players either ignore that layer or never send a real Dolby Vision signal to the TV at all.

LibreELEC Hades is an unofficial build that tries to fix exactly that. It sends native Dolby Vision over HDMI from an ordinary 64-bit PC, FEL included, plus HDR10+ and lossless audio passthrough. My verdict up front: for the right person, this is the most interesting home theater software of the year. For everyone else, it is a USB stick experiment, and I mean that as a compliment. Try it for an evening. Do not throw out your streamer yet.

## What Hades actually is

LibreELEC itself is a stripped-down Linux system that boots straight into Kodi and little else, turning a PC into a dedicated media center. Hades keeps that model and adds the output features a home cinema asks for. The current release is 1.3.2, built on Linux 7.4-rc5 and Kodi's Piers branch, and version 1.0 in November was the first release that was not a release candidate. This thing is moving fast, which cuts both ways: fixes land quickly, and so do new rough edges.

The important honesty note comes straight from the [project README](https://github.com/hadesdevls/LibreELEC-Hades/blob/v1.3.2/README.md): Hades is not official. It is not made, supported, endorsed, or certified by Team LibreELEC, Team Kodi, Dolby, or HDR10+ Technologies. It uses no Dolby logo and has no Dolby certification. One developer builds it, and support runs through GitHub issues and the LibreELEC forum. I respect that the project says all of this in plain words at the top instead of burying it. Just go in knowing whose shoulders this stands on.

## Why FEL is the whole point

Profile 7 video has two layers: a base layer that any HDR10 player can show, and an enhancement layer. In the full version, that second layer carries real residual picture data that, combined with the base layer and the per-frame metadata, reconstructs a 12-bit image. Skip the enhancement layer and you are watching a lesser version of the film you paid for. [How-To Geek](https://www.howtogeek.com/libreelec-hades-dolby-vision-hdr-10-plus-x86-computers/), reporting Tom's Hardware's coverage this week, noted that even the NVIDIA Shield TV, the default recommendation for local playback, cannot rebuild the full FEL picture.

Hades uses the PC's GPU to decode both layers in hardware, rebuilds the picture as the Dolby Vision specification defines it, and sends it to the TV with its per-frame metadata in TV-led mode. TV-led matters: the TV does its own Dolby Vision processing with its own panel knowledge, the same way it does for a certified player. Hades supports profiles 5, 7 FEL, 7 MEL, and 8.1.

![Diagram of the Hades Dolby Vision signal path from film file through GPU decoding and picture rebuilding to the TV over HDMI](/assets/img/posts/libreelec-hades-signal-path.svg){: width="350" }
*The whole trick in four steps. The PC does the rebuilding, the TV does the mapping. (Diagram: loop and stack)*

What sold me on taking this seriously is the player information page. Press O during playback and Hades tells you, in one sentence, whether the video is playing as intended, and if not, what is wrong and what to do about it. Underneath sits the full signal path: what the file carries, which layers were decoded, which metadata levels reached the TV, GPU time per frame, dropped frames. Look at the lead screenshot again. That is a Profile 7 FEL film at 3840x2160 and 23.976 fps, sent native TV-led to an LG C5, with TrueHD Atmos passed through and zero failed frames in ten seconds. Home theater software almost never explains itself this well.

![LibreELEC Hades Dolby Vision page showing metadata levels in the file, used by Hades, and sent to the TV](/assets/img/posts/libreelec-hades-dolby-vision-page.svg){: width="350" }
*The Dolby Vision page breaks down every metadata level. Obsessive, in a good way. (Screenshot: LibreELEC Hades project)*

## The hardware chain has to cooperate

Here is where the cheap home theater PC dream meets reality. Native Dolby Vision in Hades needs every link to qualify: the video, the GPU and driver, the HDMI link, and the TV input. If anything fails, Hades falls back to HDR10 or SDR and tells you why. I prefer a player that fails honestly over one that quietly shows you the wrong picture.

On the GPU side, the supported list is broad but specific:

| Graphics | What works |
| --- | --- |
| NVIDIA | GTX 16, RTX 20 and newer. GTX 900, GTX 10, and TITAN V need driver 580 |
| AMD | DCN 1.0 or newer, Raven and Picasso APUs through RX 9000. RX 400/500 and Vega cards have the Dolby Vision path off by default |
| Intel | Display version 9 or newer, UHD 6xx and later. Arc B-series support is still awaiting testing |

The TV side trips up more people. Your TV has to offer Dolby Vision Standard, the TV-led form, on the HDMI input you use. Many TVs only offer low-latency Dolby Vision on an input set up for games or a PC, and Hades will send that input HDR10 instead, or low-latency Dolby Vision if you turn that option on. On an LG C5, Quick Frame Transport has to be off for that input. Connect the PC straight to the TV with a good HDMI cable, from the GPU's own port, and if a soundbar or receiver sits in between it has to pass Dolby Vision through. The author tested on a Ryzen 9 7950X3D with an RTX 4080 SUPER and an LG C5, and the project keeps a "what has been tested" page with a source for each report. Check your hardware against that page before you get excited.

Beyond Dolby Vision, Hades sends HDR10+ with per-frame dynamic metadata where the driver allows it, handles 3D Blu-ray and MV-HEVC spatial video, and passes Dolby TrueHD and Dolby Digital Plus with Atmos plus DTS-HD to your receiver untouched. Optional conversions, off by default, can send Dolby Vision as HDR10+ for Samsung TVs that lack Dolby Vision. Nice touches, all of them secondary to the FEL story.

## Try it from a USB drive first

The safe way in takes a few minutes and touches nothing on your Windows install:

1. Download the image and the Windows installer from the [Hades releases page](https://github.com/hadesdevls/LibreELEC-Hades/releases). Grab the SHA256SUMS files too so the installer can verify the image is the published one.
2. Run the installer and write the image to a USB drive of 8 GB or more. The drive gets erased, and a USB SSD runs much more smoothly than a cheap stick.
3. Restart, open the boot menu (F8, F11, F12, or Esc on most PCs), and pick the USB drive.
4. Choose Run. The first start prepares storage and restarts once, then a short wizard asks about your display and network.
5. Run Settings, LibreELEC, System, Check this setup. It plays test pictures in SDR, HDR10, HLG, and Dolby Vision, plays a chime in each audio format, and reports what actually reached your TV.

![LibreELEC Hades boot menu showing Run, Run with internal disks read-only, Live, and Installer options](/assets/img/posts/libreelec-hades-boot-menu.svg){: width="350" }
*Run keeps your internal disks hidden. Installer erases a disk, and it asks twice first. (Screenshot: LibreELEC Hades project)*

A few details I appreciate. Started from USB, Hades hides the PC's internal disks unless you pick the read-only entry. Secure Boot can stay on if you tick the installer's Secure Boot option and enroll its key once on first start. Updates are signed, never install by themselves, and Samba is off until you turn it on. For a one-developer project, the safety posture is better than plenty of commercial boxes I could name.

One limit to plan around: Hades ships with no films, no streaming services, and no add-ons. If your movie night means Netflix and Disney+, this does nothing for you. Hades is for people with local files and strong opinions about them. I say that with love. I am one of those people.

## Who should bother

If you have a spare x86 PC, a Dolby Vision TV, and a shelf of 4K rips you have been watching in compromised HDR10, Hades is absolutely worth an evening. A mini PC or an old gaming rig with a GTX 16-series card suddenly becomes, on paper, a better local-file player than the streaming box under your TV, because it rebuilds the full FEL picture and hands your TV the real signal. That sentence would have sounded absurd a year ago.

If you mostly stream, want certified plug-and-play behavior, or your TV input only does low-latency Dolby Vision in the mode you use, wait. Hades is a fast-moving hobbyist project with one maintainer, and the [1.3.2 release notes](https://github.com/hadesdevls/LibreELEC-Hades/releases) are full of fixes for hot-plugging, menu HDR signaling, and passthrough quirks. That is normal for software this ambitious, and it is exactly why the USB test exists. Run the setup check, play your most demanding FEL title, and let your own TV cast the deciding vote.

## Frequently asked questions

**Is LibreELEC Hades official?**

No. Hades is an unofficial build by one developer. It is not made, supported, endorsed, or certified by Team LibreELEC, Team Kodi, Dolby, or HDR10+ Technologies, and it carries no Dolby certification. Report problems to the Hades project, not to LibreELEC or Kodi.

**Which Dolby Vision profiles does Hades support?**

Profiles 5, 7 with the full enhancement layer (FEL), 7 with the minimal enhancement layer (MEL), and 8.1. Profile 7 FEL is the format used on many 4K Ultra HD Blu-ray discs, and it is the profile most PC players and streaming boxes handle incompletely.

**What graphics hardware do I need for Dolby Vision in Hades?**

NVIDIA GeForce GTX 16 or RTX 20 series and newer, or GTX 900 and GTX 10 cards and the TITAN V with NVIDIA driver 580. AMD Radeon graphics with DCN 1.0 or newer, from Raven and Picasso APUs to the RX 9000 series. Intel graphics of display version 9 or newer, meaning UHD 6xx and later. Your TV also has to offer Dolby Vision Standard (TV-led) on the HDMI input you use.

**Can I try Hades without changing my Windows install?**

Yes. Write the Hades image to an 8 GB or larger USB drive with the Windows installer, boot the PC from that drive, and choose Run. Started from USB, Hades changes nothing in Windows and hides the PC's internal disks by default. Shut down and boot normally to return to Windows.
