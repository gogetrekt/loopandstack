---
title: "SK hynix Is Already Mass-Producing HBM4E"
date: 2026-12-28 20:08:00 +0700
categories: [Hardware]
tags:
  - sk-hynix
  - hbm4e
  - hbm
  - ai-chips
  - memory
  - samsung
  - micron
description: "SK hynix started HBM4E mass production on December 27, months early. The catch is in its own wording: the 8-High 32GB stacks are for customer qualification, not volume shipments."
author: elena
image:
  path: /assets/img/posts/sk-hynix-hbm4e-lead.svg
  alt: "An SK hynix HBM4E memory package standing next to its gold base die (Image: SK hynix)"
og_image: /assets/og/sk-hynix-is-already-mass-producing-hbm4e.png
faq:
  - q: "Has SK hynix really started HBM4E mass production?"
    a: "Yes, by its own definition. SK hynix announced on December 27, 2026 that it completed HBM4E development and started mass production of the 8-High 32GB version. The company also says the early output supplies production-grade units for customer qualification, and it named no customer, volume, price, or shipment date."
  - q: "What are the SK hynix HBM4E specs?"
    a: "The 8-High stack holds 32GB from eight 32Gb DRAM dies on SK hynix's sixth-generation 10nm-class 1c process, over a 12nm base die, in Advanced MR-MUF packaging. SK hynix claims speeds over 16Gbps per pin and more than 20% better power efficiency than HBM4. Those are company figures, not independent test results."
  - q: "Why 8-High instead of the 12-High 48GB version?"
    a: "SK hynix sampled the 12-High 48GB part in June 2026 but says customer requirements are shifting toward the 8-High 32GB stack, as more efficient AI system designs raise demand for the number of HBM cubes per accelerator. It plans to supply both configurations, plus custom HBM for key customers."
  - q: "When will HBM4E show up in AI accelerators you can rent?"
    a: "Not soon. Customers still have to qualify the part in their own systems, Samsung plans its own HBM4E production in the first half of 2027, and Omdia analyst M.S. Song told Reuters that actual volume production depends on Nvidia's later Rubin Ultra timing, likely as early as the second half of 2027."
---

SK hynix says it is [already mass-producing HBM4E](https://www.prnewswire.com/news-releases/sk-hynix-completes-development-and-begins-mass-production-of-hbm4e-302975041.html), the next generation of the stacked memory that sits beside AI accelerators. It announced that on December 27, months ahead of the 2027 start everyone was working from, and a full quarter before Samsung's reported March target.

I believe the announcement. I just think the most honest words in it are not "mass production." They are "for qualification." SK hynix's own president of AI infrastructure, Justin Kim, said starting early lets the company "supply production-grade units for qualification to multiple global customers." That is a real head start, and it is also a queue. The customers still have to test these stacks in their own systems and approve them before volume orders mean anything.

## The smaller stack is the actual news

The part entering production is the 8-High version: eight DRAM dies of 32Gb each, for 32GB per stack. That surprised me more than the date. SK hynix has been sampling a taller 12-High 48GB HBM4E since June, the configuration everyone assumed would lead. Instead the shorter one got to the production line first, because, in the company's telling, customer requirements shifted under it.

Its reasoning is worth taking seriously. As AI system designs get more efficient, accelerators want more HBM cubes around the processor rather than ever taller ones. More cubes means more bandwidth, since each stack brings its own wide interface, and a system can spread capacity across stacks instead of piling it into one tower. An 8-High stack also uses a third fewer DRAM dies than a 12-High, which matters when dies are the scarce thing. I would add, because SK hynix does not, that fewer layers generally means an easier stack to build and cool. It says it prepared the 8-High in parallel with the 12-High samples, which is either good foresight or a good story told after the fact. Probably some of both.

![Diagram comparing an 8-High HBM4E stack at 32GB, now in production, with a 12-High stack at 48GB, sampled since June](/assets/img/posts/sk-hynix-hbm4e-stacks.svg)
*Same 32Gb dies, different tower height. The shorter one reached production first.*

The dies themselves are the quiet upgrade. HBM4 used 24Gb dies in SK hynix's parts; HBM4E moves to 32Gb dies on its sixth-generation 10nm-class process, called 1c. That is a third more capacity per layer before you stack anything. Under the tower sits a 12nm base die, the chip that talks to the processor, and SK hynix made a point of choosing a mature process there for supply stability rather than chasing the smallest node. Samsung, for contrast, built its HBM4E samples on a 4nm logic base die from its own foundry. Two different bets: SK hynix on manufacturability, Samsung on logic density. We will not know which was right until yields and volumes show up in earnings calls, and neither company publishes those numbers cleanly.

## Over 16Gbps, and other company figures

On speed, SK hynix claims over 16Gbps per pin and more than 20% better power efficiency than HBM4. Both numbers come from the company, and its release carries the usual disclaimer that nothing in it was independently verified. Treat them as a spec sheet, not a benchmark.

Still, the comparison is instructive because nobody is running away with this. Micron told investors on December 17 that its HBM4E is sampling with multiple customers, at up to 16Gbps per pin. Samsung's samples, shipping since May 29, run 14Gbps per pin stable and scale to 16. So on paper the three are within a rounding error of each other, and SK hynix's "over 16" is as much a press release adjective as a measurement. If the interface stays at HBM4's 2,048 bits, 16Gbps per pin works out to roughly 4TB/s per stack, double the JEDEC HBM4 baseline. That math is mine, not a vendor claim, and real sustained bandwidth in a shipping accelerator will be lower.

![Bar chart of claimed HBM4E pin speeds: SK hynix over 16Gbps, Micron up to 16, Samsung 14 stable scaling to 16](/assets/img/posts/sk-hynix-hbm4e-pin-speeds.svg)
*Claimed pin speeds from each company. The race is in production dates, not raw speed.*

## What "mass production" does not mean yet

Here is what the announcement does not contain: a customer name, a volume, a price, or a shipment date. Reports tying this output to a specific Nvidia platform go beyond what SK hynix said, and I am not going to repeat them as fact. [Reuters quoted Omdia analyst M.S. Song](https://cpanel.mwcradio.com/news/articles/2026/dec/27/sk-hynix-starts-hbm4e-chip-production-as-samsung-rivalry-intensifies/1564499/?refer-section=business) reading the move as commercial samples for multiple customers rather than large-volume shipments, with actual volume depending on the timing of Nvidia's later Rubin Ultra, likely as early as the second half of 2027. Song also expects Samsung's HBM shipments to be comparable to SK hynix's next year, which tells you how much ground Samsung has made up. It was first to mass-produce HBM4 in February and first to ship HBM4E samples in May. SK hynix, the longtime HBM leader, is defending a lead that has clearly narrowed.

![Timeline of HBM4E milestones from Samsung samples in May 2026 to expected volume in the second half of 2027](/assets/img/posts/sk-hynix-hbm4e-timeline.svg)
*Everybody sampled in 2026. Volume is a late 2027 question.*

None of this makes the announcement empty. Qualification is the long pole in this business. A memory stack that customers can test in production-grade form in December can be approved, designed in, and ready when the accelerator schedule firms up. A stack still in sampling cannot. SK hynix bought itself that position a quarter early, with the configuration customers apparently asked for. That is a genuinely good move, dressed in slightly bigger words than it needed.

## Does any of this help your RAM prices?

No, and I am sorry, because I know that is the question most of you actually have. HBM4E production consumes the same wafer capacity that could make ordinary DRAM, and [Micron said earlier this month](/posts/micron-says-ram-gets-tighter-in-2027-ssds-wont/) that each HBM generation eats more wafer per bit than the last. Micron also says its HBM for calendar 2027 is already sold out with pricing finalized. So the AI memory race speeding up is, for PC buyers, the shortage continuing on schedule.

What I will be watching is narrower: whether SK hynix names a customer or a volume in its next earnings, and whether Samsung answers with its own production date pulled forward from the first half of 2027. Until one of those happens, the honest summary is the boring one. The best HBM4E stack in the world is currently being made so that a handful of very large customers can decide if they want it.

## Frequently asked questions

**Has SK hynix really started HBM4E mass production?**

Yes, by its own definition. SK hynix announced on December 27, 2026 that it completed HBM4E development and started mass production of the 8-High 32GB version. The company also says the early output supplies production-grade units for customer qualification, and it named no customer, volume, price, or shipment date.

**What are the SK hynix HBM4E specs?**

The 8-High stack holds 32GB from eight 32Gb DRAM dies on SK hynix's sixth-generation 10nm-class 1c process, over a 12nm base die, in Advanced MR-MUF packaging. SK hynix claims speeds over 16Gbps per pin and more than 20% better power efficiency than HBM4. Those are company figures, not independent test results.

**Why 8-High instead of the 12-High 48GB version?**

SK hynix sampled the 12-High 48GB part in June 2026 but says customer requirements are shifting toward the 8-High 32GB stack, as more efficient AI system designs raise demand for the number of HBM cubes per accelerator. It plans to supply both configurations, plus custom HBM for key customers.

**When will HBM4E show up in AI accelerators you can rent?**

Not soon. Customers still have to qualify the part in their own systems, Samsung plans its own HBM4E production in the first half of 2027, and Omdia analyst M.S. Song told Reuters that actual volume production depends on Nvidia's later Rubin Ultra timing, likely as early as the second half of 2027.
