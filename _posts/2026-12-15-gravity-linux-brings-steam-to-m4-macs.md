---
title: "Gravity Linux Brings Steam to M4 Macs"
date: 2026-12-15 08:12:00 +0700
categories: [Linux]
tags: [gravity-linux, apple-silicon, m4, steam, vulkan, fedora, asahi-linux]
description: "Gravity Linux now runs Steam games on M4 Macs, with Elden Ring at a team-measured 40 to 45 fps. But only four models were actually tested. Here is who should install it."
author: jonas
image:
  path: /assets/img/posts/gravity-linux-m4-lead.svg
  alt: "Elden Ring running at 1080p under Gravity Linux on Apple M4 hardware, performance overlay showing 42 fps and Mesa 26.3.1 (Screenshot: Gravity Linux)"
og_image: /assets/og/gravity-linux-brings-steam-to-m4-macs.png
faq:
  - q: "Can an M4 Mac run Steam games on Linux now?"
    a: "Yes, on Gravity Linux. Its GPU driver supports Vulkan 1.4 and D3D12, Windows games run through Wine, DXVK, vkd3d-proton and the FEX x86 translator, and Steam installs with dnf install steam. The team measured Elden Ring at 40 to 45 fps at 1080p on an M4 Mac mini. That figure is the project's own, with no independent benchmark yet."
  - q: "Which M4 Macs has Gravity Linux actually tested?"
    a: "Four: the M4 Mac mini, the 13-inch M4 MacBook Air, the 16-inch M4 Max MacBook Pro, and the MacBook Neo. The 15-inch M4 Air and M4 Pro Mac mini are community-tested only. Every iMac and every 14-inch MacBook Pro is untested and sits behind a Developer Mode switch in the installer."
  - q: "Does Gravity Linux replace macOS?"
    a: "No. The installer shrinks your macOS partition using Apple's own diskutil and installs alongside it, so you can boot back into macOS at any time. Back up first anyway. This is alpha software, the project has warned a future beta may require a full reinstall, and there is no removal guide yet."
  - q: "What does not work yet on Gravity Linux for M4?"
    a: "The fingerprint reader does not work, HDR output is unreliable, power draw runs slightly higher than macOS, and Thunderbolt USB and PCIe tunneling only work on base M4 chips, though external displays work everywhere. On the MacBook Neo, 6GHz Wi-Fi can be flaky and the webcam is noisier than it should be."
---

The most convincing screenshot in Linux this week is a performance overlay. It sits in the corner of an Elden Ring frame: 42 fps, 24.1 milliseconds per frame, 1920x1080, VKD3D, Apple M4, Mesa 26.3.1. A Windows game, built for x86 PCs, running on a Mac that Apple never intended to run Linux at all.

That is Gravity Linux, a Fedora remix for Apple silicon, which [released an alpha for every M4-class Mac and the MacBook Neo on December 13](https://gravitylinux.org/blog/m4-release/). Its GPU driver now speaks Vulkan 1.4 and D3D12, Steam installs with one `dnf` command, and the team reports Elden Ring holding 40 to 45 fps at 1080p on a base M4 Mac mini.

I believe the screenshot. I do not believe the headline at face value, and neither should you. "All M4 Macs" currently means four machines the core team owns and tested, two more tested by the community, and everything else extrapolated from data and hidden behind a Developer Mode switch. That split, tested versus extrapolated, is the whole story. If your exact model is on the tested list, this alpha is a genuinely exciting weekend project. If it is not, you are the test.

## Why this exists at all

Gravity Linux started as a fork of Asahi Linux, the project that brought Linux to M1 and M2 Macs. The split, per Gravity's own About page, came down to policy differences around LLM use. Gravity builds everything by clean-room reverse engineering, meaning its developers do not look at Apple source code or disassembly, and its stated long-term goal is to upstream the work until the distribution itself becomes unnecessary. I like that goal. I also note the team admits upstreaming is a goal it has so far fallen short on.

The fork matters because Asahi itself still does not install on M4. Asahi's feature tables mark the M4 installer as unavailable on every model, and the mainline kernel work landing in Linux 7.5 is groundwork: device trees and basic hardware description, with no GPU acceleration yet. So for M4 owners, the choice until this week was macOS, a Linux virtual machine, or patience. Gravity is the first project to close that gap with a working desktop and a working GPU driver, which is a real achievement even with every caveat below attached.

One honesty note before we go further. Gravity's front page says every supported device, "even at alpha, has all features supported including GPU acceleration." The release post then lists features that do not work yet. Read the release post's list, not the front page. We will get to that list.

## The gaming claim, read carefully

The headline feature is games, and the mechanism is a rewritten GPU kernel driver. The team says the rewrite more than doubled performance over its first driver and has been remarkably stable, while also expecting more bugs to surface from games nobody has tested yet. Both halves of that sentence deserve equal weight.

The number everyone will quote is Elden Ring at 40 to 45 fps at 1080p on the M4 Mac mini. Read it the way you would read any vendor benchmark: it is the team's own measurement, with no graphics preset, no frame-time graph beyond the overlay's min and max of 16.6 and 30.4 milliseconds, and no independent replication yet. The overlay in the screenshot also shows 14.2 GiB of RAM in use and the CPU at 40 percent, which tells you this game wants a Mac with memory to spare. A base M4 mini with 16GB can do it. It will not be a roomy experience.

There is even a small discrepancy worth naming, because it shows how early this all is: the body text attributes the 40 to 45 fps figure to the M4 Mac mini, while the screenshot's own alt text says the shot was taken on an M4 MacBook Air. Either machine reaching the low 40s is impressive. But when the caption and the claim disagree about which computer produced the number, treat the number as a promising report, not a benchmark.

The 8GB MacBook Neo, Apple's cheapest laptop, gets a more modest claim: light gaming. The release shows Skyrim and Terraria running on it, and I find that believable precisely because the claim is modest.

![Skyrim running on the 8GB MacBook Neo under Gravity Linux](/assets/img/posts/gravity-linux-m4-skyrim.svg)
*Skyrim on the MacBook Neo. Nobody is claiming 60 fps here, which is exactly why I trust it. (Screenshot: Gravity Linux)*

## Four translations stand between you and a frame

A Windows game on an M4 Mac is one of the most translated objects in computing. Gravity's release post lays out the stack in a table, and it is worth understanding because every layer costs performance.

![Diagram of the four translation layers: Wine, DXVK and vkd3d-proton, FEX, and P3S, over the Gravity Vulkan 1.4 driver](/assets/img/posts/gravity-linux-m4-stack.svg)
*Each layer solves one mismatch: operating system, graphics API, CPU architecture, and memory page size. (Diagram: loop and stack)*

Wine translates Windows system calls into Linux ones. DXVK and vkd3d-proton translate DirectX 11 and 12 into Vulkan, which is why the driver's new Vulkan 1.4 support matters so much. FEX translates x86-64 instructions into ARM64. And P3S bridges a quieter mismatch: x86 software assumes 4 KB memory pages, while the Apple silicon kernel uses 16 KB pages.

This stack is not new. Asahi Linux first shipped it on M1 and M2, and Gravity runs a modified version on M4 and the Neo's A18 Pro chip. The M4 wrinkle is the FEX layer. x86 processors promise a strict memory ordering model called TSO, and ARM chips normally do not. Apple silicon has a hardware switch that makes the chip behave like x86 for memory ordering, which is a large part of why x86 translation feels fast on M1 and M2 Macs. On M4, per Gravity's post, Apple disabled the system register that turns that switch on. FEX falls back to enforcing the ordering in software, which works, but costs more. The team speculates, with what it openly calls no concrete evidence, that contractual requirements with ARM may be behind the change. Whatever the reason, the practical upshot is simple: an M4 is a faster chip than an M2, but for translated x86 games it gives back some of that advantage at the memory-ordering layer. The rewritten GPU driver clawing back more than double the graphics performance is doing real work to compensate.

If you have used [SteamOS on a desktop PC](/posts/steamos-on-a-desktop-pc-actually-works-now/), you know the Proton half of this story already. Gravity adds the CPU translation half on top, and that is the half with the ceiling.

## Tested is not the same as supported

Here is the table the front page should lead with. It comes straight from the release post.

| Status | Models |
| --- | --- |
| Tested by the core team | M4 Mac mini, 13-inch M4 MacBook Air, 16-inch M4 Max MacBook Pro, MacBook Neo |
| Community-tested only | 15-inch M4 MacBook Air, M4 Pro Mac mini |
| Untested, Developer Mode required | Every other M4 Mac, including all iMacs and all 14-inch MacBook Pros |

The team's own wording for the untested group is admirably blunt: support is "based on extrapolating what should exist based off what we can tell from data alone." Extrapolation is a reasonable way to ship an alpha. It is not a reasonable thing to install on the only computer you own without understanding that you just volunteered as the hardware lab. The project estimates $10,000 in sponsorship would buy the machines needed to test the full M4, M5, and M6 range properly, which tells you the constraint is hardware access, not effort.

## Installing it, and what you are agreeing to

Installation starts from macOS with one terminal command:

```bash
curl -fsSL https://install.gravitylinux.org | sh
```

That downloads a new installer rewritten from scratch in Swift, with a graphical interface and a terminal fallback. The review screen is the kind of clarity I wish more installers had: macOS shrinks from 494 GB to 374 GB in the example, Gravity gets a fresh 120 GB, and nothing changes until you click Install and enter your administrator password.

![The Gravity Linux installer review screen showing macOS shrinking to make room, with Fedora Gravity Remix and KDE Plasma selected](/assets/img/posts/gravity-linux-m4-installer.svg)
*The review screen states the deal plainly before anything is touched. KDE Plasma is the most tested desktop; GNOME and Sway are also offered. (Screenshot: Gravity Linux)*

Under the hood, the installer shrinks your macOS partition using Apple's own `diskutil`, and Gravity's [safety documentation](https://gravitylinux.org/docs/installer-safety/) says it does not touch the macOS install beyond that shrink, so you can boot back into macOS at any time. Dual-booting is the right design for alpha software, and it is the main reason I am comfortable recommending this to tinkerers at all.

Two warnings, both from the project's own material. First, the safety page explains that the Secure Enclave, which handles Touch ID and disk decryption, is unforgiving: a mistake there could force a full DFU restore, which erases everything on the Mac. That risk is exactly why fingerprint unlock is not supported yet. A DFU restore also means a truly bricked Apple silicon Mac is nearly impossible, since you can always reflash to factory settings, but "recoverable at the cost of all your data" is still a cost. Second, there is no removal guide yet. You can switch back to macOS whenever you like, but reclaiming the disk space afterward is currently your own research project. Add the team's earlier warning that a future beta may require a complete reinstall, and the correct mental model is clear: treat this installation as disposable, back up with Time Machine before you start, and do not put anything on the Linux side you cannot lose.

Existing users who just want the gaming update skip all of that. Two commands:

```bash
dnf update --refresh
dnf install steam
```

## What still breaks

The known-limitations list is short, specific, and refreshingly free of marketing. The fingerprint reader does not work. Thunderbolt 4 USB and PCIe tunneling only work on base M4 chips, although external display output works on everything, which covers the most common dock use case. HDR output is unreliable while a display driver refactor is in progress. Power consumption runs slightly higher than macOS, so expect a bit less battery. On the MacBook Neo, 6GHz Wi-Fi can be flaky and the webcam produces more noise than it should; the team says it knows the webcam fix but that it is hard to implement.

![Terraria running on the MacBook Neo under Gravity Linux, with the Linux desktop top bar visible](/assets/img/posts/gravity-linux-m4-terraria.svg)
*Terraria on the Neo, desktop top bar and all. Light gaming on the cheapest Mac Apple sells is a fair claim. (Screenshot: Gravity Linux)*

The pleasant surprise in the release is audio. Gravity replaced its whole audio stack with a new userspace daemon called beatdropd, built by black-box reverse engineering of the macOS audio stack, with per-board and per-unit speaker calibration and a fail-closed safety model. Speaker safety matters on these machines, because driving laptop speakers wrong can damage them, so a conservative design is the right call. The team calls it the best audio stack on any Linux laptop. I cannot verify that superlative, and you should discount it accordingly, but a from-scratch calibrated audio stack is serious work, not a bullet point.

## Who should install this now

Install it now if your model is one of the four core-team-tested machines, you have a backup, and you want a second, disposable system for Linux gaming and tinkering while macOS stays untouched for real work. The M4 Mac mini is the sweet spot: it is the machine behind the Elden Ring number, it has no battery or webcam compromises to worry about, and if the alpha misbehaves, your laptop still works.

Wait if you own an iMac or a 14-inch MacBook Pro, if this Mac is your only computer and you cannot afford a DFU restore, or if you need Touch ID, reliable HDR, or full Thunderbolt tunneling through a dock on an M4 Pro or Max. Wait, also, if what you actually want is a daily-driver Linux laptop. Gravity calls this alpha, defines alpha on its own site as "boots and runs, for developers and testers," and means it.

The road ahead is unusually concrete for a volunteer project. The team says M5 reverse engineering is done, including a Vulkan 1.4 driver with ray tracing and mesh shading, and that a 13-inch M5 MacBook Air alpha should follow within about a week of macOS 27.3. The blocker is embarrassingly physical: nobody on the team owns an M5 Pro or Max laptop to test on. Ten thousand dollars of hardware stands between this project and proper coverage of every modern Mac.

That is the honest summary of where Gravity Linux stands. A tiny team reverse-engineered its way past a chip generation that stalled the established project, made Elden Ring run at 42 fps through four layers of translation, and then published the list of everything that does not work yet. I will take that combination over a polished launch page every time. Just check the tested table before you run the command. The difference between "supported" and "tested" is the difference between a fun weekend and a DFU restore.

## Frequently asked questions

**Can an M4 Mac run Steam games on Linux now?**

Yes, on Gravity Linux. Its GPU driver supports Vulkan 1.4 and D3D12, Windows games run through Wine, DXVK, vkd3d-proton and the FEX x86 translator, and Steam installs with dnf install steam. The team measured Elden Ring at 40 to 45 fps at 1080p on an M4 Mac mini. That figure is the project's own, with no independent benchmark yet.

**Which M4 Macs has Gravity Linux actually tested?**

Four: the M4 Mac mini, the 13-inch M4 MacBook Air, the 16-inch M4 Max MacBook Pro, and the MacBook Neo. The 15-inch M4 Air and M4 Pro Mac mini are community-tested only. Every iMac and every 14-inch MacBook Pro is untested and sits behind a Developer Mode switch in the installer.

**Does Gravity Linux replace macOS?**

No. The installer shrinks your macOS partition using Apple's own diskutil and installs alongside it, so you can boot back into macOS at any time. Back up first anyway. This is alpha software, the project has warned a future beta may require a full reinstall, and there is no removal guide yet.

**What does not work yet on Gravity Linux for M4?**

The fingerprint reader does not work, HDR output is unreliable, power draw runs slightly higher than macOS, and Thunderbolt USB and PCIe tunneling only work on base M4 chips, though external displays work everywhere. On the MacBook Neo, 6GHz Wi-Fi can be flaky and the webcam is noisier than it should be.
