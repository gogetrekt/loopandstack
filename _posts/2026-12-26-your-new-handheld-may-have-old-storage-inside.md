---
title: "Your New Handheld May Have Old Storage Inside"
date: 2026-12-26 19:08:52 +0700
categories: [Hardware]
tags:
  - anbernic
  - mangmi
  - handheld
  - ufs
  - storage
  - flashscope
description: "Some new Anbernic and Mangmi handhelds report 30 to 60 percent of their storage life already used. Here is what that number means, and how to check yours in five minutes."
author: elena
image:
  path: /assets/img/posts/handheld-old-storage-lead.svg
  alt: "A retro gaming handheld (Photo: NJMiller2020, Wikimedia Commons, CC BY-SA 4.0)"
og_image: /assets/og/your-new-handheld-may-have-old-storage-inside.png
faq:
  - q: "Does 40 to 50 percent wear mean my handheld is about to die?"
    a: "No. The reading estimates how much of the flash chip's rated program and erase life is gone, in 10 percent steps. At 40 to 50 percent the chip is not close to failing, and the flagged RG DDS still reported normal spare blocks. The issue is that you paid for new storage, not that failure is imminent."
  - q: "Which handhelds have reported worn storage?"
    a: "As of December 24, 2026, worn readings of 30 to 60 percent were reported on some Anbernic RG DDS, RG 476H, RG 55G1 and RG 47G1 units, and on Mangmi Air Y Pro and Air X Pro units. Other units of the same models read a clean 0 to 10 percent, so it is not every device."
  - q: "How do I check my own handheld?"
    a: "Install FlashScope from its GitHub releases page on an Android 8.0 or later handheld and tap System read. It needs no root, no USB debugging and no network. Read Lifetime A and Lifetime B separately, do not add them, and screenshot the result while you are still inside the return window."
  - q: "Have Anbernic or Mangmi explained the readings?"
    a: "Not publicly, as of December 25, 2026. Neither company had issued a statement, and it remains unproven where the worn chips came from or whether either brand knew. A wear reading alone cannot prove a chip's origin."
---

You unbox a brand-new handheld, peel the film off the screen, and before you have loaded a single game the storage inside already claims to be halfway through its life. That is what some Anbernic and Mangmi buyers found this week, and honestly, it is exactly the kind of thing I would want to know inside my return window, not after it.

The short version: some new units report 30 to 60 percent of their rated storage life already used, when a fresh chip should read 0 to 10 percent. Other units of the same models read clean. Neither company had explained it publicly as of December 25. If you own one of the named models, check yours now. It takes five minutes and the check is free.

## What owners actually found

It started on r/SBCGaming with a retail [Anbernic RG DDS](https://retrohandhelds.gg/anbernic-rg-dds-storage-controversy-might-be-part-of-a-bigger-problem), the dual-screen clamshell that only launched on December 14. Its 256GB Samsung UFS chip, part KLUEG4RHHD-B0G1, carries a November 2022 date code and reports Lifetime A and B both at 40 to 50 percent used. Spare blocks still read Normal, which matters later.

Then the reports stacked up. An RG 476H read 50 to 60 percent on Samsung UFS 2.2 dated April 2021, the worst reading so far. Mangmi Air Y Pro units read 30 to 50 percent depending on configuration. Russ from Retro Game Corps found an RG 47G1 at 30 to 40 percent with an April 2020 module date, and a Mangmi Air X Pro at 40 to 50 percent from March 2021. Retro Handhelds scanned six of its own handhelds and only its RG 55G1 stood out, at 30 to 40 percent.

![Reported storage wear on new handhelds](/assets/img/posts/handheld-old-storage-wear.svg)
*Worst reported readings by model, collected December 22 to 24, 2026. Clean 0 to 10 percent units exist for several of these models too.*

That last part is the bit I keep coming back to. Retro Handhelds' own RG DDS, with a June 2024 chip, read 0 to 10 percent. So did its RG 47G1, RG 477M, a Mangmi Pocket Max and a Retroid Pocket Duo. Some RG 476H owners also got clean readings. Whatever this is, it is mixed into production, not baked into every unit. That pattern is why [Notebookcheck](https://www.notebookcheck.net/User-scans-flag-heavily-worn-storage-in-new-retro-gaming-handhelds-from-popular-brands.1487750.0.html) and Tom's Hardware both landed on the same two possibilities: the brands are knowingly buying recovered flash, or a supplier is selling used chips as new. Nobody has proved either one.

## What the percentage really means

First, clear up the confusion I saw all over the threads: this number has nothing to do with how full your storage is. UFS and eMMC chips keep a rough estimate of how much of their rated program and erase life is gone, the same idea as the wear indicator on a PC SSD. They report it in 10 percent bands, written as hex codes. 0x01 means 0 to 10 percent used, which is where a new chip belongs. 0x05 means 40 to 50 percent. 0x06 means 50 to 60 percent.

![How to read UFS lifetime hex codes](/assets/img/posts/handheld-old-storage-bands.svg)
*Lifetime A and B are two separate estimates from the same chip. They are not halves of a total, so never add them together.*

Two warnings before you panic over a screenshot. Lifetime A and B are separate estimates, so a chip showing 40 to 50 percent on both is not 80 to 100 percent worn. And even a genuine 50 percent reading does not mean the handheld is about to die. Flash rated life is conservative, spare blocks on the flagged RG DDS still read Normal, and for a device that mostly reads ROMs rather than writing gigabytes a day, the remaining life may never matter in practice.

So why care? Because you paid new-device money. A chip that has already burned through half its rated writes, dated 2020, 2021 or 2022, inside a handheld launched this month, had a life before it reached you. Factory testing does not do that. Setting up a device and copying games does not do that either, which is why the expected reading stays at 0 to 10 percent.

Here is the honest limit, though, and I think it matters more than the outrage: the reading cannot prove where the chip came from, and it cannot prove what Anbernic or Mangmi knew. FlashScope's own developer says the tool cannot even prove a chip is new, let alone predict when one will fail. An old date code plus heavy wear points strongly at recovered or previously used flash. Points at. It is not a receipt.

## How to check yours in five minutes

The tool everyone is using is [FlashScope](https://github.com/retro-citizen/FlashScope), a free open-source Android app first published on December 22. Yes, it is brand new, and yes, sideloading a days-old APK deserves a raised eyebrow. The mitigations are decent: the source is public, it reads locally, it does no write testing, and it does not ask for internet access. It runs on Android 8.0 or later, so Linux handhelds are out.

1. On the handheld, open FlashScope's GitHub releases page and download the APK. Version 2.0.1 was current on December 25.
2. Install it. Android will ask you to allow installs from your browser; that is normal for a sideload.
3. Open the app and tap **System read**. No root, no USB debugging, no network needed.
4. Read **Lifetime A**, **Lifetime B** and **Spare blocks**. On a new device you want 0 to 10 percent on both lifetimes.
5. Screenshot the result with the model, chip part and date code visible, whatever it says.

If values come back missing or unavailable, that is not a clean bill of health. Some firmware blocks ordinary apps from reading health data, and FlashScope says so itself. Version 2.0 adds a **Run live** option that uses the handheld's own root script tool if it has one; only use that if you understand what you are running, and back up first.

Do this while you are still inside the seller's return window. A dated screenshot showing 40 to 50 percent wear and a 2022 chip is a much stronger conversation with a seller than a forum post you found after the window closed.

## Should you buy one right now?

My take: if you were about to buy an RG DDS, RG 476H, RG 55G1, RG 47G1, Air Y Pro or Air X Pro, wait, or buy somewhere with a painless return policy and check the unit the day it arrives. Notebookcheck's advice was to hold off until the companies explain, and I agree with it. Memory prices have been brutal through 2026, which is exactly the environment where recovered chips get tempting for someone in a supply chain. That context explains the suspicion; it does not excuse silence.

If yours reads clean, enjoy it. Plenty do. If yours reads 30 percent or more, contact the seller with your screenshot and ask for a replacement or refund, and keep it factual: the chip reports this wear and this date code, and you bought a new device. You do not need to accuse anyone of anything to be owed new storage in a new handheld.

What I want next is simple. A statement from Anbernic and Mangmi saying where these chips came from and what affected buyers get. Until then, the most useful thing in this whole story is that owners can now read the chip themselves. Five minutes, one screenshot, and you know which side of the lottery your unit landed on.

## Frequently asked questions

**Does 40 to 50 percent wear mean my handheld is about to die?**

No. The reading estimates how much of the flash chip's rated program and erase life is gone, in 10 percent steps. At 40 to 50 percent the chip is not close to failing, and the flagged RG DDS still reported normal spare blocks. The issue is that you paid for new storage, not that failure is imminent.

**Which handhelds have reported worn storage?**

As of December 24, 2026, worn readings of 30 to 60 percent were reported on some Anbernic RG DDS, RG 476H, RG 55G1 and RG 47G1 units, and on Mangmi Air Y Pro and Air X Pro units. Other units of the same models read a clean 0 to 10 percent, so it is not every device.

**How do I check my own handheld?**

Install FlashScope from its GitHub releases page on an Android 8.0 or later handheld and tap System read. It needs no root, no USB debugging and no network. Read Lifetime A and Lifetime B separately, do not add them, and screenshot the result while you are still inside the return window.

**Have Anbernic or Mangmi explained the readings?**

Not publicly, as of December 25, 2026. Neither company had issued a statement, and it remains unproven where the worn chips came from or whether either brand knew. A wear reading alone cannot prove a chip's origin.
