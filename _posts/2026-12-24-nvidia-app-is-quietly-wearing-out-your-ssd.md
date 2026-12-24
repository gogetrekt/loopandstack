---
title: "NVIDIA App Is Quietly Wearing Out Your SSD"
date: 2026-12-24 08:04:36 +0700
categories: [Hardware, Software]
tags:
  - nvidia-app
  - nvidia-overlay
  - ssd-wear
  - ugctracker
  - geforce
description: "A stale checksum can make NVIDIA Overlay rewrite its 5.3 MB gallery index about 30,000 times per launch. Here is how to check your PC and stop it."
author: elena
image:
  path: /assets/img/posts/nvidia-app-ssd-writes-lead.svg
  alt: "Forum post reporting NVIDIA Overlay rewriting UGCTracker.json about 30,000 times per launch (Image: JohnB1911 via TweakTown)"
og_image: /assets/og/nvidia-app-is-quietly-wearing-out-your-ssd.png
faq:
  - q: "Is the NVIDIA App really wearing out SSDs?"
    a: "On at least one well-documented PC, yes, a little. Windows logged 6,971 GB of application-level writes from NVIDIA Overlay in seven weeks, with an estimated 1.3 TB actually reaching the SSD. That is about 0.2% of a typical 1 TB drive's 600 TB endurance rating, so it is wasteful rather than fatal, and it is not proven to hit every user."
  - q: "How do I check if my PC has the UGCTracker bug?"
    a: "Take a screenshot with the overlay, then open CxNative_NVIDIA Overlay.log in the NVIDIA Overlay folder under %LOCALAPPDATA%\\NVIDIA Corporation and compare the last two checksum values. If they differ, your next overlay launch may rebuild the whole gallery index. A 30 to 40 minute burst of CPU and fan noise after boot is the other tell, though smaller galleries rebuild faster."
  - q: "What stops the rebuilds without disabling the overlay?"
    a: "Record a one-second video as your last capture before shutting down. In the reported case that saved the correct checksum and prevented the false mismatch at the next launch. Avoid deleting captures while the overlay is active, since that reportedly triggers the same rebuild. Turning the overlay off in Settings, Features, Overlay also works, but you lose screenshots, recording and the stats HUD."
  - q: "Did driver 621.40 already fix this?"
    a: "No. Driver 621.40 fixed a separate bug, excessive background writes to a driver log file called nvlog.nvlgstg, tracked as bug 7116722. The gallery index rebuild lives in the NVIDIA App overlay and was reported on app version 11.0.9.603, so updating the driver alone does not settle it."
---

A 5.3 MB file should not be able to hurt your SSD. Unless your software rewrites it about 30,000 times every time it starts.

That is what one GeForce owner found after wondering why his PC got loud while sitting idle. [His forum report](https://www.nvidia.com/en-us/geforce/forums/nvidia-app/129/594396/nvidia-overlay-rewrites-ugctrackerjson-30000-times/) is unusually thorough, with Process Monitor traces and seven weeks of Windows write logs, and the mechanism he traced is depressingly plausible. I will say the quiet part early: this will not kill a healthy SSD next week. But it wastes drive endurance, burns half an hour of CPU after boot, and it punishes exactly the people who use NVIDIA's capture tools most.

## The index that was supposed to save work

NVIDIA Overlay is the Alt+Z panel: screenshots with Alt+F1, video recording, Instant Replay, the stats HUD, and a Gallery that sorts your captures per game. So the Gallery does not have to scan thousands of files every launch, the overlay keeps an index called `UGCTracker.json` in the NVIDIA Overlay folder under your local AppData. Alongside the index it stores a checksum, a CRC, of the gallery folder. On startup it recomputes the checksum. Match, and nothing happens. Mismatch, and it rebuilds the index from scratch.

Sensible design. The bug is in the timing. According to the report, after you take a screenshot the overlay calculates that checksum twice, about 0.4 seconds apart, and saves the first value. The first value is often wrong, because the folder was still changing when it was measured. The correct value shows up in the log file, but the wrong one is what gets stored. So the next launch compares a good checksum against a stale one, finds a mismatch that does not reflect any real change, and rebuilds everything.

![Diagram of the rebuild loop: screenshot, double checksum, stale value saved, mismatch at next launch, index rewritten per file](/assets/img/posts/nvidia-overlay-rebuild-loop.svg)
*One screenshot, one stale checksum, one very busy next boot.*

Deleting a capture while the overlay is active reportedly triggers the same thing. And the trigger is flaky: in one session, 37 of 41 HDR screenshots produced mismatched checksums and four matched. That inconsistency is probably why this went unnoticed for weeks. Intermittent bugs hide well.

## Why a 5.3 MB file writes 157 GB

The rebuild itself is the second half of the problem. Instead of building the index in memory and saving it once at the end, the overlay reportedly saves the whole file once per gallery item as it processes them. On a gallery of about 27,000 screenshots and clips, that means roughly 30,000 rewrites of a 5.3 MB file, 30 to 40 minutes of elevated CPU, fans spinning up on an idle desktop, and the Alt+Z gallery flickering as games disappear and reappear.

The numbers from that one PC, an RTX 3080 with a Core i9-14900K on Windows 11, running NVIDIA App 11.0.9.603, are worth reading carefully because the headline version floating around is sloppier than the original. In a roughly 10-minute Process Monitor sample, 20.7 GB of the 21.6 GB written to the system drive, 96% of it, went to `UGCTracker.json` across 4.7 million write operations. That is about 3,900 full rewrites of the same small file in 10 minutes.

![Process Monitor summary showing UGCTracker.json accounting for most write bytes on the system drive](/assets/img/posts/nvidia-overlay-process-monitor.svg)
*The evidence section of the original report. One JSON file, 96% of system-drive writes. (Image: JohnB1911 via TweakTown)*

Over seven weeks, from October 28 to December 18, Windows logged 6,971 GB of writes from the overlay, about 62% of all application writes on that system. Per launch, the damage grew from 57 GB in late October to 158 GB by mid-December, after roughly 3,000 new screenshots joined the gallery. The bigger your capture library, the worse each rebuild gets. Hoarders like me, the people most likely to have a five-figure screenshot folder, are precisely the exposed group.

Now the part the scary headlines skip. Those are logical, application-level writes. Windows caches and coalesces a lot of that churn before it reaches the flash. The owner estimates about 30 GB of each 157 GB launch actually lands on the SSD, and his drive's own counter backed the scale up: it climbed 16 GB during one 26-minute rebuild. Run that ratio over seven weeks and you get roughly 1.3 TB of physical writes. Against a typical 1 TB SSD rated for 600 TB written, that is about 0.2% of its rated endurance.

So no, your drive is not about to die. I still find it unacceptable. Endurance you paid for is being spent indexing your own screenshots, your CPU is busy for half an hour after boot for no reason, and all of it happens silently in the background. The wear is the least of it. The wasted work is the story.

![Bar chart showing overlay writes per launch rising from 57 GB to 158 GB logical, with about 30 GB estimated to reach the SSD](/assets/img/posts/nvidia-overlay-writes-chart.svg)
*Logical writes are what Windows logs. Only part of the churn reaches the flash.*

One more detail from the report that matters: his captures live on a separate hard drive, while the index sits on the system drive. Moving your gallery off the SSD does not save you, because the file being hammered is the index, not the screenshots. A second user with more than 10,000 images on a hard drive reported a rescan after every restart, audible for at least three minutes. Smaller galleries mean shorter rebuilds, which is why most people would never notice. Scope is genuinely unknown, and NVIDIA had not publicly acknowledged the bug as of December 23.

## This is not the driver bug NVIDIA already fixed

If this sounds familiar, you are thinking of November. Drivers 621.14 and 621.24 could rewrite a driver log file, `nvlog.nvlgstg`, over and over in the background, even at idle. NVIDIA fixed that in hotfix 621.35 and then in the regular 621.40 driver, tracked as bug 7116722. The forum report was captured on 621.40, after that fix, and the file at fault is a different one in a different component. Updating your driver is still a good idea. It just does not close this case, and two separate excessive-write bugs in two months is not a great look for software that sits on this many PCs.

![The NVIDIA App home screen with library and discover sections](/assets/img/posts/nvidia-app-home-screen.svg)
*The NVIDIA App itself. The overlay and its Gallery live behind Alt+Z. (Image: NVIDIA via TweakTown)*

## Check your PC, then pick your workaround

You do not need Process Monitor to test this. Take a screenshot with the overlay, then open `CxNative_NVIDIA Overlay.log` in the NVIDIA Overlay folder under `%LOCALAPPDATA%\NVIDIA Corporation` and compare the last two checksum values. If they differ, you have the bug on that machine, and your next overlay launch is likely to rebuild the index. If your fans spin up for no reason after boot and Task Manager shows NVIDIA Overlay busy on an idle desktop, that is the same story told louder.

Until NVIDIA ships a fix, you have two options, and neither is great. The clever one: record a one-second video as your final capture before shutting down. In the reported case, a video capture saved the correct checksum and the next launch skipped the rebuild. It costs you a junk clip in the gallery and a habit you have to remember every session. The blunt one: turn the overlay off in the NVIDIA App under Settings, then Features, then Overlay. The writes stop immediately, along with screenshots, recording, Instant Replay and the stats HUD. If you never use capture, that switch should probably be off anyway. If you do use it, the one-second video trick keeps your tools and your SSD.

My take: run the log check once, because it takes two minutes and settles the question for your machine instead of the internet's. If your checksums match, carry on. If they do not, use the video workaround and keep an eye out for an NVIDIA App update. A gallery index exists to avoid pointless work. Right now, for some of us, it is the most pointless work on the PC.

## Frequently asked questions

**Is the NVIDIA App really wearing out SSDs?**

On at least one well-documented PC, yes, a little. Windows logged 6,971 GB of application-level writes from NVIDIA Overlay in seven weeks, with an estimated 1.3 TB actually reaching the SSD. That is about 0.2% of a typical 1 TB drive's 600 TB endurance rating, so it is wasteful rather than fatal, and it is not proven to hit every user.

**How do I check if my PC has the UGCTracker bug?**

Take a screenshot with the overlay, then open CxNative_NVIDIA Overlay.log in the NVIDIA Overlay folder under %LOCALAPPDATA%\NVIDIA Corporation and compare the last two checksum values. If they differ, your next overlay launch may rebuild the whole gallery index. A 30 to 40 minute burst of CPU and fan noise after boot is the other tell, though smaller galleries rebuild faster.

**What stops the rebuilds without disabling the overlay?**

Record a one-second video as your last capture before shutting down. In the reported case that saved the correct checksum and prevented the false mismatch at the next launch. Avoid deleting captures while the overlay is active, since that reportedly triggers the same rebuild. Turning the overlay off in Settings, Features, Overlay also works, but you lose screenshots, recording and the stats HUD.

**Did driver 621.40 already fix this?**

No. Driver 621.40 fixed a separate bug, excessive background writes to a driver log file called nvlog.nvlgstg, tracked as bug 7116722. The gallery index rebuild lives in the NVIDIA App overlay and was reported on app version 11.0.9.603, so updating the driver alone does not settle it.
