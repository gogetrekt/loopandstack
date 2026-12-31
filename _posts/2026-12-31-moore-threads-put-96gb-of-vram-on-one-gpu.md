---
title: "Moore Threads Put 96GB of VRAM on One GPU"
date: 2026-12-31 19:18:00 +0700
categories: [Hardware]
tags:
  - moore-threads
  - mtt-s180
  - gpu
  - vram
  - local-ai
  - rtx-5080
description: "Moore Threads unveiled the MTT S180 with 96GB of VRAM, six times an RTX 5080. The catch is in the bandwidth, the missing price, and the missing benchmarks."
author: elena
image:
  path: /assets/img/posts/moore-threads-mtt-s180-lead.svg
  alt: "Moore Threads MTT S180 Ex Oriente Lux edition, a white triple-fan card with Dunhuang artwork (Moore Threads)"
og_image: /assets/og/moore-threads-put-96gb-of-vram-on-one-gpu.png
faq:
  - q: "How much VRAM does the Moore Threads MTT S180 have?"
    a: "Moore Threads says 96GB, on a 768-bit interface with 920GB/s of memory bandwidth. That is three times the RTX 5090's 32GB and six times the RTX 5080's 16GB. The company has not named the memory type."
  - q: "Is the MTT S180 faster than an RTX 5080?"
    a: "Nobody outside Moore Threads knows yet. The company quotes 57.6 TFLOPS of rendering compute and showed games running without frame rates, resolutions, or settings. There are no independent benchmarks, no clock speeds, and no board power figure."
  - q: "How much does the MTT S180 cost and when can I buy one?"
    a: "Moore Threads announced neither a price nor a release date at the December 29 unveiling. Its regulatory filing the same day said the new products were still in customer discussions and had generated no sales revenue."
  - q: "Why does 96GB of VRAM matter for local AI?"
    a: "Capacity decides whether a model fits on the card at all. A 70B model needs roughly 140GB of weights at FP16, about 70GB at INT8, and about 35GB at 4-bit, before KV cache. On 96GB, the INT8 version fits with room to spare instead of spilling into system RAM."
---

Ninety-six gigabytes. On one desktop card, with three fans and a normal 16-pin power plug. Moore Threads unveiled the MTT S180 in Beijing on December 29, and I have been staring at that number since, because Nvidia sells you 16GB on an RTX 5080 and 32GB on its $1,999 flagship and acts like that is generosity.

Here is my honest read before the details: the capacity is the story, and it is a real one for local AI. The rest of the spec sheet says this is an RTX 5080-class card wearing a much bigger memory pool, not an RTX 5090 killer. And right now it is an unveiling, not a product you can buy. No price, no date, no independent benchmark. All three gaps matter.

## What Moore Threads actually showed

The S180 uses the Lushan GPU on Moore Threads' fifth-generation Huagang architecture, in a dual-die package. The company rates it at 57.6 TFLOPS of rendering compute and 920 TFLOPS of AI compute, though reports from the event disagree on whether that AI figure is dense or sparse, which is exactly the kind of detail a datasheet would settle.

Memory is 96GB across a combined 768-bit interface, good for 920GB/s. Moore Threads has not named the memory type. Do the arithmetic and you get roughly 9.6Gbps per pin, which points at LPDDR5X rather than the 30Gbps GDDR7 Nvidia uses. That is an inference from the numbers, not a confirmation, and I would like the company to just say it.

The rest reads like a proper gaming card. DirectX 12 Ultimate with DXR 1.1 ray tracing, Vulkan 1.4, OpenGL 4.6, dedicated Space Acceleration Cores for ray and path tracing, and MTAGR, the company's AI upscaling and frame generation, which it says works on Windows and Linux. The reference cooler is a triple-fan vapor chamber design with three DisplayPort outputs and one HDMI. There is also an Ex Oriente Lux collector's edition with Dunhuang artwork, which is the card in the lead photo and, credit where due, prettier than most of what the big two ship.

![Moore Threads presenting the MTT S180 specifications on stage at MDC 2026 in Beijing](/assets/img/posts/moore-threads-mtt-s180-stage.svg)
*The December 29 stage slide: 57.6 TFLOPS, 920 TFLOPS AI, 96GB, 920GB/s. Image: Moore Threads via TweakTown.*

On stage, [TweakTown reports](https://www.tweaktown.com/news/115491/moore-threads-unveils-mtt-s180-gaming-gpu-with-96gb-of-vram-triple-that-of-nvidias-rtx-5090/index.html), the card ran Cyberpunk 2077, Black Myth: Wukong, and Phantom Blade Zero. No frame rates. No resolutions. No settings. A game booting on stage tells you the drivers can start it, and not much else.

## The bandwidth gives the game away

This is the part the viral posts skipped. 920GB/s is slightly less than the RTX 5080's 960GB/s, and barely half the RTX 5090's 1,792GB/s. Capacity went up sixfold over the 5080. Bandwidth did not move.

![Chart comparing VRAM capacity and bandwidth for the MTT S180, RTX 5090, and RTX 5080](/assets/img/posts/moore-threads-mtt-s180-capacity.svg)
*Capacity is where the S180 laps the field. Bandwidth is where it does not. S180 figures are vendor claims.*

For gaming, that trade is mostly pointless. No current game needs 96GB, and the ones that chew through 16GB at 4K with path tracing are limited by compute and bandwidth long before capacity. If the S180 games like a 5080, gamers should buy whichever is cheaper and better supported, and today only one of those exists in stores.

For local AI, the trade flips. Token generation is largely a memory bandwidth exercise once the model fits, but fitting is the gate. A model that spills into system RAM over PCIe crawls, no matter how fast the GPU is. Capacity decides whether you are in the game at all.

## What 96GB buys a local model

Rough math, weights only, before KV cache and runtime overhead. A 70B model at FP16 needs about 140GB, so it does not fit even here. At INT8 it needs about 70GB, which fits with headroom for context. At 4-bit it needs about 35GB, which already fits on a 5090, and on the S180 you could run it alongside something else, or push context length until the KV cache eats the difference.

![Chart of rough weight memory for a 70B model at FP16, INT8, and 4-bit against the S180's 96GB](/assets/img/posts/moore-threads-mtt-s180-fits.svg)
*The INT8 row is the S180's whole pitch. On a 32GB card that model spills. Here it just loads.*

Moore Threads leaned into this on stage, claiming up to 7x faster prompt processing and 2.2x faster token generation than a masked 16GB card labelled "5X80" in DeepSeek-V4-Flash. Read that claim the way I do: a 16GB card running a model far beyond its memory is not a competitor, it is a straw man with a PCIe bottleneck. The comparison proves capacity matters, which we knew. It says nothing about how the S180 stacks up against a card that can also hold the model.

The software list is more encouraging. Reports from the event say the MUSA stack supports llama.cpp, vLLM, SGLang, and ONNX Runtime. If that support is real and current, the card slots into the tools local AI people actually use. If it is a slide, we will find out the first time someone outside the company tries to load a model. Moore Threads has a history here, and not a comforting one: the older MTT S80 launched with drivers that took a long time to become respectable. Hardware this ambitious lives or dies on that follow-through.

## The three missing numbers

Price first. 96GB of memory, whatever type it is, is not cheap, and a dual-die GPU is not cheap either. If this lands near RTX 5090 money, local AI builders will forgive a lot of driver roughness for triple the memory. If it lands at workstation money, it is a curiosity. Moore Threads gave no hint.

Power second. A single 16-pin connector caps the board at 600W in theory, but the actual draw decides whether this drops into a normal desktop or needs a PSU upgrade and a case with real airflow. Clock speeds are missing too, which is why the 57.6 TFLOPS figure floats without context.

Availability third, and this one is documented rather than guessed. [VideoCardz notes](https://videocardz.com/newz/chinas-moore-threads-announces-mtt-s180-gaming-gpu-with-96gb-of-vram) that Moore Threads' own regulatory filing dated December 29 says the newly announced products are still in discussions with customers and have yet to generate sales revenue. That is the company telling investors, in writing, that unveiling and shipping are different events. Expect China first, and do not hold your breath for Western retail.

The same announcement included a workstation sibling, the 192GB MTT X500. I am leaving it aside here because Moore Threads disclosed even less about it: no bandwidth, no compute, no power. Capacity without bandwidth is a headline, not a spec.

## My verdict, for now

I want this card to be real and reasonably priced, because Nvidia's VRAM rationing on consumer cards has needed a challenger for years, and 16GB on a flagship-adjacent card in 2026 is indefensible. Moore Threads just showed the alternative shape: modest bandwidth, enormous capacity, aimed squarely at the local AI crowd that Nvidia keeps pushing toward workstation pricing.

But wanting it is not reviewing it. Until someone independent runs games and models on retail silicon, with a price tag and a power meter attached, the S180 is a promising slide deck with a beautiful collector's edition. The number to watch is not 96. It is the first price, in yuan or dollars, and the first benchmark Moore Threads did not run itself.

## Frequently asked questions

**How much VRAM does the Moore Threads MTT S180 have?**

Moore Threads says 96GB, on a 768-bit interface with 920GB/s of memory bandwidth. That is three times the RTX 5090's 32GB and six times the RTX 5080's 16GB. The company has not named the memory type.

**Is the MTT S180 faster than an RTX 5080?**

Nobody outside Moore Threads knows yet. The company quotes 57.6 TFLOPS of rendering compute and showed games running without frame rates, resolutions, or settings. There are no independent benchmarks, no clock speeds, and no board power figure.

**How much does the MTT S180 cost and when can I buy one?**

Moore Threads announced neither a price nor a release date at the December 29 unveiling. Its regulatory filing the same day said the new products were still in customer discussions and had generated no sales revenue.

**Why does 96GB of VRAM matter for local AI?**

Capacity decides whether a model fits on the card at all. A 70B model needs roughly 140GB of weights at FP16, about 70GB at INT8, and about 35GB at 4-bit, before KV cache. On 96GB, the INT8 version fits with room to spare instead of spilling into system RAM.
