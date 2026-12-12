---
title: "Samsung May Ditch Snapdragon for Good"
date: 2026-12-12 19:23:00 +0700
categories: [Mobile]
tags: [samsung, exynos, snapdragon, galaxy-s27, galaxy-s28, qualcomm, smartphone-chips]
description: "Flagship chip prices jumped over 20% this year, and Samsung spent 10.79 trillion won on phone processors in nine months. Exynos is suddenly a money decision, not just a benchmark one."
author: marcus
image:
  path: /assets/img/posts/samsung-exynos-snapdragon-lead.svg
  alt: "Samsung's Exynos 2600 chip standing on a Galaxy phone (Image: Samsung Semiconductor)"
og_image: /assets/og/samsung-may-ditch-snapdragon-for-good.png
faq:
  - q: "Is Samsung dropping Snapdragon from Galaxy phones?"
    a: "Not yet, and Samsung has announced nothing. Industry observers cited by MoneyToday expect Samsung to expand Exynos to higher-end Galaxy S28 models in 2028, with the Exynos 2800. The Galaxy S27 in early 2027 is still expected to split between Exynos 2700 and Snapdragon depending on model and region."
  - q: "Which chip will the Galaxy S27 Ultra use?"
    a: "Reports point to Snapdragon only. European import records list the S27 Pro and Ultra with Snapdragon chips, and a tipster claims an Exynos Ultra was dropped over foundry capacity and parts costs, not performance. Samsung has not confirmed the S27 lineup."
  - q: "Is Exynos faster than Snapdragon now?"
    a: "Not across the board. In independent Galaxy S26 testing, Snapdragon 8 Elite Gen 5 led Exynos 2600 by 16% in single-core CPU and 25% in 3DMark Wild Life, while multicore CPU and ray tracing were essentially tied. Samsung's internal Exynos 2700 numbers look stronger, but they are unverified and say nothing about sustained performance or power use."
  - q: "Will Exynos phones be cheaper?"
    a: "Do not count on a price cut. Wider Exynos use could help Samsung hold Galaxy prices steadier by keeping processor spending in-house, but memory prices rose 263% against last year's average and Exynos production on 2nm costs more too. The realistic hope is a smaller hike, not a cheaper phone."
---
Samsung may finally ditch Snapdragon in its Galaxy flagships, but if you are picturing next year's Galaxy S27 Ultra shipping with an Exynos chip, slow down. That phone will almost certainly still run Qualcomm silicon. The real shift is slower and, in my view, more interesting: Samsung now has a financial reason to make Exynos good enough to walk away from Qualcomm's price list.

South Korean outlet [MoneyToday](https://www.mt.co.kr/en/industry/2026/12/10/2026121014245639907) reports that industry observers expect Samsung to expand Exynos into higher-end Galaxy S28 models in 2028, powered by the Exynos 2800. [Android Police](https://www.androidpolice.com/samsung-could-entirely-phase-out-snapdragon-in-galaxy-phones-theres-good-reason-why/) framed it as a possible full phase-out. Samsung itself has announced nothing, and I want that clear up front. What changed is not a press release. It is the bill.

## The bill that changed Samsung's mind

[Counterpoint Research](https://counterpointresearch.com/en/reports/why-are-smartphone-soc-prices-rising-in-and-will-they-last) reported on December 10 that the latest flagship chips from Qualcomm and MediaTek cost more than 20% more than their predecessors, driven by higher wafer prices, more complex designs, and the move to 2nm manufacturing. Mid-range chips rose far less. Counterpoint expects global smartphone chip shipments to fall 20% this year while generative-AI chips grow about 5%, and it calls high flagship prices the likely new normal.

Inside Samsung, the numbers sting more. Its mobile division bought 10.7929 trillion won of mobile processors from January to September, 17.3% of all raw material purchases in its Device eXperience division, per Samsung's third-quarter report as cited by MoneyToday. Mobile memory prices surged 263% against last year's annual average over the same stretch, while overall mobile processor prices rose 8%. We covered the memory squeeze in [our look at why your next phone could cost 30% more](/posts/your-next-phone-could-cost-30-more/). The processor is now piling onto the same problem.

Here is the part I keep coming back to. Every Snapdragon Samsung buys sends money to a supplier whose prices just jumped by a fifth. Every Exynos keeps that spending inside Samsung, spreads design costs across more phones, and gives Samsung a credible alternative to wave at Qualcomm in negotiations. Samsung does not need Exynos to win every benchmark. It needs Exynos good enough that Qualcomm cannot name its price. That is a lower bar, and it is the one that matters.

## What the Galaxy S26 proved, and what it did not

Samsung launched the Galaxy S26 series on February 25 at $899 for the base model, $1,099 for the Plus, and $1,299 for the Ultra. The Ultra runs Snapdragon 8 Elite Gen 5 for Galaxy everywhere. The S26 and S26 Plus run Snapdragon in markets including the US, China, and Japan, and Exynos 2600 in Europe and many other regions.

The Exynos 2600 is no placeholder. It uses Samsung Foundry's 2nm GAA process against the Snapdragon's TSMC 3nm N3P, with a 10-core CPU (one Arm C1-Ultra at 3.8GHz, three C1-Pro at 3.25GHz, six at 2.75GHz), an Xclipse 960 GPU with up to 50% better ray tracing, a 113% NPU jump, and a Heat Path Block package that cuts thermal resistance by up to 16%. Qualcomm answers with two Oryon Prime cores at 4.6GHz, six performance cores at 3.62GHz, and the Adreno 840.

![Galaxy S26 Ultra phones lined up showing their camera arrays](/assets/img/posts/samsung-exynos-s26-ultra.svg){: width="350" }
*The Galaxy S26 Ultra, the one S26 model that runs Snapdragon in every market. (Image: Samsung)*

Independent testing tells a split story. In [Android Authority's head-to-head benchmarks](https://www.androidauthority.com/exynos-vs-snapdragon-galaxy-s26-benchmarks-3653459/), Snapdragon was 16% faster in Geekbench 6 single-core, the test that best predicts app-launch snap and emulator headroom, while multicore differed by about 1%. In 3DMark Wild Life Extreme, Snapdragon scored 25% faster. Then the stress test flipped it: the Exynos phone sustained 74.9% of its peak frame rate against Qualcomm's 53.8%, the two were level after roughly nine minutes, and in the Solar Bay ray-tracing test Exynos matched or slightly beat Snapdragon while holding its peak for three runs instead of one.

My read: Exynos 2600 loses the sprint and ties the marathon. For messaging, browsing, and most games you would struggle to tell the phones apart. For emulation and peak frame rates, Snapdragon still earns its premium. Samsung kept the Ultra on Snapdragon for a reason, and that reason has not vanished.

## The Galaxy S27 is the audition

The Exynos 2700, expected in the Galaxy S27 and S27 Plus in select markets early next year, is Samsung's attempt to close the sprint gap. A leaked die shot analyzed by SemiAnalysis suggests two prime cores instead of one, in a 1+4+1+4 layout led by an Arm C2-Ultra at up to 4.24GHz, plus an Xclipse 970 GPU, 24MB of system-level cache, LPDDR6 support, and Samsung's second-generation 2nm SF2P process.

The headline numbers come from Samsung's own testing, reported by Yonhap and ChosunBiz: around 13,000 in Geekbench 6.5 multicore against roughly 11,000 for the Snapdragon 8 Elite Extreme Gen 6 in a Xiaomi 18 Pro Max, about 20% ahead, with a 15% lead in Geekbench 7 and reported peak graphics gains near 20% that shrink to about 5% in basic 3D tests.

I am treating those as a claim, not a result. [Notebookcheck's report](https://www.notebookcheck.net/Samsung-Exynos-2700-reportedly-beats-flagship-Snapdragon-by-up-to-20-in-new-tests.1433421.0.html) notes the GPU benchmarks are unnamed and there are no power or sustained-performance figures. A chip that wins a 30-second test and throttles at minute three has beaten nothing a gamer cares about. What would convince me is boring data: 20-minute stress tests, watts, and modem efficiency on a real network.

![Qualcomm Snapdragon processor mounted on a circuit board](/assets/img/posts/samsung-exynos-snapdragon-chip.svg){: width="350" }
*Qualcomm's Snapdragon remains the chip to beat, and the chip whose price just rose over 20%. (Image: Qualcomm)*

The S27 Ultra shows the other obstacle. A tipster on the Korean forum Meeco claims Samsung engineers judged the Exynos 2700 capable of powering an Ultra, but Samsung Foundry could not supply enough extra chips, the parts budget was fixed, and an Exynos Ultra would have needed its own modems and mainboards on top of Snapdragon parts already bought. [That account is unverified](https://www.notebookcheck.net/Money-not-quality-keeps-the-Exynos-2700-out-of-the-Galaxy-S27-Ultra-tipster-claims.1459150.0.html), and European import records still list the S27 Pro and Ultra with Snapdragon. Still, the shape rings true. A second Ultra variant means a second supply chain, and supply chains are where good intentions go to die.

Qualcomm has its own questions to answer. Seoul Economic Daily reported in October that the Snapdragon 8 Elite Extreme Gen 6 exceeded Samsung's temperature thresholds in S27 Ultra testing, reportedly why Exynos was considered as a fallback. Qualcomm called the reports inaccurate. MoneyToday adds that some observers think Qualcomm could need about three years to fix root causes of recently reported design issues. I would not bet a purchase on either claim, but Samsung now has two reasons, price and reliability questions, to want its own chip ready.

## Why ditching Snapdragon for good is harder than it sounds

Exynos is not free. The 2nm transition that raised Qualcomm's prices raises Samsung's production costs too, a point MoneyToday makes directly. There is also an internal-pricing question: a June report based on a single tipster claimed Samsung LSI raised the Exynos 2600's unit price from $220 to $270, above a reported $230 for the Snapdragon 8 Elite Gen 5. I cannot verify those figures, so treat them as one source's claim. Even the possibility matters, though. If Samsung's chip division charges its phone division like a stranger, the savings shrink fast.

![Workers in cleanroom suits handling silicon wafers in a semiconductor fab](/assets/img/posts/samsung-exynos-fab.svg){: width="350" }
*Chip supply is a factory problem as much as a design problem: yields decide how many phones can ship with a given processor. (Photo: TSMC)*

Then there is the modem. Snapdragon integrates Qualcomm's X85 modem; Exynos 2600 uses an external one, which historically means more board space, more power draw, and more carrier certification work, especially in the US. That is much of why American buyers kept getting Snapdragon. An Exynos-only Galaxy line needs a modem that survives US carriers and weak-signal battery tests. Benchmarks do not answer that. Shipping phones do.

Volume cuts both ways as well. More Exynos spreads design costs and strengthens Samsung's hand, but Samsung Foundry must then produce flagship chips at Ultra scale, at stable yields, with no Qualcomm safety net if a node stumbles. The reported S27 Ultra capacity crunch previews that risk, and Samsung remembers the Galaxy S22 era, when 4nm yield and heat problems forced all-Snapdragon lineups. The 2028 timeline buys two generations to prove yield, thermals, and modem efficiency before betting the Ultra on it.

## What this means for your next Galaxy

Buying in 2027? Check which chip your region's model carries, and think twice before importing another market's variant. On S26 evidence, Exynos is fine for almost everyone and measurably weaker for emulation and peak gaming. Wait for independent sustained tests of the 2700, not internal leaks, before treating the chips as equals.

Buying in 2028? Watch whether the Exynos 2800 reaches the Ultra, whether US models finally go Exynos, and whether prices hold. Wider Exynos use could let Samsung absorb chip inflation instead of passing it on, but with memory up 263%, the realistic win is a smaller hike, not a cheaper phone.

My honest take: the regional chip lottery is the worst of all worlds. Two chips under one phone name means two performance profiles and endless arguments about which country got the good one. One credible Exynos in every Galaxy beats that mess. But credible is doing heavy lifting. Samsung earns the right to ditch Snapdragon by publishing sustained numbers, shipping a modem that does not punish your battery, and making enough chips that the Ultra is a choice, not a capacity accident.

We will know from Galaxy S27 reviews whether the 2700's internal 20% leads survive a warm phone and a stopwatch. If they do, the 2028 story stops being an observer's expectation and starts being a plan. Qualcomm should not dismiss that lightly. Neither should you.

## Frequently asked questions

**Is Samsung dropping Snapdragon from Galaxy phones?**

Not yet, and Samsung has announced nothing. Industry observers cited by MoneyToday expect Samsung to expand Exynos to higher-end Galaxy S28 models in 2028, with the Exynos 2800. The Galaxy S27 in early 2027 is still expected to split between Exynos 2700 and Snapdragon depending on model and region.

**Which chip will the Galaxy S27 Ultra use?**

Reports point to Snapdragon only. European import records list the S27 Pro and Ultra with Snapdragon chips, and a tipster claims an Exynos Ultra was dropped over foundry capacity and parts costs, not performance. Samsung has not confirmed the S27 lineup.

**Is Exynos faster than Snapdragon now?**

Not across the board. In independent Galaxy S26 testing, Snapdragon 8 Elite Gen 5 led Exynos 2600 by 16% in single-core CPU and 25% in 3DMark Wild Life, while multicore CPU and ray tracing were essentially tied. Samsung's internal Exynos 2700 numbers look stronger, but they are unverified and say nothing about sustained performance or power use.

**Will Exynos phones be cheaper?**

Do not count on a price cut. Wider Exynos use could help Samsung hold Galaxy prices steadier by keeping processor spending in-house, but memory prices rose 263% against last year's average and Exynos production on 2nm costs more too. The realistic hope is a smaller hike, not a cheaper phone.
