---
title: "dav1d 1.6 Makes AV1 Video Decode Up to 40% Faster"
date: 2026-12-28 13:58:00 +0700
categories: [Software, Linux]
tags:
  - dav1d
  - av1
  - videolan
  - vlc
  - ffmpeg
  - video
description: "dav1d 1.6.0 Concorde rewrites the AV1 decoder's thread scheduler. It is 40% faster at 64 threads, a few percent faster on normal machines, and much kinder to cheap ARM chips."
author: jonas
image:
  path: /assets/img/posts/dav1d-16-concorde-lead.svg
  alt: "The dav1d logo, with the VideoLAN cone in place of the a, above the words 1.6.0 Concorde (Logo: VideoLAN)"
og_image: /assets/og/dav1d-16-makes-av1-video-decode-up-to-40-faster.png
faq:
  - q: "How much faster is dav1d 1.6.0?"
    a: "In VideoLAN's own 1080p test, about 40% faster at 64 threads and about 12% faster at 32 threads, but only 2 to 3% faster at 4 or 8 threads. The gains grow with core count because the release mostly fixes how the decoder schedules work across many threads. Your machine and your clips will give different numbers."
  - q: "Which apps use dav1d?"
    a: "VLC, FFmpeg, the major browsers, and a lot of phones, according to VideoLAN. It is the software AV1 decoder those apps fall back to when your hardware cannot decode AV1 itself, so you benefit whenever the app or your distribution updates its bundled copy."
  - q: "Does dav1d 1.6.0 help on a cheap phone or TV?"
    a: "Yes, and arguably more than on a desktop. Reference frame prefetching in 10-bit motion compensation cut full decoding time by up to 31% on a Cortex-A55 and up to 24% on a Cortex-A53 in the project's tests with 4 threads. Those are the in-order cores inside budget phones and TVs."
  - q: "How do I get dav1d 1.6.0?"
    a: "Most people should just wait for it to arrive through their distribution, browser, VLC, or FFmpeg update, since dav1d is a library other software bundles. If you build from source, the 1.6.0 release is on VideoLAN's download server and builds with Meson and Ninja."
---

The headline number is real, and it is also not about you. VideoLAN [released dav1d 1.6.0 "Concorde" on December 26](https://jbkempf.com/blog/2026/dav1d-1.6.0/), and in the project's own 1080p test it decodes about 40% faster than 1.5.5. At 64 threads. If your machine has 4 or 8 threads, which is most of us, you get 2 to 3%.

I am not going to pretend that is a disappointment, because the interesting story here is the opposite of the headline. dav1d is the AV1 decoder inside VLC, FFmpeg, the major browsers, and a lot of phones. It is what plays AV1 video when your hardware cannot. A release that mostly fixes how it behaves on many-core machines, cuts its memory use, and quietly makes cheap ARM chips up to a third faster at 10-bit decoding is a better release than one chasing a benchmark. It just does not fit on a banner.

## The threads were waking each other up for nothing

Some history helps. dav1d originally had three separate ways to use threads, on frames, tiles, and filters, and you tuned them yourself. Version 1.0 merged all of that into one pool: each frame is cut into many small tasks, threads take the next ready one, and you only choose how many threads to give it.

The flaw was in the wakeups. In 1.5.5, every time a thread picked up a task, it woke another thread. That thread took the lock, checked the queue, usually found nothing to do, and went back to sleep. With 4 threads nobody cares. With 64, everyone spends their time fighting over the same lock instead of decoding. Speed almost stopped growing after 12 threads and actually went down after 32. Adding hardware made it slower, which is the kind of bug that makes you stare at a graph for a while.

Henrik Gramner, who wrote more than 100 of this release's 137 commits, reworked the scheduler to be mostly lock-free. A thread now wakes only when there is work for it, pending tasks sit in a lock-free stack, the per-frame mutex is gone, and memory ordering is explicit throughout. At 64 threads that means 20 times fewer context switches.

![Bar chart of dav1d 1.6.0 speed gains: 2 to 3 percent faster at 4 to 8 threads, about 12 percent at 32 threads, about 40 percent at 64 threads](/assets/img/posts/dav1d-16-thread-scaling.svg)
*VideoLAN's 1080p figures. The curve used to bend down after 32 threads; now it keeps climbing.*

So who actually feels this? Anyone decoding AV1 in software on a many-core box: a media server transcoding or thumbnailing a library, a workstation scrubbing AV1 timelines without hardware decode, a build machine running test suites. For the rest of us the 2 to 3% is free and welcome, and the real gift is elsewhere in the release.

## Two passes, and the serial one was carrying extra weight

Frame threading decodes each frame in two passes. Entropy decoding reads the bits and works out what is in every block; it needs the previous frame's result, so it is almost serial, and it is the bottleneck. Reconstruction creates the actual pixels and parallelizes happily across frames.

For no good reason, in VideoLAN's own words, the loop filter masks were being built in that serial first pass. In 1.6.0 they move to reconstruction, so the next frame can start earlier. Small change, and the more cores you have, the more it matters. A few rare scheduling bugs that could stall or deadlock the decoder also got fixed along the way, the sort of bug the project admits was not fun to find.

![Diagram showing loop filter masks moving from the entropy decoding pass in dav1d 1.5.5 to the reconstruction pass in 1.6.0](/assets/img/posts/dav1d-16-two-passes.svg)
*Moving work out of the serial pass is the oldest trick in parallel programming, and it still works.*

Memory got the same treatment. Between the two passes, dav1d has to remember every block, and it used to keep one full structure for every 4x4 block even when a single block covered a large part of the picture. Blocks are now packed back to back in 8, 16, or 24 bytes, which makes that buffer four times smaller; palettes, loop filter levels, and CDFs went on the same diet. Most of the memory is still the pictures themselves, so nobody is promising miracles, but measured peak memory drops 6 to 17% at 1080p, and less memory means fewer cache misses, worth another 2 to 3% on a Ryzen 7950X in the project's testing.

![Range chart of dav1d 1.6.0 peak memory savings: 6 to 17 percent less at 1080p, 4 to 13 percent at 4K, 2.5 to 11 percent at 8K](/assets/img/posts/dav1d-16-memory.svg)
*Peak memory saved with frame threading, measured by the project. The pictures themselves still dominate.*

## The part I care about is the cheap hardware

Here is the number I would put on the banner. On ARM64, Andreas Pastor added reference frame prefetching to 10-bit motion compensation for the small in-order cores, the Cortex-A53 and A55 that live inside a huge number of budget phones and TVs. In the project's tests with 4 threads, full decoding time dropped by up to 31% on an A55 and up to 24% on an A53, depending on the clip. That is not a function-level microbenchmark; that is the whole decode. On big cores you will barely notice, and that is exactly the point. The devices with no AV1 hardware decoder and no CPU headroom are the ones that needed dav1d most, and they just got a real upgrade.

The x86 side has a similar confession in it. Ronald S. Bultje removed the gather instructions from the AVX2 film grain code because gathers are so slow on many CPUs that the AVX2 path was losing to the older SSSE3 one. With plain loads, those functions run 2 to 3 times faster. Film grain is the synthetic noise AV1 adds back after decoding, so if your AV1 content uses it, this is your slice of the release. ARM64 film grain on big cores got faster too, and the decoder now skips CDEF and loop filtering entirely on frames that do not use them.

## Fixes, and a --help after eight years

The fix list is unglamorous and worth having: spatial layer output is now correct even without temporal delimiters, decoding errors are all reported with the right data properties, a high bit-depth crash on 32-bit x86 (mostly Windows) is gone, and a few out-of-bounds accesses with negative strides are closed. If you embed libdav1d with your own picture allocator, handing it different strides for similar pictures is now an error instead of an out-of-bounds access, and frames larger than the sequence header allows are rejected. And after eight years, the dav1d command line finally has a `--help`. I laughed, then I remembered how many tools I use daily that still do not.

VideoLAN is candid that most new work now goes into dav2d, the AV2 decoder, and that dav1d was described as being in maintenance mode. Then it shipped this. AV1 is going to be around for a very long time, and so, apparently, is the decoder that made it practical on hardware that never heard of it.

## When you actually get it

You almost certainly do not install dav1d yourself. It arrives inside other things: your distribution's packages, your browser, VLC, FFmpeg, and the apps that bundle them. [HandBrake 1.12](/posts/handbrake-112-finally-uses-your-amd-gpu/), for example, shipped last week with libdav1d 1.5.5, so its next release is where 1.6.0 would land. There is nothing to chase and no setting to flip; when your usual updates roll in, AV1 playback on weak hardware just gets a little less painful.

That is my favourite kind of open source release, honestly. No new format, no new interface, just a scheduler that stopped wasting everyone's time and a prefetch that respects cheap silicon. Concorde is a good name for it. The speed was never the point; arriving without the fuss was.

## Frequently asked questions

**How much faster is dav1d 1.6.0?**

In VideoLAN's own 1080p test, about 40% faster at 64 threads and about 12% faster at 32 threads, but only 2 to 3% faster at 4 or 8 threads. The gains grow with core count because the release mostly fixes how the decoder schedules work across many threads. Your machine and your clips will give different numbers.

**Which apps use dav1d?**

VLC, FFmpeg, the major browsers, and a lot of phones, according to VideoLAN. It is the software AV1 decoder those apps fall back to when your hardware cannot decode AV1 itself, so you benefit whenever the app or your distribution updates its bundled copy.

**Does dav1d 1.6.0 help on a cheap phone or TV?**

Yes, and arguably more than on a desktop. Reference frame prefetching in 10-bit motion compensation cut full decoding time by up to 31% on a Cortex-A55 and up to 24% on a Cortex-A53 in the project's tests with 4 threads. Those are the in-order cores inside budget phones and TVs.

**How do I get dav1d 1.6.0?**

Most people should just wait for it to arrive through their distribution, browser, VLC, or FFmpeg update, since dav1d is a library other software bundles. If you build from source, the 1.6.0 release is on VideoLAN's download server and builds with Meson and Ninja.
