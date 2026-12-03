---
title: "AMD and Intel Just Redrew the Budget CPU Map"
date: 2026-12-03 19:59:00 +0700
categories: [Hardware]
tags: [amd, intel, ryzen, budget-cpu, am5, wildcat-lake]
description: "AMD's seven new Ryzen 8000 chips and Intel's budget laptop push redraw the cheap end of the CPU market. The twist: almost none of it is new silicon, and the prices are not set yet."
author: elena
image:
  path: /assets/img/posts/budget-cpu-ryzen-lead.svg
  alt: "An AMD Ryzen processor (Photo: Fritzchens Fritz / Wikimedia Commons)"
og_image: /assets/og/amd-and-intel-just-redrew-the-budget-cpu-map.png
faq:
  - q: "Are the new Ryzen 8000 CPUs actually new?"
    a: "No, not really. The seven chips AMD added on December 2 use the same Zen 4 Phoenix silicon as the 2024 Ryzen 8000G series, with clocks trimmed by 100MHz. They are new model numbers and new options at the bottom of the AM5 stack, not a new architecture."
  - q: "Do the new Ryzen 8000 chips qualify as Copilot+ PCs?"
    a: "No. The three models with an NPU top out at 16 TOPS, well below the 40 TOPS Microsoft requires for Copilot+ PC status. The NPU helps with light local AI tasks, not the full Copilot+ feature set."
  - q: "Should I buy a Ryzen 5 8400F or wait for the new 8395F?"
    a: "Buy the 8400F if you need a CPU now. It is the same class of chip, it is in stock at around $118 in the US, and AMD has not announced a price or a release date for the 8395F. The new chip is 100MHz slower than the 8400F, so there is nothing to wait for unless it lands cheaper."
  - q: "What is Intel Wildcat Lake, and is it in laptops yet?"
    a: "Wildcat Lake is the codename for Intel Core Series 3, Intel's budget laptop chip family on its 18A process, launched in April 2026. It is reaching real machines now, including the Lenovo ThinkBook 14x Gen 2, the Vaio F14, and Samsung's Galaxy Book6 14-inch, which starts at Rs 74,990 in India."
---

Both CPU makers just redrew the budget map in the same week, and neither of them did it with new silicon. AMD quietly added seven Ryzen 8000 desktop chips built on three-year-old Zen 4, and Intel's budget laptop chips are finally showing up in machines you can actually buy. I have spent years watching launch season, and this one has a pattern worth naming: the cheap end of the market is now last generation's silicon with a fresh sticker on it. That is not necessarily bad news. It is only bad news if you pay launch prices for it.

Here is the short version. If you are building a budget PC this month, buy the chip that is already on shelves at its real street price, not the new badge. The Ryzen 5 8400F is sitting at about $118 in the US right now, and Intel's Core Ultra 5 225F is listed at $129.99 on Amazon. The new chips AMD just announced have no prices and no release date yet, and one of them is literally 100MHz slower than the chip it replaces. The map changed. Your shopping list should not, at least not yet.

## AMD's seven new chips are a 2024 rerun

AMD added the chips to its product pages on December 2, with no keynote, no press release fanfare, and no prices. Seven consumer models, plus matching PRO versions for business machines. Every one of them is Zen 4, the architecture from the original Ryzen 8000G launch in January 2024, built on the Phoenix mobile silicon AMD has been reusing ever since.

The top of the pile is the Ryzen 7 8695G: eight cores, sixteen threads, up to 5.0GHz, Radeon 780M graphics, and a 16 TOPS NPU, all at 65 watts. [HotHardware's breakdown](https://hothardware.com/news/amd-socket-am5-ryzen-8000-desktop-cpus) puts it plainly: it is a Ryzen 7 8700G with 100MHz shaved off the CPU and GPU clocks. Below it sit the six-core Ryzen 5 8595G with Radeon 760M graphics and the Ryzen 5 8495G with Radeon 740M, plus 35-watt GE versions of both for small and quiet machines. The only quad-core in the group is the Ryzen 3 8295GE, also at 35 watts. Two F models, the Ryzen 7 8695F and Ryzen 5 8395F, drop the integrated graphics entirely for builds that already have a graphics card.

Three of the seven carry an NPU, and this is where I want to stop anyone from getting excited. The NPU tops out at 16 TOPS, which sounds like an AI feature until you remember Microsoft's Copilot+ bar is 40 TOPS. These chips will run light local AI tasks. They will not unlock Copilot+ features, and AMD is not pretending otherwise. If a retailer listing ever calls one of these a Copilot+ CPU, that listing is wrong.

What about prices? AMD has not announced any. Retailer listings spotted before the announcement put the Ryzen 5 8395F at $155 and the Ryzen 7 8695F at $217 to $240. Treat those as early listings, not street prices, because the chips are not at retail yet and early listings for recycled silicon have a habit of starting high and drifting down.

| Chip | Cores / threads | Graphics | TDP |
| --- | --- | --- | --- |
| Ryzen 7 8695G | 8 / 16 | Radeon 780M | 65W |
| Ryzen 5 8595G | 6 / 12 | Radeon 760M | 65W |
| Ryzen 5 8495G | 6 / 12 | Radeon 740M | 65W |
| Ryzen 5 8495GE | 6 / 12 | Radeon 740M | 35W |
| Ryzen 3 8295GE | 4 / 8 | Radeon 740M | 35W |
| Ryzen 7 8695F | 8 / 16 | None | 65W |
| Ryzen 5 8395F | 6 / 12 | None | 65W |

The honest read is that AMD is filling gaps, not breaking ground. The AM5 socket now has a cheap chip for every shape of budget build: an eight-core APU, a six-core APU, a 35-watt chip for a fanless box, a four-core chip for an office machine, and two graphics-free chips for a gaming rig with a real GPU. That is a useful lineup. It is also, chip for chip, the lineup AMD already sold you in 2024 with the clocks turned down a notch.

## Intel's budget play is the same trick, plus a real laptop chip

Intel has been running the same play on the desktop side for longer. Its Core 5 120 and 120F, launched in the third quarter of 2025, are the old Core i5-12400 with a new name and a 4.5GHz boost, six cores and twelve threads on the LGA 1700 socket. [Notebookcheck's report](https://www.notebookcheck.net/Intel-Core-5-120-Recycled-six-core-chip-priced-above-newer-Intel-options.1076858.0.html) caught the absurd part: early retailer listings priced the 120F at about $217, roughly double the street price of the i5-12400F it rebadges, which was selling for just under $110. Intel's own recommended price is $196. Either way, you would be paying new-chip money for a 2022 chip.

![Front and back of an Intel Core i7 processor](/assets/img/posts/budget-cpu-intel-12700kf.svg){: width="350" }
*An Intel Core i7-12700KF (Photo: Jacek Halicki / Wikimedia Commons)*

The more interesting Intel story is on laptops, where the company actually has new budget silicon. Core Series 3, codenamed Wildcat Lake, launched in April 2026 on Intel's 18A process. It tops out at six cores, two performance cores plus four low-power efficiency cores, with a small Xe3 graphics unit and a 17 TOPS NPU. Intel said at launch to expect more than 70 partner designs during 2026, and the second half of the year is when they started landing. Lenovo's ThinkBook 14x Gen 2 is on sale in the UK now and reaches the US in January from $999. The Vaio F14 went on sale in Japan on November 27, Dynabook's M6 follows in early December, and Samsung's Galaxy Book6 14-inch, announced November 30, starts at Rs 74,990 in India with a Core 3 304 and 8GB of memory. Dell's XPS 13 with a Core 5 320 starts at ₹79,990.

Wildcat Lake is a genuine new chip at the bottom of Intel's stack, which makes it the exception in this story rather than the rule. But notice the prices. The ThinkBook starts above £1,100 in the UK, and the Galaxy Book6's base model ships with 8GB of RAM. Budget laptops are not getting cheaper, because the chip is only one line on the bill.

## The CPU is not what makes a budget PC expensive anymore

This is the part of the map that actually changed, and neither vendor is advertising it. Memory prices roughly doubled in 2026, and the squeeze is the reason [8GB is the default on budget PCs again](/posts/8gb-is-the-new-normal-for-budget-pcs/). When I look at a budget build today, the RAM and the storage decide the price more than the processor does. A $118 CPU next to a $150 memory kit is a different machine than the same CPU next to a $60 kit, and no amount of rebadging fixes that.

That is why I keep coming back to the same advice. Buy the chip that is in stock at a price you can verify today. The Ryzen 5 8400F at around $118 and the 8600G at around $184, both checked against [US listings on December 3](https://www.pgrid.app/us/advice/compare-am5-cpus), are real prices for real chips. The Ryzen 5 9600X, a faster Zen 5 part, is selling for £149.99 in the UK, which tells you how little room AMD's new-old chips have to maneuver on price. On the Intel side, the Core Ultra 5 225F at $129.99 is a ten-core Arrow Lake part with four efficiency cores, and it undercuts the rebadged Core 5 120F's recommended price by a third while being a newer chip. That is the kind of comparison that makes the new badges look silly.

The new Ryzen 8000 chips will make sense the day their street prices land below the chips they mirror. The 8395F needs to beat $118, not $155, and the 8695G needs to beat the 8700G's street price, not its 2024 launch price. Until then they are placeholders, and placeholders do not belong in a build list.

If you are buying a laptop instead, Wildcat Lake machines are worth a look, but check the memory before anything else. A budget laptop with soldered 8GB is a machine with an expiry date, and [the mini PC we covered this week](/posts/this-mini-pc-costs-less-than-a-phone/) shows the same trap in desktop form. The chip inside matters less than whether you can upgrade around it later.

So yes, the map is redrawn. AMD now covers every budget niche on AM5, Intel has a real budget laptop chip in real laptops, and both companies are happy to sell you yesterday's silicon under today's names. That is fine, as long as you pay yesterday's prices for it. The moment a renamed chip costs more than the original, walk past it and buy the original.

## Frequently asked questions

**Are the new Ryzen 8000 CPUs actually new?**

No, not really. The seven chips AMD added on December 2 use the same Zen 4 Phoenix silicon as the 2024 Ryzen 8000G series, with clocks trimmed by 100MHz. They are new model numbers and new options at the bottom of the AM5 stack, not a new architecture.

**Do the new Ryzen 8000 chips qualify as Copilot+ PCs?**

No. The three models with an NPU top out at 16 TOPS, well below the 40 TOPS Microsoft requires for Copilot+ PC status. The NPU helps with light local AI tasks, not the full Copilot+ feature set.

**Should I buy a Ryzen 5 8400F or wait for the new 8395F?**

Buy the 8400F if you need a CPU now. It is the same class of chip, it is in stock at around $118 in the US, and AMD has not announced a price or a release date for the 8395F. The new chip is 100MHz slower than the 8400F, so there is nothing to wait for unless it lands cheaper.

**What is Intel Wildcat Lake, and is it in laptops yet?**

Wildcat Lake is the codename for Intel Core Series 3, Intel's budget laptop chip family on its 18A process, launched in April 2026. It is reaching real machines now, including the Lenovo ThinkBook 14x Gen 2, the Vaio F14, and Samsung's Galaxy Book6 14-inch, which starts at Rs 74,990 in India.
