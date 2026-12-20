---
title: "Windows 11 Update Fails at 99%? Fix 0x800f081f"
date: 2026-12-20 07:51:01 +0700
categories: [Software]
tags:
  - windows-11
  - windows-update
  - kb5135566
  - "0x800f081f"
  - microsoft
description: "KB5135566 downloads fine, then fails with error 0x800f081f, sometimes at 99%. Microsoft's fix is an automatic repair first, then Reinstall now. Here is the order that works."
author: daniel
image:
  path: /assets/img/posts/windows-0x800f081f-repair-lead.svg
  alt: "The Fix problems using Windows Update dialog, which repairs system files by reinstalling the current version of Windows (Screenshot: Microsoft)"
og_image: /assets/og/windows-11-update-fails-at-99-fix-0x800f081f.png
faq:
  - q: "Does Reinstall now delete my apps or files?"
    a: "No. Microsoft says the repair reinstalls the same version of Windows already on your PC and preserves your apps, personal files, and settings. It downloads a repair version of the last update that installed successfully, repairs system files and components, and then you restart."
  - q: "Is error 0x800f081f fixed now?"
    a: "Not fully. As of Microsoft's December 18 release health update, the issue is Mitigated, not Resolved. Affected PCs now start an automatic repair through Windows Update, and Microsoft says a fix for the underlying trigger will come in a future update, with no date given."
  - q: "Why does my PC keep failing at 99%?"
    a: "Microsoft says the December update KB5135566 can download successfully and then fail during installation with error 0x800f081f, in some cases after reaching 99%. Affected devices had previously installed the October 2026 preview update KB5127936. Microsoft describes that as an association, not a proven cause."
  - q: "What if Reinstall now is missing on my PC?"
    a: "The option can be unavailable on work or school managed PCs, and on versions earlier than the Windows 11 2022 annual update with the February 2024 optional update. On a managed PC, hand it to IT instead of improvising a clean install."
---

If your December Windows update downloads without a complaint, crawls to 99%, and then dies with error 0x800f081f, your PC is probably not broken in any interesting way. It is hitting a bug Microsoft has already confirmed, and the fix is shorter than the ritual troubleshooting most of us reach for.

Here is the whole answer up front. Let Windows Update try its automatic repair first. If the failure repeats, open Settings, then System, then Recovery, and use **Reinstall now** under "Fix problems using Windows Update." That reinstalls your current Windows version and keeps your apps, files, and settings. I checked [Microsoft's release health page](https://learn.microsoft.com/en-us/windows/release-health/status-windows-11-25h2) this morning, December 20: the issue is still marked Mitigated, not Resolved, and there is no replacement update yet.

One precision point before the steps, because it changes what you should expect. Some coverage describes this update as hanging, usually at 99%. Microsoft's own wording is narrower: the download succeeds, the install fails, and "in some cases, installation might progress to 99% before failing." So 99% is a possible symptom, not the signature. The signature is KB5135566 failing with 0x800f081f, more than once.

## First, confirm this is your bug

This matters because 0x800f081f is an old, generic servicing error, and generic advice for it is everywhere. Microsoft's confirmed December issue has a specific shape. The failing update is [KB5135566](https://support.microsoft.com/help/5135566), the December 8 security update that takes 26H2 to build 26300.10248, 25H2 to 26200.10248, and 24H2 to 26100.10248. Your update history shows it failing with 0x800f081f, and later updates fail the same way. And your PC had previously installed the October 2026 preview update, KB5127936, which Microsoft links to affected devices without naming it as the cause.

To check, open Settings, then Windows Update, then Update history, and look for KB5135566 with that error code. Then press Windows key plus R, type `winver`, and note your build. If it already ends in .10248 or higher, the December update landed and you are chasing a different problem. Affected versions are 26H2, 25H2, and 24H2 (for 24H2, the Enterprise and Education editions still receiving updates). Microsoft has not published how many PCs are affected, so treat any number you see elsewhere as a guess.

## Step 1: Let the automatic repair run

Since December 16, Microsoft says devices that hit this error "now initiate an automatic repair through Windows Update, allowing updates to be installed successfully." In practice that means your first move is boring: stay plugged in, stay online, open Settings, then Windows Update, and check for updates again. Give the repair a chance to run and restart when Windows asks.

"Try it again" is the least satisfying fix in computing, but this one differs from retrying and hoping: the mitigation changed what Windows Update does when it sees this failure. If the update installs after the repair, verify with `winver` that your build ends in .10248 or higher, and you are done.

## Step 2: Use Reinstall now if it fails again

If KB5135566 fails a second time with the same error, stop retrying. Microsoft's manual path is the built-in repair reinstall:

1. Keep the PC plugged into power and connected to the internet for the whole process. Microsoft is explicit about this, and a laptop dying mid-repair is how a fixable PC becomes a project.
2. Open Start, then Settings, then System, then Recovery.
3. Under "Fix problems using Windows Update," select **Reinstall now**.
4. In the dialog, choose whether the PC may restart automatically 15 minutes after installation finishes, then select OK.
5. Windows Update downloads a repair version of the last update that installed successfully, installs it, and restarts.
6. After the restart, check for updates again and install KB5135566 or anything newer. Confirm with `winver` that the build ends in .10248 or higher.

![Windows 11 Recovery settings with the Fix problems using Windows Update row and its Reinstall now button](/assets/img/posts/windows-0x800f081f-recovery-settings.svg)
*The Recovery page, with the Reinstall now button Microsoft points to (Screenshot: Microsoft)*

What this actually does is worth understanding, because the word "reinstall" scares people off a safe option. [Microsoft's repair guide](https://support.microsoft.com/windows/deployment/install-upgrade/fix-issues-by-reinstalling-the-current-version-of-windows) says it reinstalls the same version of Windows already on your PC, repairs system files and components, and preserves your apps, files, and settings. It is not Reset this PC, and you do not need to reinstall your programs afterward.

Microsoft does not publish a download size or a duration for the repair, so I will not invent one. Plan for it to behave like a large update, and back up anything irreplaceable first. That backup advice is mine, not a Microsoft requirement.

![Timeline from KB5135566 shipping on December 8 to the issue being mitigated on December 16, with the permanent fix still pending](/assets/img/posts/windows-0x800f081f-timeline.svg)
*Mitigated on December 16 means a repair path exists. Resolved would mean the trigger is fixed. Microsoft has only promised the second one for a future update, with no date.*

## If Reinstall now is missing

The button can legitimately be absent. Microsoft lists three common reasons: your PC is managed by work or school, it is running a version earlier than the Windows 11 2022 annual update, or it lacks the February 2024 optional update or later. Managed devices enrolled in Autopatch, WSUS-style deployment, or update policies from MDM or Group Policy will not show the option either.

On a work machine, hand it to IT with "KB5135566 fails with 0x800f081f, Microsoft has it as Mitigated since December 16." That one sentence saves you both a round of generic suggestions. Do not improvise around a managed PC with a clean install.

## What not to do

You will find plenty of confident advice for 0x800f081f: run DISM and SFC, delete the SoftwareDistribution folder, run the update troubleshooter. Those are generic remedies for a generic error code, recycled from community answers. Microsoft's release health entry and the KB5135566 support page prescribe exactly two things for this issue: the automatic repair, then Reinstall now. Neither page mentions DISM, cache wiping, or the troubleshooter.

That distinction is the whole ballgame, in my view. A generic remedy might work by luck, but it can also burn an hour and leave you unsure whether you fixed anything. The prescribed repair targets the component state Microsoft knows is failing. Do the boring official thing first.

Two more traps. The December out-of-band updates do not fix this: KB5143579 (December 10) patches an IIS vulnerability, and [KB5143899](https://support.microsoft.com/help/5143899) (December 11) fixes Bluetooth hands-free calling. KB5143899's own support page still lists 0x800f081f as a known issue, so it is not a shortcut around the repair. And do not blame the October preview as settled fact. Microsoft has published an association, not a root cause.

## Why a stuck PC matters more than it looks

A PC that cannot install KB5135566 is not just missing one Patch Tuesday. Microsoft warns the failure can repeat for later updates, so the December security fixes and the emergency IIS patch can both bounce off the same wall. KB5135566 also resolves the boot failure on PCs with old PxHlpa64.sys disc-burning drivers. If your machine was one of those boot-loop cases, [the manual recovery steps](/posts/windows-update-broke-your-boot-fix-it-in-minutes/) still apply, and this update is the permanent fix once it installs. The same update carries the rebuilt native Search; once yours installs, [my walkthrough of the new Search](/posts/windows-11-search-is-finally-native/) covers what changed.

There is no December non-security preview coming to rescue anyone either. Microsoft says normal monthly servicing resumes in January 2027, and the fix for the 0x800f081f trigger will arrive in a future update, undated. So the honest status is this: the repair path works, the cause is still at large, and "Mitigated" is Microsoft telling you exactly that. Run the repair, verify the build number, and move on with your weekend.

## Frequently asked questions

**Does Reinstall now delete my apps or files?**
No. Microsoft says the repair reinstalls the same version of Windows already on your PC and preserves your apps, personal files, and settings. It downloads a repair version of the last update that installed successfully, repairs system files and components, and then you restart.

**Is error 0x800f081f fixed now?**
Not fully. As of Microsoft's December 18 release health update, the issue is Mitigated, not Resolved. Affected PCs now start an automatic repair through Windows Update, and Microsoft says a fix for the underlying trigger will come in a future update, with no date given.

**Why does my PC keep failing at 99%?**
Microsoft says the December update KB5135566 can download successfully and then fail during installation with error 0x800f081f, in some cases after reaching 99%. Affected devices had previously installed the October 2026 preview update KB5127936. Microsoft describes that as an association, not a proven cause.

**What if Reinstall now is missing on my PC?**
The option can be unavailable on work or school managed PCs, and on versions earlier than the Windows 11 2022 annual update with the February 2024 optional update. On a managed PC, hand it to IT instead of improvising a clean install.
