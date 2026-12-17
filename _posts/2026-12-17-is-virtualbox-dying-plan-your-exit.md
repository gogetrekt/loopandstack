---
title: "Is VirtualBox Dying? Plan Your Exit"
date: 2026-12-17 14:27:00 +0700
categories: [Dev Tools]
tags: [virtualbox, oracle, virtualization, kvm, vmware, hyper-v, utm, vagrant, migration]
description: "VirtualBox commits collapsed, its architect reportedly left, and December's security fix arrived 28 days after disclosure. Patch to 7.2.24 now, then plan your move. Here is how, per platform."
author: priya
image:
  path: /assets/img/posts/virtualbox-dying-lead.svg
  alt: "The VirtualBox Manager window listing four virtual machines beside a bar chart of public repository commits collapsing from a 265-per-month average to single digits (Illustration: loop and stack)"
og_image: /assets/og/is-virtualbox-dying-plan-your-exit.png
faq:
  - q: "Is VirtualBox dead?"
    a: "Not officially. Oracle has published no end-of-life or deprecation statement, and VirtualBox 7.2.24 shipped on December 15, 2026. But public commits fell from an average of 265 a month (January to August) to 18 in October and 4 in November, every commit since October 14 is one developer doing mostly library upkeep, and Phoronix reports the project's architect and its Linux kernel-module maintainer have left Oracle. That is maintenance-only territory, whatever Oracle calls it."
  - q: "What should VirtualBox users do right now?"
    a: "Two things, in order. First, update to VirtualBox 7.2.24 and install the matching Extension Pack, because the December release fixes 15 flaws in 7.2.22, including CVE-2026-127421 at CVSS 8.6 and four network-reachable flaws that need no login. Second, export your important VMs to OVA while everything still works, so a move later is a file copy instead of a rescue."
  - q: "What is the best VirtualBox replacement on each platform?"
    a: "On Linux, KVM with virt-manager or GNOME Boxes, converting VDI disks with qemu-img. On Windows, Hyper-V if your edition includes it, or VMware Workstation Pro, which Broadcom made free for all users in November 2024. On a Mac, UTM or VMware Fusion Pro, also free. All three routes import an OVA export, which is why exporting now matters more than picking today."
  - q: "Will my existing VirtualBox VMs keep working?"
    a: "Yes, for now. Nothing about the slowdown stops an installed VirtualBox from running your VMs today. The risk is forward-looking: unpatched hypervisor flaws, and on Linux hosts, kernel modules that may fail to build against future kernels. Linux 7.4 lands December 20, 2026, which makes Linux hosts the first place breakage is likely to show."
---

VirtualBox is not dead. I want to be precise about that, because the obituaries already circulating skip a step. Oracle has announced no end of life, no deprecation, nothing. A new build, 7.2.24, shipped on December 15. Your VMs will boot tomorrow morning exactly as they did today.

And yet. If you run VirtualBox for anything you care about, the sensible move this week is to patch it, export your machines, and decide where they go next. Not because Oracle killed the product, but because the evidence says development has narrowed to a single person keeping the libraries current, and even the security channel, the one part that absolutely has to work, just ran 28 days late. That combination is what "plan your exit" means. You do not need to leave today. You need to be able to.

## The commits stopped first

VirtualBox moved its source to GitHub with the 7.2 beta in May 2025, which means anyone can count. I did, and [independent counts](https://news.sulat.com/2026/12/15/oracle-virtualbox/) land in the same place. The shape is not a gradual fade. From January through August 2026 the public repository averaged 265 commits a month. September dropped to 104. October: 18. November: 4. December reached 21 by the 15th, and 14 of those landed in a single day of security fixes.

![Bar chart of VirtualBox public repository commits per month in 2026, falling from 378 in January and a 265-per-month average through August to 18 in October, 4 in November, and 21 in December](/assets/img/posts/virtualbox-commits-chart.svg)
*Monthly commits on the main branch, counted from GitHub. December's small recovery is one day of security work, which is its own kind of telling.*

The authorship matters more than the count. Every commit since October 14 is one developer, Aleksey Ilyushin, and until the December security burst his work was housekeeping: a newer zlib here, an OpenSSL bump from 3.5.8 to 3.5.10 there. Library upkeep is real work and somebody has to do it. It is not a product roadmap.

Phoronix reported on December 14 that Knut St. Osmundsen, who has owned and architected VirtualBox since the InnoTek days in 2002, left Oracle in October, and that Vadim Galitsyn, who maintained the Linux kernel modules, left in November. Both claims rest on LinkedIn profiles; Oracle has confirmed neither. Their last commits, September 29 and September 1 respectively, are consistent with the story without proving it. A November 28 comment in a Flathub packaging thread from longtime developer Klaus Espenlaub is harder to wave away: "none of the people you pinged are able to update the official VirtualBox repository any more."

You may also see a claim that Oracle laid off the entire team. It comes from an anonymous, newly created GitHub account, and nobody has verified it. I am not building on it, and you should not either. The verified record is damning enough without anonymous help.

## Patch first: the security channel works, late

Here is the part that should actually change your behaviour this week. On November 17, Oracle disclosed a set of VirtualBox flaws, including CVE-2026-127421, rated 8.6 out of 10: a local flaw needing user interaction that can end in complete takeover of VirtualBox, with impact spilling beyond it. Four more flaws are reachable over a network with no login at all, three through the RDP server at 7.5 and one through TFTP at 7.4 from an adjacent network. Oracle's [December security advisory](https://www.oracle.com/security-alerts/cspudec2026.html) lists 15 new patches, all in the Core component of VirtualBox 7.2.22, and states no exploitation in the wild.

The problem is the calendar. On November 17 there was no patched build to download. Version 7.2.22, from October 20, stayed the latest release while the flaws sat public. The fix, 7.2.24, arrived December 15. Twenty-eight days. Two secondary reports say Oracle edited its November advisory on December 4 and removed the virtualization section entirely; the live November page today contains no VirtualBox mentions at all, which is consistent with a removal even if the date rests on secondary reporting.

![Timeline showing Oracle disclosing VirtualBox flaws on November 17, the VirtualBox section disappearing from the November advisory around December 4, the 7.2.24 fix shipping December 15, and the next Oracle security release on January 19](/assets/img/posts/virtualbox-patch-timeline.svg)
*Disclosure without a downloadable fix is the worst of both worlds: attackers get the map, users get nothing to install.*

So, concretely: if you are on 7.2.22 or below, update to 7.2.24 now and install the matching Extension Pack version. If you expose the VirtualBox RDP server or run the built-in TFTP service for PXE boots, treat this as urgent rather than routine, because those are the network-reachable ones. This is the "patch first" half of the headline, and it is not optional just because you plan to migrate. A migration takes an afternoon. An unpatched hypervisor is exposed every hour until then.

## What breaks first, by platform

Nothing breaks today. That is exactly why people will do nothing, so let me be specific about the order in which things fail.

**Linux hosts break first.** VirtualBox on Linux depends on out-of-tree kernel modules, vboxdrv and friends, rebuilt against each new kernel. That work belonged to the maintainer who reportedly left in November. Linux 7.4 is due December 20, with the 7.5 merge window right behind it. Your current kernel will keep working; the question is whether the modules still build cleanly two or three kernel releases from now, and who fixes them if they do not. An experimental KVM backend surfaced in early 2026, which would have removed the out-of-tree problem, but no stable release of it has been announced.

**Windows and Mac hosts break slowly.** The hypervisor is more self-contained there, so the failure mode is not a sudden refusal to start. It is drift: guest additions aging against new guest operating systems, and security fixes arriving late or, eventually, not at all. A hypervisor is the one piece of software where "it still runs" is not the same as "it is still safe to run," because its whole job is standing between untrusted guest code and your host.

## The exit, platform by platform

The good news is that every serious alternative is free now, and they all speak the same export format. Do the export once, while VirtualBox is healthy, and the destination becomes a detail.

**Step 1: export every VM you care about.** In VirtualBox Manager, select the machine and choose File, then Export Appliance, and save it as an OVA file. One catch: snapshots do not travel well. Exporting flattens the machine to its current state, so if a snapshot matters to you, clone the VM from that snapshot first and export the clone. Keep the OVA files somewhere that is not the disk you are about to experiment on.

**Step 2: pick your landing spot.**

| Platform | Landing spot | Notes |
| --- | --- | --- |
| Linux | KVM with virt-manager or GNOME Boxes | Convert disks with `qemu-img convert -f vdi -O qcow2`; in-kernel, so no module rebuilds |
| Windows | Hyper-V or VMware Workstation Pro | Hyper-V needs Pro, Enterprise or Education; Workstation Pro is free for all users since November 2024 |
| Mac | UTM or VMware Fusion Pro | UTM is QEMU-based and free; Fusion Pro is free too, and both are the realistic Apple Silicon paths |

On Linux, KVM is the move I would make without much agonising. It lives in the kernel, it is what every cloud runs, and virt-manager gives you a GUI that covers snapshots, cloning and networking without drama. GNOME Boxes is simpler and fine for a single desktop VM. Either way, converting a VDI to qcow2 is one command, and the performance is generally better than VirtualBox managed, because there is no translation layer pretending to be hardware it is not.

On Windows, the honest answer depends on your edition. Hyper-V is excellent and already on your machine if you run Pro or better. If you are on Windows Home, [VMware Workstation Pro](https://blogs.vmware.com/cloud-foundation/2024/11/11/vmware-fusion-and-workstation-are-now-free-for-all-users/) is the painless route: Broadcom made it free for commercial, educational and personal use in November 2024, it imports OVA directly, and its snapshot and networking tools beat VirtualBox's. The only friction is Broadcom's download portal, which demands an account and a trade-compliance form first. Annoying, survivable.

On a Mac, UTM is the open-source default and Fusion Pro the polished one. Both handle Apple Silicon properly, which matters more than any feature list: VirtualBox on Apple Silicon was always the shakiest corner of the product. The ground has shifted elsewhere too; we covered [Gravity Linux bringing Steam to M4 Macs](/posts/gravity-linux-brings-steam-to-m4-macs/) this week, and Apple Silicon virtualization plainly no longer needs VirtualBox to be viable.

**Step 3: mind the Vagrant users.** If your team drives VMs through Vagrant, the VirtualBox provider is the default in half the tutorials ever written. Providers exist for libvirt, VMware and Hyper-V, but boxes are provider-specific, so budget time to rebuild your base boxes rather than assuming a Vagrantfile swap is enough. This is the one migration cost people consistently underestimate.

## January 19 is the tell

I keep coming back to one date. Oracle's December advisory lists its next security release as January 19, 2027. If VirtualBox appears in that bulletin with fresh patches, the maintenance channel is alive, however thin, and staying patched on 7.2.x while you migrate at leisure is defensible. If January 19 passes in silence, or the flaws land without a build again, you have your answer, and the exit stops being a plan and becomes a deadline.

My own call: patch today, export this week, and treat January 19 as the decision point rather than the starting gun. VirtualBox gave a lot of us our first free hypervisor, and I would genuinely like Oracle to prove this reading wrong. But a product whose public heartbeat is one person's library bumps, whose architect has reportedly gone, and whose security fixes now arrive a month after disclosure has already told you what it is. Believe it, and pack accordingly.

## Frequently asked questions

**Is VirtualBox dead?**

Not officially. Oracle has published no end-of-life or deprecation statement, and VirtualBox 7.2.24 shipped on December 15, 2026. But public commits fell from an average of 265 a month (January to August) to 18 in October and 4 in November, every commit since October 14 is one developer doing mostly library upkeep, and Phoronix reports the project's architect and its Linux kernel-module maintainer have left Oracle. That is maintenance-only territory, whatever Oracle calls it.

**What should VirtualBox users do right now?**

Two things, in order. First, update to VirtualBox 7.2.24 and install the matching Extension Pack, because the December release fixes 15 flaws in 7.2.22, including CVE-2026-127421 at CVSS 8.6 and four network-reachable flaws that need no login. Second, export your important VMs to OVA while everything still works, so a move later is a file copy instead of a rescue.

**What is the best VirtualBox replacement on each platform?**

On Linux, KVM with virt-manager or GNOME Boxes, converting VDI disks with qemu-img. On Windows, Hyper-V if your edition includes it, or VMware Workstation Pro, which Broadcom made free for all users in November 2024. On a Mac, UTM or VMware Fusion Pro, also free. All three routes import an OVA export, which is why exporting now matters more than picking today.

**Will my existing VirtualBox VMs keep working?**

Yes, for now. Nothing about the slowdown stops an installed VirtualBox from running your VMs today. The risk is forward-looking: unpatched hypervisor flaws, and on Linux hosts, kernel modules that may fail to build against future kernels. Linux 7.4 lands December 20, 2026, which makes Linux hosts the first place breakage is likely to show.
