---
title: "Linux 7.5 Is Already Stacking Up Fast"
date: 2026-12-23 19:14:43 +0700
categories: [Linux]
tags:
  - linux
  - kernel
  - linux-7-5
  - merge-window
  - amd
  - performance
description: "Three days into the holiday merge window, Linux 7.5 already has faster directory listing, quicker USB writes and CPPC boost by default. RDNA5 and QUIC are still queued."
author: jonas
image:
  path: /assets/img/posts/linux-75-merge-window-lead.svg
  alt: "Linux 7.5 merge window status on December 23: directory listing, USB writes and CPPC boost already merged, RDNA5 and QUIC still queued (Illustration: loop and stack)"
og_image: /assets/og/linux-7-5-is-already-stacking-up-fast.png
faq:
  - q: "When will Linux 7.5 be released?"
    a: "Linux 7.4 shipped on December 20, 2026, which opened the two-week 7.5 merge window over the holidays. On the usual rhythm, 7.5-rc1 lands around the start of January 2027 and the stable release around late February 2027. That is an estimate from the normal cadence, not an announced date, and distributions will package it later still."
  - q: "Is AMD RDNA5 support in Linux 7.5 yet?"
    a: "The initial RDNA5 and GFX13 enablement for the AMDGPU and AMDKFD drivers is queued in the graphics subsystem trees for this cycle, with more work expected in later kernels. AMD has not announced RDNA5 hardware, so treat 7.5 as groundwork for 2027 cards rather than finished support you can buy against today."
  - q: "What in Linux 7.5 will I actually notice?"
    a: "The merged changes most people can feel are faster directory listing (8 to 21% on big directories), roughly double write speeds to cheap FAT32 USB sticks in upstream testing, and CPPC boost enabled by default on systems using that driver. The rest, like faster Dynamic Debug toggles and quicker kernel builds, mostly helps developers."
  - q: "Should I run a Linux 7.5 release candidate?"
    a: "Only on a machine you can afford to break. A merge window is when new code lands fastest and gets tested least, and anything merged now can still be reverted during the release-candidate weeks. Wait for your distribution to ship 7.5 unless you are testing specific hardware support."
---

Linux 7.4 shipped on Sunday, December 20, and Linus Torvalds immediately opened the 7.5 merge window with a request I wish more projects copied: send your pull requests before Christmas, then close up shop. He said he would merge slowly, with family around. Three days in, "slowly" is doing a lot of work in that sentence.

Here is my honest read of the window so far. The headline items everyone will write about, AMD RDNA5 graphics and an in-kernel QUIC stack, are still queued in subsystem trees. The stuff that has actually merged is quieter and, for most of us, more useful: listing big directories got faster, cheap USB sticks write quicker, and a CPU boost default flipped the right way. I will take that trade every cycle.

## The wins you will feel without trying

Start with readdir, the kernel path behind every `ls`, file manager window and backup scan. The merged VFS series makes [listing big directories 8 to 21% faster](https://fosswire.org/news/linux-75-vfs-readdir-work-speeds-up-listing-big-directories), a 100-entry directory about 15% faster, and an empty one about the same, which is the correct result. On Btrfs with 200,000 entries, one part of the change saved 33% of the time.

The mechanism is pleasingly unglamorous. The kernel used to walk every file name twice, once to check it contained no slash and once to copy it; now it does both in one pass, worth 6 to 14% on its own. Directory entries are gathered in a kernel buffer and copied out in batches, and `getdents` is no longer truncated to a single page. None of this changes what your tools do. It just removes waiting you had stopped noticing, which is my favourite kind of kernel patch.

![Chart of merged Linux 7.5 gains: big directories 8 to 21 percent faster, 100 entries 15 percent faster, Btrfs at 200,000 entries taking 33 percent less time](/assets/img/posts/linux-75-everyday-wins.svg)
*Upstream numbers from the merged readdir series. Your mileage depends on how many files you hoard in one folder.*

The other everyday fix is FAT32 writes to cheap USB flash drives. A merged change stops the background flusher from fighting the close path on flush-mounted FAT volumes, which is how UDisks mounts those sticks by default. In upstream testing on a PNY USB 3.0 drive, a 3 GiB copy went from roughly 7 to 9 MB/s up to about 17 to 18 MB/s. If you have ever watched a progress bar crawl on a bargain stick and blamed the stick, some of that was us. Well, the kernel. You know what I mean.

Power management merged too. The ACPI CPPC CPUFreq driver now enables boost by default instead of waiting for someone to turn it on, and Linux learned the ACPI 6.6 OSPM Nominal Performance Register, which lets the OS tell firmware what "nominal" performance should mean. There is also new CPUFreq coverage for Qualcomm SM6125 and Halliday parts and NVIDIA's Tegra264. The CPPC change mostly matters on ARM64 servers and laptops using the generic driver, but defaults are policy, and this one finally points at performance.

## A sysfs path you may need to update

One merged change will eventually break a script you wrote. Platform Profile, the interface behind the quiet, balanced and performance modes on many laptops, has been reshaped to be firmware-independent instead of living under ACPI. The new home is `/sys/class/platform-profile/`, with a directory per handler exposing its name, choices and selected profile.

Your old `/sys/firmware/acpi/platform_profile` file still works. It is now legacy, gated by a config option that defaults on, and the plan is to drop it after the 2028 LTS kernel. That is a fair migration window, roughly two years of overlap. If you maintain a fan or power script, I would switch it to the new path now while you are thinking about it, because future you will not be thinking about it at all. [Phoronix has the details](https://www.phoronix.com/news/Linux-7.5-Platform-Profile) if you want the full sysfs layout.

## Plumbing that makes developers faster

The rest of the merged pile is aimed at people who build and debug kernels, and some of the numbers are silly in a good way. Dynamic Debug, which lets you switch kernel debug messages on and off at runtime per module or file, now batches its static-branch updates. Jim Cromie's measurements, [quoted by Phoronix](https://www.phoronix.com/news/Linux-7.5-Dynamic-Debug), show toggle wall-clock times down 5 to 6x on an idle desktop, 2.5 to 4.9x under load, and 28 to 62x in a contended VM, with the cross-CPU interrupts involved falling by roughly 234 to 253x.

![Chart of Dynamic Debug toggle speedups in Linux 7.5: 5 to 6 times on an idle desktop, 2.5 to 4.9 times under load, 28 to 62 times in a contended VM](/assets/img/posts/linux-75-dyndbg.svg)
*Toggle speed only. Your apps will not run 62x faster, sadly.*

Kernel builds get quicker as well. The merged Kbuild work generates per-module descriptor files directly as assembly, batches module finalisation, and removes some quadratic work in modpost. The pull request puts a no-op rebuild of an allmodconfig tree at under two seconds, down from over ten. Anyone who has stared at a build doing apparently nothing will feel that one in their bones.

Two security-adjacent pieces landed quietly. KCSAN, the Kernel Concurrency Sanitizer, can now instrument Rust kernel code on x86_64, so data races inside Rust and across the C and Rust boundary become detectable instead of theoretical. And a new Attestation Subsystem under `drivers/attestation` gives Root of Trust drivers, covering TPM2, Intel TDX, AMD SEV-SNP, Arm CCA and SPDM devices, one shared home instead of a pile of one-off interfaces. It is a foundation, not a finished unified API, and the merge says so plainly.

There is also a new USB capture driver for StarTech and Micomsoft devices at 1080p60, standard HDMI and DisplayPort audio controls in V4L2, and scheduler work improving Cache Aware Scheduling on big AMD EPYC systems. A holiday window, apparently, is just a window.

## What is still queued, and why I am not counting it yet

Now the headlines. AMD's initial RDNA5 and GFX13 enablement for AMDGPU and AMDKFD went into the graphics trees in late November and early December, including memory-controller and display-engine pieces, and AMD sent one more year-end batch on December 18 that maintainers were explicitly free to defer to 7.6. Intel's GPU D Series, the Crescent Island accelerator, and Nova Lake P Xe3P graphics are expected to lose their force-probe requirement and enable by default. An in-kernel QUIC implementation, the transport behind HTTP/3, is queued on the networking side, alongside crypto work like vectorised AES-GCM and SHA-512.

I am deliberately calling all of that queued rather than merged, because as of December 23 that is what the evidence supports, and merge windows exist precisely so Torvalds can say no. He already dropped the printk pull this cycle over hashed pointers in oops reports, which tells you the gate is working. RDNA5 hardware is unannounced anyway, so even a clean merge makes 7.5 the start of support, not the finish.

## So, when do you get it?

On the normal cadence, 7.5-rc1 arrives around the start of January and stable around late February 2027, with distributions following on their own schedules. Nothing here needs you to chase a release candidate unless you own hardware waiting on a specific driver.

My verdict, three days in: this is shaping up as a good, unshowy kernel. The graphics and networking headlines may still land and steal the release notes, but the merged core already earns its keep in directory listings, USB copies and defaults that point the right way. If the rest of the window is this boring, I will be delighted.

## Frequently asked questions

**When will Linux 7.5 be released?**

Linux 7.4 shipped on December 20, 2026, which opened the two-week 7.5 merge window over the holidays. On the usual rhythm, 7.5-rc1 lands around the start of January 2027 and the stable release around late February 2027. That is an estimate from the normal cadence, not an announced date, and distributions will package it later still.

**Is AMD RDNA5 support in Linux 7.5 yet?**

The initial RDNA5 and GFX13 enablement for the AMDGPU and AMDKFD drivers is queued in the graphics subsystem trees for this cycle, with more work expected in later kernels. AMD has not announced RDNA5 hardware, so treat 7.5 as groundwork for 2027 cards rather than finished support you can buy against today.

**What in Linux 7.5 will I actually notice?**

The merged changes most people can feel are faster directory listing (8 to 21% on big directories), roughly double write speeds to cheap FAT32 USB sticks in upstream testing, and CPPC boost enabled by default on systems using that driver. The rest, like faster Dynamic Debug toggles and quicker kernel builds, mostly helps developers.

**Should I run a Linux 7.5 release candidate?**

Only on a machine you can afford to break. A merge window is when new code lands fastest and gets tested least, and anything merged now can still be reverted during the release-candidate weeks. Wait for your distribution to ship 7.5 unless you are testing specific hardware support.
