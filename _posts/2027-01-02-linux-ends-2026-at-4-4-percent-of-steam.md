---
title: "Linux Ends 2026 at 4.4% of Steam"
date: 2027-01-02 19:50:00 +0700
categories: [Linux]
tags:
  - linux
  - steam
  - steamos
  - cachyos
  - linux-gaming
  - valve
description: "Valve's December 2026 Steam survey puts Linux at 4.40%, up from 4.18% in November, with SteamOS and CachyOS leading the distro split. The March spike still needs an asterisk."
author: jonas
image:
  path: /assets/img/posts/steam-linux-44-lead.svg
  alt: "A Steam Deck OLED on its SteamOS home screen. SteamOS is the single biggest Linux entry in Valve's December 2026 survey (Photo: SparklesTrainNerd / Wikimedia Commons, CC BY-SA 4.0)"
og_image: /assets/og/linux-ends-2026-at-4-4-percent-of-steam.png
faq:
  - q: "What share of Steam users run Linux?"
    a: "In Valve's December 2026 Hardware and Software Survey, Linux accounted for 4.40% of surveyed systems, up 0.22 points from 4.18% in November. Windows held 93.20% and macOS 2.40%. The survey is voluntary and sampled, so it describes the machines that answered that month, not every Steam account."
  - q: "Which Linux distribution is most popular on Steam?"
    a: "SteamOS, at 22.38% of Linux systems in December 2026, followed by CachyOS at 16.50%. Linux Mint 22.3, Bazzite, and Arch Linux each sit near 7.3%. Those percentages are shares of the Linux slice only. Across all surveyed systems, SteamOS is 0.99% and CachyOS is 0.73%."
  - q: "Did Linux really hit 5.33% in March 2026?"
    a: "Valve published that number, but I would not build an argument on it. Linux jumped 3.10 points in one month after February's 2.23%, while Simplified Chinese survey responses dropped 31.85% at the same time. That pattern points to who got sampled, not millions of people switching operating systems for a month and switching back."
---

Linux ended 2026 at 4.40% of Steam. I know how that sounds. Four point four is not a victory lap number, and nobody is printing it on a banner.

But I will take it over the number that got all the headlines this year. March's 5.33% was the exciting one, and it was mostly noise. December's 4.40%, up from 4.18% in November in [Valve's own survey](https://store.steampowered.com/hwsurvey?platform=linux), is boring in the way real progress usually is. Windows still holds 93.20% and macOS 2.40%, so Linux is now comfortably the second platform on Steam and still nowhere near the first. Both of those things are true, and pretending only one of them counts is how Linux coverage got its reputation.

## The year in one wobbly line

Here is the whole of 2026, because a single month of this survey will lie to you with a straight face.

![Linux share of Steam by month in 2026](/assets/img/posts/steam-linux-44-trend.svg)
*February and March are sampling whiplash. The rest of the year sits between roughly 3% and 4.5%, and ends at the top of that range. (Chart: loop and stack, based on Valve's survey)*

Linux opened the year at 3.38%, fell to 2.23% in February, then supposedly rocketed to 5.33% in March, a 3.10-point jump in a month. Operating systems do not gain and lose millions of users like that. What actually moved was the sample: Simplified Chinese responses dropped 31.85% in March after dominating February, and that slice of Steam runs Windows almost exclusively. When it shrinks, Linux's share inflates without a single new Linux user existing. Phoronix flagged the same effect at the time, and the months after March, sliding back through 4.52% and 3.99%, tell the real story.

Strip out February and March and the trend is a slow climb with a September dip to 3.05%, then 3.95%, 4.18%, and now 4.40%. A year ago Linux sat around 3.5%. So the honest headline is roughly a point of growth in a year, on a platform whose total user base also grew. Valve does not publish sample sizes or headcounts, so anyone converting 4.40% into an exact number of Linux gamers is guessing. I am not going to guess.

## Gaming distros ate the Linux slice

The distro split is where December gets genuinely interesting, and it is not the split I would have predicted five years ago.

![Linux distribution share on Steam, December 2026](/assets/img/posts/steam-linux-44-distros.svg)
*SteamOS and CachyOS together are nearly four in ten Linux systems on Steam. (Chart: loop and stack, based on Valve's survey)*

SteamOS leads at 22.38% of Linux systems, up 0.72 points. CachyOS is second among named distros at 16.50%, up half a point. Add Bazzite at 7.30% and three gaming-first systems account for about 46% of all Linux on Steam. The general-purpose desktop distros are the supporting cast now: Linux Mint 22.3 at 7.36%, Arch at 7.19%, Ubuntu 26.04.1 at 4.31%.

That ordering matters more than the 4.40%. SteamOS is Valve's own system, running on the Deck, the Steam Machine, and increasingly on ordinary PCs, which we covered when [SteamOS on a desktop PC started actually working](/posts/steamos-on-a-desktop-pc-actually-works-now/). CachyOS is the opposite bet: an Arch-based distro rebuilt for modern CPUs, with x86-64-v3 and v4 package repositories and a tuned kernel, aimed at people who chose Linux on purpose and want every frame. One grows because Valve ships hardware. The other grows because enthusiasts keep recommending it. Linux gaming used to mean Ubuntu and hope. Now it means a console-like appliance or a hot-rodded Arch install, and the middle is thinning out.

Two cautions before you quote that chart at anyone. Valve lists distro versions as separate entries, so Mint 22.3 is not all of Mint and Ubuntu is split across releases. And some December rows look like relabelling rather than migration: Arch shows a monthly change of +7.19 points, exactly its whole share, as if it were a brand-new entry, and Ubuntu Core 26 and Fedora 45 appear the same way. The "Other" bucket also jumped 2.46 points to 17.62%. When the labels shuffle, small movements in individual distros mean less than they appear to.

## What the hardware says

The Linux slice is also a very AMD place. AMD CPUs sit in 65.80% of Linux systems against Intel's 32.00%, a far wider gap than on Windows. Memory clusters at 16 GB (44.44%) and 32 GB (29.15%), which is Deck-plus-desktop territory rather than office laptops.

![Hardware inside Linux Steam systems](/assets/img/posts/steam-linux-44-hardware.svg)
*Two thirds AMD, and the single most common GPU entry is a handheld chip. (Chart: loop and stack, based on Valve's survey)*

My favourite row is the GPU list. The top entry is AMD's Radeon 610M integrated graphics at 10.24%, then "Steam Deck GPU" at 9.95%, then AMD Custom GPU 0405 at 8.70%, which is Deck-family silicon under another name. Valve counts these separately, so I will not add them up and call it a fact. But however you slice the labels, a huge share of Linux gaming is happening on handheld-class AMD chips, not on the big discrete cards that dominate Windows. That is the Steam Deck's real legacy in this data: it did not just add users, it changed what a Linux gaming machine is.

## So what does 4.4% buy you?

If you develop games, it buys you a second platform that is now nearly twice the size of the Mac slice, concentrated on a small number of predictable systems. SteamOS plus CachyOS plus Bazzite is a much easier target than "Linux" in the abstract ever was, and Proton does most of the remaining work. If you are a Windows gamer waiting for a sign, the sign is not the percentage. It is that the two leading ways to game on Linux no longer ask you to become a sysadmin first.

What it does not buy is a coronation. Windows at 93.20% is not a lead, it is a different universe, and one bad sample month can still knock Linux back under 4%. I would rather have December's dull 4.40%, built on hardware Valve ships and a distro enthusiasts chose, than March's thrilling 5.33% built on who happened to answer a survey. Dull compounds. January's number will wobble, because it always does. The direction underneath it is the part worth watching.

## Frequently asked questions

**What share of Steam users run Linux?**

In Valve's December 2026 Hardware and Software Survey, Linux accounted for 4.40% of surveyed systems, up 0.22 points from 4.18% in November. Windows held 93.20% and macOS 2.40%. The survey is voluntary and sampled, so it describes the machines that answered that month, not every Steam account.

**Which Linux distribution is most popular on Steam?**

SteamOS, at 22.38% of Linux systems in December 2026, followed by CachyOS at 16.50%. Linux Mint 22.3, Bazzite, and Arch Linux each sit near 7.3%. Those percentages are shares of the Linux slice only. Across all surveyed systems, SteamOS is 0.99% and CachyOS is 0.73%.

**Did Linux really hit 5.33% in March 2026?**

Valve published that number, but I would not build an argument on it. Linux jumped 3.10 points in one month after February's 2.23%, while Simplified Chinese survey responses dropped 31.85% at the same time. That pattern points to who got sampled, not millions of people switching operating systems for a month and switching back.
