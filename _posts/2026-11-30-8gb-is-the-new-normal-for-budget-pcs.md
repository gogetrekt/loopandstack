---
title: "8GB Is the New Normal for Budget PCs"
date: 2026-11-30 07:45:00 +0700
categories: [Hardware]
tags: [ram, 8gb, budget-pc, windows-11, ddr5, laptop]
description: "8GB is the default on budget PCs again, and this time it is not a trap. Windows 11 26H2 made it livable, RAM prices made 16GB a luxury. Here is when 8GB is enough, and when it is not."
author: elena
image:
  path: /assets/img/posts/8gb-budget-pcs-lead.svg
  alt: "A Windows laptop on a desk (Photo: KK IN HK, CC BY-SA 4.0, via Wikimedia Commons)"
og_image: /assets/og/8gb-is-the-new-normal-for-budget-pcs.png
faq:
  - q: "Is 8GB of RAM enough for a budget laptop in 2026?"
    a: "For everyday use, yes. Browsing with a handful of tabs, email, Office documents, streaming, and video calls all run fine on 8GB, especially after the Windows 11 26H2 update. It gets tight with 20 or more tabs, heavy multitasking, or new AAA games, and anyone editing video or doing 3D work should still buy 16GB."
  - q: "What did Windows 11 26H2 change for 8GB PCs?"
    a: "Microsoft retuned memory compression and retention so Windows keeps up to 2GB more of your active work in RAM instead of moving it to slower storage. It claims up to 20 percent better responsiveness and up to 40 percent faster multitasking in one lab test. Independent checks found real but smaller gains: one laptop's memory use after a restart fell from 5GB to 3.3GB after the update."
  - q: "Should I buy a laptop with soldered 8GB of RAM?"
    a: "Only if your use is light and you accept the ceiling. Soldered RAM cannot be upgraded later, so 8GB is what the machine will have for its whole life. If the same money buys a model with RAM slots, take the slots. The ASUS ExpertBook BM1 14, around $350, ships with 8GB and two SO-DIMM slots you can upgrade yourself."
  - q: "When do I still need 16GB?"
    a: "For new AAA games, serious photo or video editing, 3D work, and large data sets. Microsoft also requires 16GB for Copilot+ PCs, so any laptop sold with on-device AI features will have it. If you keep a machine for five years and can afford the step up, 16GB is still the safer buy."
---

Four days ago I told you to skip any machine with only 8GB of memory. I am revising that advice, and I want to say why, because the market moved faster than my own article did.

8GB is now the default configuration on budget PCs. Not the clearance rack. Not the doorbuster trap. The default. An ASUS Vivobook 15 with a current Intel Core 5 chip, 8GB of DDR5, and a 256GB SSD sells for $399.99 at Staples. The Acer Aspire Go 15, an 8GB machine, is $299.99. Microsoft itself is promoting 8GB Windows laptops from $429 for the holidays.

Two things changed at once. RAM got so expensive that 16GB became a luxury upgrade, and Microsoft tuned Windows 11 to run properly on 8GB for the first time. Neither change makes 8GB generous. Together they make it enough for most people, for the things most people actually do. The trick is buying the right 8GB machine, because the wrong one is still a trap.

## Why the floor moved

Start with the money. The cheapest 16GB DDR5-6000 kit tracked on November 23 cost $239. A year ago, that money bought a 32GB kit. One Amazon listing had a single 8GB DDR5 stick at $309, more than the cheapest 16GB kit. Laptop makers do the same math you do. To hold a $299 or $399 price tag, they ship 8GB and let the buyer decide whether the extra memory is worth $150 to $200 more.

We covered the shortage behind those prices [last week](/posts/dont-wait-for-black-friday-gpu-ram-crisis/), and the forecast has not improved since: the worst of it runs into 2027, and supply may not balance until the second half of 2028. Memory is not the only component repricing either. [Hard drives doubled this year](/posts/hard-drive-prices-are-surging-again/) on the same AI demand, so the whole budget PC is being squeezed at once.

Microsoft saw the same numbers and responded with software. On November 3, Windows chief Pavan Davuluri published a post about the work Microsoft has done to make Windows 11 run better on 8GB machines, and the timing was not subtle. Budget laptops are back, and Windows had a reputation for running badly on them.

![An SK Hynix DDR5 memory module on display at Computex 2025](/assets/img/posts/8gb-budget-pcs-mrdimm.svg){: width="350" }

*Server memory like this DDR5 module is where the DRAM goes first. Your laptop's RAM comes off the same wafers, and the data centers buy in bulk. (Photo: 4300streetcar, CC BY 4.0, via Wikimedia Commons)*

## What Microsoft actually changed

The November post puts numbers on the work. On 8GB PCs running Windows 11 version 26H2, Microsoft claims up to 20 percent better responsiveness for Start, Search, Settings, and File Explorer, and up to 40 percent faster multitasking in one lab test. Windows now keeps up to 2GB more of your active data in memory instead of shuffling it to the drive.

The smaller changes add up too. Widgets loads only when you open it on machines with 8GB or less, freeing roughly 200MB, inactive Edge tabs sleep after 15 minutes instead of two hours, and Teams can turn on Efficiency Mode by default.

I would not take the headline numbers at face value. Microsoft wants to sell $429 laptops, and the 40 percent figure comes from one scripted test on an HP OmniBook 3 with a Snapdragon X Plus chip. That is a lab, not your desk. But independent testers found the same direction, just smaller. Windows Latest measured an 8GB laptop using 5GB of memory after a restart on the old build, and 3.3GB after updating to 26H2. Windows Central ran the same Acer Swift Air 14 through a heavy workload on both versions and watched memory use fall from 7.3GB to 6.8GB.

So the improvement is real, and the mechanism is real engineering, not marketing. Windows retuned how hard it compresses idle data and how quickly it reaches for the drive. It did not give you more memory. It wastes less of the memory you have.

## What 8GB feels like day to day

Here is the honest split. Browsing with a handful of tabs, email, Word and Excel, streaming, and video calls all run fine on 8GB now. That covers a student, a family laptop, and a lot of office work. Microsoft lists 4GB as the minimum to install Windows 11, so 8GB is double the floor.

The ceiling shows up the moment you ask for more. MakeUseOf ran a Ryzen 5 desktop with three Chrome tabs plus Slack and Spotify and watched usage hit 7.4GB out of 7.9GB available, with lag when a fourth tab opened Gmail. TechSpot's testing found Black Myth: Wukong stuttering badly on 8GB while 16GB and above ran the same. If your normal day is twenty tabs, a spreadsheet, a chat app, and music all at once, 8GB works, but you will feel the drive kick in more often than you would like.

That is the shape of it. 8GB in late 2026 is a workable minimum, not a comfortable ceiling. If you can afford 16GB, it is still the safer pick for a machine you plan to keep for five years. The question is what the step up costs you right now.

## What the step up costs

Prices checked late November 2026. Street prices move daily, so treat these as a snapshot.

| Laptop | RAM | Price |
| --- | --- | --- |
| Acer Aspire Go 15 (Core 3 N355) | 8GB | $299.99 |
| ASUS Vivobook 16 (Ryzen 5 3501U) | 8GB DDR4 | $349.99 |
| ASUS Vivobook 15 (Core 5 320) | 8GB DDR5 | $399.99 |
| HP OmniBook 3 14 (Snapdragon X) | 16GB | $499 |
| Surface Laptop, 13-inch | 8GB / 16GB | $949.99 / $1,149.99 |

Two things jump out. The 16GB machines worth buying start around $499, about $200 above the cheapest decent 8GB laptop, and Microsoft charges exactly $200 for the 8GB to 16GB step on its own Surface Laptop. That $200 buys headroom, not speed, and on a $350 laptop it is more than half the price of the machine again.

## How to buy an 8GB machine without regretting it

Never buy 4GB. This is the one absolute in the article. Several $299.99 Windows laptops still ship with 4GB of soldered memory, Windows 11's bare minimum, and the memory cannot be upgraded. ASUS sells an 8GB Vivobook Go 15 for the same $299.99. A 4GB machine at the same price as its 8GB twin is not a deal. It is a machine that was already obsolete when it left the factory.

Prefer RAM you can upgrade. This is the single best piece of advice I have for budget buyers right now. Many thin laptops solder the memory to the board, which means 8GB is forever. But plenty of budget models still use standard SO-DIMM slots. The ASUS ExpertBook BM1 14, around $350 with a six-core Ryzen 5 and a 256GB SSD, ships with 8GB and two slots, so the upgrade path stays open for the day RAM prices come back down.

![A 16GB DDR5 SO-DIMM laptop memory module](/assets/img/posts/8gb-budget-pcs-sodimm.svg){: width="350" }

*A laptop SO-DIMM like this one slots in by hand. Check the spec sheet for SO-DIMM slots before you buy, because that decides whether 8GB is a starting point or a life sentence. (Photo: ITEagle Europe, CC BY-SA 4.0, via Wikimedia Commons)*

Soldered 8GB is fine if your use is light and you go in with your eyes open. A student writing essays, a parent paying bills and streaming shows, a small business owner living in email and spreadsheets: that machine will serve them well for years. It is not fine for gaming, video editing, or anyone who keeps thirty tabs open as a lifestyle.

And 16GB is still the right call in three cases. You play new AAA games. You edit video or build 3D models. Or you want a Copilot+ PC, which Microsoft will not certify without 16GB. In those cases the extra $200 is the price of the machine doing the job at all.

## Already own an 8GB PC?

Update it. The improvements live in Windows 11 version 26H2, build 26300.9818 or later, delivered through Windows Update. Then check whether you are actually at the edge. Open Task Manager with Ctrl, Shift, and Esc, click Performance, then Memory, and look at the In use number during a normal day. If it sits near the top most of the day, you are living on the ceiling. If it stays comfortably below, 8GB is serving you fine, and the money is better spent elsewhere.

The floor moved. 8GB is not the spec I would choose with unlimited money, but with RAM priced like this, it is the spec most budgets can actually buy. Buy it upgradeable, skip 4GB entirely, and spend the $200 you saved on a bigger SSD.

## Frequently asked questions

**Is 8GB of RAM enough for a budget laptop in 2026?**

For everyday use, yes. Browsing with a handful of tabs, email, Office documents, streaming, and video calls all run fine on 8GB, especially after the Windows 11 26H2 update. It gets tight with 20 or more tabs, heavy multitasking, or new AAA games, and anyone editing video or doing 3D work should still buy 16GB.

**What did Windows 11 26H2 change for 8GB PCs?**

Microsoft retuned memory compression and retention so Windows keeps up to 2GB more of your active work in RAM instead of moving it to slower storage. It claims up to 20 percent better responsiveness and up to 40 percent faster multitasking in one lab test. Independent checks found real but smaller gains: one laptop's memory use after a restart fell from 5GB to 3.3GB after the update.

**Should I buy a laptop with soldered 8GB of RAM?**

Only if your use is light and you accept the ceiling. Soldered RAM cannot be upgraded later, so 8GB is what the machine will have for its whole life. If the same money buys a model with RAM slots, take the slots. The ASUS ExpertBook BM1 14, around $350, ships with 8GB and two SO-DIMM slots you can upgrade yourself.

**When do I still need 16GB?**

For new AAA games, serious photo or video editing, 3D work, and large data sets. Microsoft also requires 16GB for Copilot+ PCs, so any laptop sold with on-device AI features will have it. If you keep a machine for five years and can afford the step up, 16GB is still the safer buy.
