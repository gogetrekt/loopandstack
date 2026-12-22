---
title: "HandBrake 1.12 Finally Uses Your AMD GPU"
date: 2026-12-22 19:59:49 +0700
categories: [Software]
tags:
  - handbrake
  - amd-vcn
  - video-encoding
  - nvenc
  - intel-qsv
description: "HandBrake 1.12 adds experimental AMD VCN hardware decoding, Blackwell NVENC 10-bit H.264, Intel QSV VP9, and 11 audio filters. Here is who should upgrade now."
author: daniel
image:
  path: /assets/img/posts/handbrake-112-amd-gpu-lead.svg
  alt: "HandBrake's preset list open over the main window, with the Presets, Preview, Queue, and Activity buttons above it (Screenshot: HandBrake)"
og_image: /assets/og/handbrake-112-finally-uses-your-amd-gpu.png
faq:
  - q: "What is new for AMD GPUs in HandBrake 1.12?"
    a: "Experimental AMD VCN hardware decoding. HandBrake could already encode with VCN on Radeon RX 6000, RX 7000, and RX 9000 series cards, but decoding still fell to the CPU. Version 1.12.0, released December 20, 2026, is the first release that tries to move that decode work onto the AMD GPU, and the project labels it experimental."
  - q: "Should I turn on AMD VCN decoding for a big queue?"
    a: "Not yet. Test it on one short clip first, with the same preset you normally use, and check the output for sync problems or visual glitches before trusting it with a library. The release notes publish no speed or stability numbers for the new decoder, so your own files are the only benchmark that counts."
  - q: "What do NVIDIA and Intel users get in HandBrake 1.12?"
    a: "NVIDIA Blackwell owners get an NVENC H.264 10-bit (High10) hardware encoder and a ready-made AV1 NVENC 2160p 4K preset. Intel users get a Quick Sync Video VP9 hardware encoder, a VP9 QSV 1080p30 preset, and generally improved QSV encoding and decoding support."
  - q: "What should I do before upgrading to HandBrake 1.12?"
    a: "Clear any pending encodes from the queue and back up your custom presets and app preferences, because they may not be compatible with the new version. On Windows, install Microsoft .NET Desktop Runtime 10.0 first. On Linux, Flathub already carries 1.12, while the Ubuntu 26.10 repositories still offer 1.11.2."
---

HandBrake 1.12.0 landed on December 20, its first release since June, and the line I keep coming back to in the [release notes](https://github.com/HandBrake/HandBrake/releases/tag/1.12.0) is a short one: AMD VCN hardware decoding, experimental. That word in brackets is doing real work, and it is also why this update is more interesting than the usual encoder bump.

To be fair to the headline, your AMD GPU was not sitting idle before. HandBrake has supported VCN hardware encoding on Radeon RX 6000, RX 7000, and RX 9000 series cards for a while, and 1.11 even added an AV1 VCN 2160p 4K preset for the 9000 series. What it could not do was decode on the GPU. The project's own [AMD VCN documentation](https://handbrake.fr/docs/en/latest/technical/video-vcn.html) still says, in plain language, that HandBrake supports the VCN encoder but does not support the hardware decoder, so your CPU handled decoding, filters, audio, subtitles, and muxing while the GPU encoded. Version 1.12 is the first attempt to close that gap.

My take: upgrade now, but treat the AMD decoder as a test feature for a week or two. The rest of 1.12, especially the audio work, is ready for daily use today.

![What HandBrake 1.12 adds by GPU vendor: AMD VCN decoding, NVIDIA NVENC 10-bit H.264, Intel QSV VP9, plus 11 audio filters](/assets/img/posts/handbrake-112-gpu-matrix.svg)
*The whole release on one card. Note the word experimental next to AMD. That is the project being honest, not modest.*

## Why decoding was the missing half

Hardware encoding gets the glory because it is the slow, hot part of a transcode. But a pipeline is only as fast as its slowest stage. If your CPU is decoding a 4K source, running filters, and feeding frames to a GPU encoder that keeps waiting for work, you see exactly what the HandBrake docs describe: high CPU use even with VCN encoding on, and a GPU that never quite stretches its legs. On a lower-end or older CPU, the docs flatly call the CPU a bottleneck.

That is the problem experimental VCN decoding aims at. If it works well on your card and your files, the CPU load drops and the encoder gets fed more consistently. If it does not, you get the usual experimental-feature failure modes: glitches, sync drift, or a job that dies halfway through a queue you left running overnight.

Here is the honest limit of what anyone can tell you today. The release notes publish no speed figures, no list of tested cards beyond the existing VCN support range, and no stability claims. Anyone quoting you a percentage speedup for AMD decoding in 1.12 is guessing. So run the only test that matters: pick a five-minute clip you know well, encode it with your normal preset, then encode it again with hardware decoding on, and compare the time, the activity log, and the picture. One clip, ten minutes, and you know more than any changelog can tell you.

## NVIDIA and Intel get finished features, AMD gets a promise

The other two GPU additions arrive without the experimental label, and they are narrower but complete. NVIDIA Blackwell owners get an NVENC H.264 10-bit (High10) hardware encoder, plus an AV1 NVENC 2160p 4K preset so you do not have to build one yourself. Windows also gains NVENC and NVDEC support on NVIDIA ARM devices. Intel users get a Quick Sync Video VP9 hardware encoder, a VP9 QSV 1080p30 preset, and what the notes call improved QSV encoding and decoding support across the board.

I will not pretend these change most people's lives. High10 H.264 is a niche inside a niche, and VP9 hardware encoding mostly matters if you produce WebM for the web. But they are done, shipping features, while AMD decoding is a first draft. That asymmetry is worth knowing before you rebuild a workflow around any of the three.

![HandBrake's Video tab showing the video encoder, framerate, and constant quality settings](/assets/img/posts/handbrake-112-video-tab.svg)
*The Video tab is where the new hardware encoders show up. If your GPU option is missing, check the VCN or NVENC toggle in Preferences first (Screenshot: HandBrake).*

## The audio filters are the part you will actually use

Quietly, this is an audio release wearing a GPU headline. HandBrake 1.12 adds 11 audio filters: Declick, Declip, FFT Denoiser, NLMeans Denoiser, Noise Gate, Compressor, Limiter, Dialogue Enhance, Headphone Crossfeed, Stereo Widening, and Loudness Normalization. On Windows and Mac, you can now select audio filters per track, and both platforms get a redesigned Filters tab to hold the longer list.

Think about the rips sitting in your library right now. The film where dialogue is buried and explosions take the roof off. The old recording with clicks and hiss. The episode that is half the volume of the one before it. Dialogue Enhance plus Loudness Normalization, or a gentle Compressor and Limiter pair, fixes those inside the same encode pass instead of sending you off to an audio editor and a remux. For my money, that is the feature most people will still be using in six months, long after the GPU novelty wears off.

There is repair work underneath, too. Audio sync issues are fixed, a bug that left trailing audio frames unencoded is gone, the FFmpeg AAC encoder now allows 6.1 and 7.1 mixdowns, and new 3.0, 4.0, and quadrophonic mixdowns join the list. On the video side you get a BM3D denoiser and a Deband filter for grainy sources and banded skies, stereo 3D and spherical video metadata passthrough, and one change worth noting if you encode x265: the MCSTF filter is now disabled by default, and you re-enable it with the `mcstf=1` option.

Under the hood, the bundled libraries move to FFmpeg 9.1, x265 4.4, SVT-AV1 4.3.1, libdav1d 1.5.5, AMF 1.5.3 for AMD encoding, and oneVPL 2.17.0 for Intel QSV. Linux users also get the advanced options UI for every encoder, which closes a long-standing gap with the Windows build, plus a warning when a custom temporary directory is unavailable. Mac users on macOS 27 or later get VideoToolbox Constant Quality Factor rate control. If you feed a home server with HandBrake and play the results back through something like [LibreELEC Hades](/posts/libreelec-hades-brings-dolby-vision-to-pcs/), this is the kind of release that makes the whole chain a little less annoying.

![HandBrake's Summary tab showing format, tracks, filters, and a preview frame](/assets/img/posts/handbrake-112-summary-tab.svg)
*Check the Summary tab before you start a long queue. It shows the format, tracks, and active filters at a glance (Screenshot: HandBrake).*

## Upgrade in the right order

The project's upgrade notice is short and worth following literally:

1. Finish or clear any pending encodes in the queue. Do not upgrade mid-queue.
2. Back up your custom presets and app preferences. The notes warn they may not be compatible with the new version, and rebuilding a tuned preset from memory is nobody's idea of fun.
3. On Windows, install Microsoft .NET Desktop Runtime 10.0 first, choosing the x64 or Arm64 build that matches your machine.
4. Get 1.12 from the official site or GitHub. On Linux, [Flathub already has it](https://www.omgubuntu.co.uk/2026/12/handbrake-1-12-update), while the Ubuntu 26.10 repositories still carry 1.11.2. If you install through Ubuntu's App Center, use the Debian filter, because the unofficial HandBrake snap there has not been updated in six years.
5. Encode one short test file before you queue anything big, especially if you plan to try AMD hardware decoding.

That last step is my addition, not the project's, and I would not skip it. Experimental means the developers want your bug reports, which is a fair deal for free software. It does not mean your overnight batch is a good test subject.

So, should you upgrade? Yes. The audio filters, the sync fixes, and the library updates justify it on their own, and Blackwell and Intel owners get finished new encoders. AMD owners get something potentially bigger and definitely less proven: the first real attempt at letting the GPU handle both ends of the transcode. Try it on a clip, keep your presets backed up, and let the queue wait until your test comes back clean.

## Frequently asked questions

**What is new for AMD GPUs in HandBrake 1.12?**

Experimental AMD VCN hardware decoding. HandBrake could already encode with VCN on Radeon RX 6000, RX 7000, and RX 9000 series cards, but decoding still fell to the CPU. Version 1.12.0, released December 20, 2026, is the first release that tries to move that decode work onto the AMD GPU, and the project labels it experimental.

**Should I turn on AMD VCN decoding for a big queue?**

Not yet. Test it on one short clip first, with the same preset you normally use, and check the output for sync problems or visual glitches before trusting it with a library. The release notes publish no speed or stability numbers for the new decoder, so your own files are the only benchmark that counts.

**What do NVIDIA and Intel users get in HandBrake 1.12?**

NVIDIA Blackwell owners get an NVENC H.264 10-bit (High10) hardware encoder and a ready-made AV1 NVENC 2160p 4K preset. Intel users get a Quick Sync Video VP9 hardware encoder, a VP9 QSV 1080p30 preset, and generally improved QSV encoding and decoding support.

**What should I do before upgrading to HandBrake 1.12?**

Clear any pending encodes from the queue and back up your custom presets and app preferences, because they may not be compatible with the new version. On Windows, install Microsoft .NET Desktop Runtime 10.0 first. On Linux, Flathub already carries 1.12, while the Ubuntu 26.10 repositories still offer 1.11.2.
