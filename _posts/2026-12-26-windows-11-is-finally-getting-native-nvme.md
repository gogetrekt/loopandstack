---
title: "Windows 11 Is Finally Getting Native NVMe"
date: 2026-12-26 16:00:50 +0700
categories: [Software]
tags:
  - windows-11
  - nvme
  - ssd
  - microsoft
  - storage
description: "Windows 11 still talks to your NVMe SSD through a SCSI translator from another era. Microsoft is bringing the Server native NVMe stack to client PCs. Here is what the numbers really say."
author: daniel
image:
  path: /assets/img/posts/windows-native-nvme-lead.svg
  alt: "A Samsung 990 PRO PCIe 4.0 NVMe M.2 SSD in its tray (Photo: Dinkun Chen, Wikimedia Commons, CC BY-SA 4.0)"
og_image: /assets/og/windows-11-is-finally-getting-native-nvme.png
faq:
  - q: "Will native NVMe make my games load 80% faster?"
    a: "No. The 80% figure is Microsoft's 4K random read result on a server, measured against the older Windows Server 2022. On the same Server 2025 install, turning native NVMe on gave about 34% more random reads. Sequential transfers, which game installs and big file copies mostly are, barely moved in StorageReview's testing. Expect a snappier system under load, not a new PC."
  - q: "When does native NVMe reach Windows 11?"
    a: "Microsoft targeted Windows Insider Canary builds above 29500 later in 2026, but Canary is already in the 29700 range with no broad rollout, so that target has slipped. Windows Latest expects a gradual Insider appearance in January or February 2027. Microsoft has given no general release date, and it is not yet clear whether the feature will be on by default or opt-in, as it is on Windows Server 2025."
  - q: "Do I need a new SSD for native NVMe?"
    a: "No. It is a driver and storage stack change, so the drive already in your PC is the drive that benefits. One catch from the Server rollout: drives running a manufacturer's own NVMe driver instead of Microsoft's in-box driver saw no difference."
  - q: "Can I turn native NVMe on today with a registry tweak?"
    a: "Not reliably, and I would not. A registry workaround forced the Server driver onto Windows 11 a year ago, but it confused vendor tools like Samsung Magician, some people hit boot problems, and it stopped working in newer test builds by March. The official Insider rollout is the version worth waiting for."
---

Your NVMe SSD is probably the fastest part of your PC, and Windows 11 has been talking to it through a translator. Every read and write gets dressed up as a SCSI command first, a standard built for spinning disks in the 1980s, then converted into something the drive actually speaks. Microsoft is finally removing the translator.

At the Future of Memory and Storage conference in August, Microsoft storage engineer Greg Garbern confirmed the native NVMe stack from Windows Server 2025 is coming to client Windows, in a talk that only surfaced online this month. His words, via [Windows Latest](https://www.windowslatest.com/2026/12/24/windows-11-to-get-a-free-ssd-speed-boost-with-a-native-nvme-driver-that-made-reads-34-faster-in-microsofts-windows-server-tests/): "We're not just bringing it to server. We are also planning on bringing it to client as well. Same exact code, same functionality."

I like this change a lot. I also think the headline number attached to it is doing some quiet lying, so let's do the honest version.

## What is actually changing

Windows has supported NVMe drives since Windows 8.1. What it never did was speak NVMe natively. The in-box driver, stornvme.sys, sits under a storage architecture designed around single-queue SCSI devices, so a SCSI Read (10) or Read (16) gets translated into an NVMe Read on the way down. That costs CPU cycles on every operation, and it wastes the whole point of NVMe, which supports up to 64,000 queues with up to 64,000 commands each. In practice your drive needs a queue per CPU core, not 64,000 of anything, but the old stack could not even do that properly.

The new stack pairs a dedicated NVMe disk driver, nvmedisk.sys, with a multi-queue architecture called StorMQ inside Storport. No SCSI translation for reads and writes, and each core can feed its own queue to the drive instead of lining up behind everyone else. Microsoft says it will maintain compliance with the NVMe 2.0 specification. On Server 2025 this shipped about a year ago as an opt-in feature, enabled through a registry key or Group Policy after the October 2025 cumulative update, and Microsoft has been nudging admins to turn it on ever since.

## The 80% number, taken apart

You will see two numbers everywhere: up to 80% more IOPS and about 45% fewer CPU cycles per operation. Both come from [Microsoft's Server announcement](https://techcommunity.microsoft.com/blog/windowsservernewsandbestpractices/announcing-native-nvme-in-windows-server-2025-ushering-in-a-new-era-of-storage-p/4477353), from a DiskSpd 4K random read test on NTFS. The catch is the baseline. That comparison is Windows Server 2025 with native NVMe against Windows Server 2022, on a dual-socket Intel box with 208 logical cores, 128 GB of RAM, and a 3.5 TB Solidigm enterprise drive. Server 2025 was already faster before the new driver entered the picture.

Microsoft's own FMS slide shows the cleaner comparison. Same server, four Solidigm D7-PS1010 drives, 16 threads: Server 2022 managed 8.2 million random reads per second, Server 2025 without native NVMe managed 10 million, and Server 2025 with it hit 13.4 million. So the driver itself is worth about 34% more random reads, with average read latency dropping from 0.203 ms to 0.152 ms. That is the number I would quote, and honestly 34% from a free driver update is plenty impressive without dressing it up.

![Microsoft's DiskSpd results: 8.2M IOPS on Server 2022, 10M on Server 2025, 13.4M with native NVMe](/assets/img/posts/windows-native-nvme-benchmark.svg)
*Microsoft's 16-thread, four-drive test. The honest jump is the blue bar to the orange one. (Image: Microsoft and NVM Express)*

StorageReview's independent testing tells the same story with more texture. Their bench was absurd in the way server benches are, two 128-core AMD EPYC 9754 chips, 768 GB of RAM, and sixteen 30.72 TB Solidigm drives, but the pattern is what matters. Small random reads gained the most, 4K random read throughput jumped 64.9%, from 6.1 to 10.058 GiB/s, and latency fell from 0.169 ms to 0.104 ms. Sequential work barely noticed. A 64K sequential read improved 0.08%. A 128K sequential write actually slipped 0.8%.

![StorageReview native versus non-native NVMe gains by workload](/assets/img/posts/windows-native-nvme-gains.svg)
*Random reads feast, sequential transfers shrug. (Chart: loop and stack, data: StorageReview)*

That pattern is exactly what the mechanism predicts. Translation overhead is a per-operation tax, so it hurts most when operations are tiny and numerous. When you copy a 40 GB game folder, the drive spends its time moving data, not waiting on Windows to fill in forms. Your game installs will not get 80% faster. Your system should feel less bogged down when a lot of small reads compete at once, which is app launches, updates, antivirus scans, and everything else Windows does behind your back.

We have one rough preview of desktop gains already. A year ago people forced the Server driver onto Windows 11 with a registry tweak, and [TechSpot](https://www.techspot.com/news/115113-microsoft-bringing-faster-nvme-driver-windows-server-windows.html) puts the early real-world gains closer to 10 to 15%, with a few wild anecdotes above that. The hack also confused Samsung Magician, some users hit boot trouble, and it stopped working in newer test builds by March. I would not go hunting for it. The official version is the one that has to survive Windows Update, Safe Mode, and your backup software, which is presumably why Microsoft is taking its time.

## The quieter upgrade for cheap SSDs

The part of Garbern's talk I keep coming back to is not the driver. It is the cache work. Most consumer drives, especially QLC models, borrow some NAND and run it as fast pseudo-SLC cache. That is why a big copy starts at several gigabytes per second and then falls off a cliff when the cache fills. The drive's controller manages that cache, but it depends on Windows sending TRIM commands that accurately say which blocks are free. Microsoft wants to tighten that conversation so Windows is more SLC aware.

Alongside that, Windows is adding Dataset Management hints, metadata tags from the NVMe specification that tell the drive how data will be used. Flag an antivirus sweep as a one-off read and the controller can avoid polluting its hot tiers with files nobody will touch again. If drive firmware acts on the hints, Microsoft expects better responsiveness, steadier writes, lower write amplification during garbage collection, and longer NAND endurance. That last word, if, is carrying real weight. This only pays off where SSD makers implement it well, and we have no client numbers yet. Still, as QLC drives spread into more laptops, this could matter more day to day than the headline IOPS figure. While you wait, it is worth knowing [how to check your SSD's health](/posts/how-to-check-your-ssds-health-before-it-fails/) before a cache cliff turns into a failing drive.

## When you actually get it

Here is the annoying part. The FMS slide targeted Windows Insider Canary builds above 29500 "later this year," meaning 2026. Canary builds are already in the 29700 range and there is no broad client rollout, so the target has slipped. Windows Latest expects it to appear gradually in Insider builds in January or February 2027. Treat that as an informed expectation, not a Microsoft promise. There is no general release date, and nobody has said whether client Windows gets it on by default or opt-in like Server.

![Microsoft's slide targeting Canary builds above 29500 for native NVMe on Windows client](/assets/img/posts/windows-native-nvme-canary-slide.svg)
*The target that already slipped. Canary is past build 29700 with no broad rollout yet. (Image: Microsoft and NVM Express)*

What can you check today? Open Task Manager, go to Performance, and select your drive. If it says SSD (NVMe), you have the hardware this is for, which at this point is most PCs. One caveat from the Server rollout: if your drive runs a manufacturer's own NVMe driver rather than Microsoft's in-box one, native NVMe made no difference there, so vendor driver users may need to switch back to the Microsoft driver to benefit. I would wait for Microsoft's client guidance before changing drivers on a working machine. Storage drivers are not the place for improvisation.

My verdict: this is one of the better Windows changes in years precisely because it is boring. No new hardware, no subscription, no AI anything, just Windows finally speaking the language your SSD already speaks. Quote 34%, not 80%, expect snappier rather than transformed, and let the Insiders find the boot bugs first.

## Frequently asked questions

**Will native NVMe make my games load 80% faster?**

No. The 80% figure is Microsoft's 4K random read result on a server, measured against the older Windows Server 2022. On the same Server 2025 install, turning native NVMe on gave about 34% more random reads. Sequential transfers, which game installs and big file copies mostly are, barely moved in StorageReview's testing. Expect a snappier system under load, not a new PC.

**When does native NVMe reach Windows 11?**

Microsoft targeted Windows Insider Canary builds above 29500 later in 2026, but Canary is already in the 29700 range with no broad rollout, so that target has slipped. Windows Latest expects a gradual Insider appearance in January or February 2027. Microsoft has given no general release date, and it is not yet clear whether the feature will be on by default or opt-in, as it is on Windows Server 2025.

**Do I need a new SSD for native NVMe?**

No. It is a driver and storage stack change, so the drive already in your PC is the drive that benefits. One catch from the Server rollout: drives running a manufacturer's own NVMe driver instead of Microsoft's in-box driver saw no difference.

**Can I turn native NVMe on today with a registry tweak?**

Not reliably, and I would not. A registry workaround forced the Server driver onto Windows 11 a year ago, but it confused vendor tools like Samsung Magician, some people hit boot problems, and it stopped working in newer test builds by March. The official Insider rollout is the version worth waiting for.
