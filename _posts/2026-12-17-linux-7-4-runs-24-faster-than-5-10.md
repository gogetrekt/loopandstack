---
title: "Linux 7.4 Runs 24% Faster Than 5.10"
date: 2026-12-17 20:06:00 +0700
categories: [Linux]
tags: [linux, kernel, phoronix, benchmarks, amd, pstate, performance]
description: "Phoronix ran eight kernels on one Threadripper: 7.4 beats 5.10 by 24% overall. Most of that gain is old, and one power default is quietly taxing databases. Here is the check that matters."
author: jonas
image:
  path: /assets/img/posts/linux-74-benchmark-lead.svg
  alt: "A benchmark terminal summary for eight Linux kernels on a Threadripper PRO 5965WX: 7.4 beats 5.10 by 24% overall, the 6.18 to 7.3/7.4 step adds only 3%, and CPU power sits at 83% of the 5.15 level (Illustration: loop and stack)"
og_image: /assets/og/linux-7-4-runs-24-faster-than-5-10.png
faq:
  - q: "Is Linux 7.4 really 24% faster than 5.10?"
    a: "On the one machine Phoronix tested, yes. Michael Larabel ran eight kernels, from 5.10.276 LTS to a 7.4 Git snapshot, on an AMD Ryzen Threadripper PRO 5965WX workstation running Ubuntu 24.04, changing nothing but the kernel. Across every benchmark that completed on all eight kernels, the geometric mean came out 24% higher on 7.4 than on 5.10. Your hardware will show a different number, but the direction is consistent: six years of kernel work added up."
  - q: "Does Linux 7.4 use 83% of the power of 5.10?"
    a: "No, and this is the detail most headlines mangle. Average CPU power on the newest kernels was 83% of the level measured on Linux 5.15 LTS. Linux 5.10 could not report PowerCap and RAPL power data for this Zen 3 processor, so there is no 5.10 power baseline at all. Faster than 5.10, thriftier than 5.15: two different comparisons."
  - q: "I am on Linux 6.18 LTS. Is upgrading worth it?"
    a: "For raw speed alone, barely. Phoronix puts the step from 6.18 LTS to the 7.3 and 7.4 generation at about 3% on this workstation. The stronger reasons to move are support windows and drivers. Linux 7.3 is expected to become the 2026 LTS kernel, and 7.4 stable is due Sunday, December 20, 2026. If you run a database on AMD, checking your EPP setting will likely do more for you than the upgrade itself."
  - q: "What is the EPP setting and why does it matter?"
    a: "EPP is the energy performance preference hint that tells AMD CPU firmware how aggressively to chase clock speed. Since Linux 6.12, AMD systems default to the amd-pstate-epp driver with the powersave governor, which cut power draw but also knocked MariaDB read-write performance down in Phoronix's testing, where it stayed. Run cat /sys/devices/system/cpu/cpu0/cpufreq/energy_performance_preference to see your value. If it reads power or balance_power on a latency-sensitive machine, balance_performance is the setting to try."
---

Here is the number first, because it is a good one. Phoronix took a single workstation, an AMD Ryzen Threadripper PRO 5965WX with 24 cores, 48 threads and 128GB of DDR4, and ran eight Linux kernels on it back to back: 5.10.276, 5.15.227, 6.1.193, 6.6.164, 6.12.121, 6.18.67, 7.3.8 and a 7.4 Git snapshot, all from the Ubuntu mainline builds, all on the same Ubuntu 24.04 install. Across every benchmark that finished on all eight kernels, [the geometric mean landed 24% higher on 7.4 than on 5.10](https://www.phoronix.com/review/linux-510-linux-74/9).

I love this kind of test. No new hardware, no cherry-picked suite, just six years of kernel releases taking turns on the same silicon. But I will be honest about what I actually took from it: the 24% is the least actionable number in the whole article. The useful story is buried in the middle, in a power-management default that changed at 6.12 and quietly started charging some databases for the electricity it saves. That part you can check on your own machine in ten seconds, and I will show you how below.

## Where the 24% actually came from

Databases did the heavy lifting. ClickHouse performance was up 42% against 5.10, though most of that jump arrived early, between 5.10 and 5.15, and flattened out after 6.1. PostgreSQL 19 was the slow burner: read-write throughput at high client counts climbed release after release to finish 30% above 5.10, with average latency down to 76% of the old figure. Context switch time hit its lowest point from 6.18 onward. Compilation, the workload a lot of us secretly care about most, barely moved. Six years of kernel work and your builds take about as long as they did. I find that oddly comforting.

![Bar chart of Linux 7.4 versus 5.10 by workload: ClickHouse performance +42%, PostgreSQL throughput +30%, overall geometric mean +24%, PostgreSQL latency 24% lower, CPU power 17% lower than 5.15, and the 6.18 to 7.3/7.4 step at only +3%](/assets/img/posts/linux-74-workloads-chart.svg)
*MariaDB read-write dropped at 6.12 and stayed down; Phoronix gives no percentage and links it only tentatively to the amd-pstate-epp default. Chart: Phoronix, one Threadripper PRO 5965WX.*

Two cautions before anyone screenshots the headline. First, this is one Zen 3 workstation. An Intel laptop, an Arm server or a Raspberry Pi will land somewhere else, and Phoronix says so plainly. Second, the 7.4 in this test is a Git snapshot, not the finished release. Stable 7.4 is expected Sunday, December 20, and the final build could shift things slightly. Neither caveat makes the result meaningless. It just means 24% is a measurement, not a promise.

## The power number everyone will misquote

Watch for this one, because it is already being mangled elsewhere. The newest kernels drew, on average, 83% of the CPU power that Linux 5.15 drew. Not 5.10. Linux 5.10 had no PowerCap or RAPL reporting for Zen 3, so Phoronix literally could not measure its power draw. Faster than 5.10 and thriftier than 5.15 are two separate facts wearing one trench coat.

The efficiency turn has a date on it: 6.12. That is when AMD systems switched their default frequency driver from acpi-cpufreq with the schedutil governor to amd-pstate-epp in active mode with the powersave governor. Out-of-the-box power dropped from that release onward. Phoronix calls the trade honestly: lower power, elevated efficiency, and in some benchmarks lower performance. Which brings us to the regression.

## MariaDB paid for the savings

MariaDB's read-write test tells the story in one arc. It jumped from 5.10 to 5.15, peaked on 6.6, then dropped at 6.12 and mostly stayed down through 7.4. Read-only MariaDB did the opposite: it jumped at 6.12 and held the gain. FFmpeg improved at 6.12 too. Same driver transition, three different signs. Phoronix links the read-write drop to the amd-pstate-epp default only tentatively, and I want to keep that tentativeness intact, because the mechanism is plausible rather than proven. With amd-pstate-epp, the kernel hands clock decisions to the CPU firmware along with a hint, the energy performance preference, or EPP. A hint that leans toward saving power can make the firmware slower to ramp clocks for bursty, latency-sensitive work. A database hammering read-write transactions at 64 threads is exactly that kind of work.

Here is my stance, since I get one: the 6.12 default is defensible for laptops and desktops, and quietly wrong as a one-size default for database servers. Nobody got a dialog box asking. The kernel just started valuing watts over tail latency on machines whose entire job is tail latency. The fix is one setting, and most people running MariaDB or PostgreSQL on AMD have never looked at it.

## Check your EPP in ten seconds

![Terminal showing the EPP check: cat scaling_driver returns amd-pstate-epp, and cat energy_performance_preference returns power, flagged as the slow setting for databases](/assets/img/posts/linux-epp-check-terminal.svg)
*Example output. If your machine says power, your database may be paying for it.*

On any AMD system running a recent kernel, two reads tell you where you stand:

```bash
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_driver
cat /sys/devices/system/cpu/cpu0/cpufreq/energy_performance_preference
```

If the driver reads `amd-pstate-epp`, the second file is the one that matters. It will hold one of `performance`, `balance_performance`, `balance_power`, `power` or `default`. On a machine serving a latency-sensitive database, `power` and `balance_power` are the values worth questioning. Try the faster hint across all cores:

```bash
echo balance_performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/energy_performance_preference
```

Then measure your actual workload, not a synthetic benchmark, and watch both latency and power draw. If throughput or tail latency improves and the extra watts are acceptable, keep it. If nothing moves, your bottleneck lives elsewhere and you have lost five minutes. One warning: this change does not survive a reboot. Make it stick with a small systemd unit or your distribution's tuning tool (tuned profiles handle this well) once you know you want it. And if your driver reads `acpi-cpufreq` instead, you are on an older kernel or a system where P-State is disabled, and none of this applies to you.

## Should you upgrade, and to what?

It depends entirely on where you are standing, which is the part the headline skips. If you are on 5.10 or 5.15, move. Both reached end of life this month, upstream point releases are done, and the performance gap to current kernels is the full 24% class of improvement on hardware like this. If you are on 6.18 LTS, the current long-term kernel, the speed case is thin: Phoronix measures roughly 3% from 6.18 to the 7.3 and 7.4 generation. That is within the range where your own workload mix matters more than the average. Upgrade for drivers, hardware support and the support calendar, not for a speed thrill.

Between 7.3 and 7.4, my money is on patience for servers and curiosity for desktops. Linux 7.3 is expected to become the 2026 LTS kernel, which makes it the natural landing spot for anything you do not want to babysit. Linux 7.4 stable lands December 20, and the snapshot tested here was already the fastest of the eight, so desktop users chasing the newest hardware enablement have little reason to wait. One more wrinkle from the test setup worth knowing: the Intel Arc A380 in that workstation only got accelerated graphics from 6.12 onward. Old kernels on new hardware do not just run slower, they sometimes run dumber.

Six years, eight kernels, one workstation, 24%. I will take that as the headline, it earned it. But the number I am walking away with is the small one: a single preference file, changed by default at 6.12, that decides whether your AMD box spends its watts on speed or saves them and sends your database the bill. Check yours before you credit the kernel upgrade, or blame it.

## Frequently asked questions

**Is Linux 7.4 really 24% faster than 5.10?**

On the one machine Phoronix tested, yes. Michael Larabel ran eight kernels, from 5.10.276 LTS to a 7.4 Git snapshot, on an AMD Ryzen Threadripper PRO 5965WX workstation running Ubuntu 24.04, changing nothing but the kernel. Across every benchmark that completed on all eight kernels, the geometric mean came out 24% higher on 7.4 than on 5.10. Your hardware will show a different number, but the direction is consistent: six years of kernel work added up.

**Does Linux 7.4 use 83% of the power of 5.10?**

No, and this is the detail most headlines mangle. Average CPU power on the newest kernels was 83% of the level measured on Linux 5.15 LTS. Linux 5.10 could not report PowerCap and RAPL power data for this Zen 3 processor, so there is no 5.10 power baseline at all. Faster than 5.10, thriftier than 5.15: two different comparisons.

**I am on Linux 6.18 LTS. Is upgrading worth it?**

For raw speed alone, barely. Phoronix puts the step from 6.18 LTS to the 7.3 and 7.4 generation at about 3% on this workstation. The stronger reasons to move are support windows and drivers. Linux 7.3 is expected to become the 2026 LTS kernel, and 7.4 stable is due Sunday, December 20, 2026. If you run a database on AMD, checking your EPP setting will likely do more for you than the upgrade itself.

**What is the EPP setting and why does it matter?**

EPP is the energy performance preference hint that tells AMD CPU firmware how aggressively to chase clock speed. Since Linux 6.12, AMD systems default to the amd-pstate-epp driver with the powersave governor, which cut power draw but also knocked MariaDB read-write performance down in Phoronix's testing, where it stayed. Run cat /sys/devices/system/cpu/cpu0/cpufreq/energy_performance_preference to see your value. If it reads power or balance_power on a latency-sensitive machine, balance_performance is the setting to try.
