---
title: "Windows Update Broke Your Boot? Fix It in Minutes"
date: 2026-12-04 13:15:00 +0700
categories: [Software]
tags: [windows-11, windows-update, boot-loop, pxhlpa64, winre, troubleshooting]
description: "Microsoft confirmed that an old disc-burning driver stops some Windows 11 PCs from booting after recent updates. The fix is renaming one file in the recovery environment, and it takes about five minutes."
author: daniel
image:
  path: https://www.cio.com/wp-content/uploads/2025/06/4013766-0-09145700-1751018803-shutterstock_2492665631.jpg?quality=50&strip=all&w=1046
  alt: "A laptop showing the Windows blue screen of death (Photo: Shutterstock)"
og_image: /assets/og/windows-update-broke-your-boot-fix-it-in-minutes.png
faq:
  - q: "Which Windows update causes the boot loop?"
    a: "The problem started with KB5127936, the October 28, 2026 preview update, and carries into later updates including the November 10 Patch Tuesday release KB5132061. It affects Windows 11 versions 24H2, 25H2, 26H1, and 26H2 with virtualization-based security enabled."
  - q: "What is PxHlpa64.sys?"
    a: "It is a kernel driver from Corel's PxEngine disc-burning library, originally from Sonic Solutions. It was installed by Adobe Photoshop Elements 9 and older Roxio, Corel, or Sonic disc-burning software, and it can stay on your PC long after you stop using that software. Versions 3.1.16 and earlier fail to load when virtualization-based security is on; 3.1.17 and later are fine."
  - q: "Will renaming the driver delete my files?"
    a: "No. Renaming PxHlpa64.sys to PxHlpa64.sys.old only stops Windows from loading that one driver at startup. Your files, apps, and settings are untouched. After you boot back in, update or uninstall the software that installed the driver so the old version does not come back."
  - q: "Is there a permanent fix coming?"
    a: "Microsoft says it is working on a resolution planned for release in the coming days, as of its December 2 confirmation. Until then, the rename workaround is the official fix, and checking the driver version before updating prevents the problem entirely."
---

Your PC installed a Windows update, restarted, and never came back. It reboots, freezes at the logo, or dumps you into Automatic Repair, and nothing you click there helps. I have seen this exact morning ruin a workday, and the good news is the fix takes about five minutes and one renamed file.

Microsoft [confirmed the problem on December 2](https://learn.microsoft.com/en-us/windows/release-health/status-windows-11-26h2): recent Windows 11 updates can stop some PCs from starting when an old driver called PxHlpa64.sys is on the system and virtualization-based security is enabled. The update is not really the villain here. The villain is a disc-burning driver from software you probably forgot you installed, and the update just finally refused to load it.

## The ghost of a DVD burner

PxHlpa64.sys comes from Corel's PxEngine library, which started life at Sonic Solutions. It shipped with Adobe Photoshop Elements 9, released in 2010, and with older Roxio, Corel, and Sonic disc-burning software. Here is the part that catches people: the driver stays behind when you stop using the software, and it stays on machines that never had a DVD drive at all. Plenty of PCs carry it like a souvenir from a program uninstalled years ago.

So why does it break now? The trigger is virtualization-based security, the Windows feature that powers Memory Integrity, Credential Guard, and Kernel Data Protection. When VBS is on, Windows cannot load PxHlpa64.sys version 3.1.16 or earlier during startup, so the boot dies before the desktop appears. Version 3.1.17 and later load fine. Neowin notes the October preview update also switched Memory Integrity on by default, which is why a driver that sat quietly for years suddenly matters.

The failure started with KB5127936, the October 28 preview update, and it carries into every update since, including the November 10 Patch Tuesday release KB5132061. Microsoft lists Windows 11 versions 24H2, 25H2, 26H1, and 26H2 as affected. Windows Server is not. Microsoft says a permanent resolution is planned for the coming days, but you do not need to wait for it.

![An open DVD drive tray with a disc above it](https://img.myloview.se/vaggdekor/dvd-brannare-isolerat-700-25382260.jpg){: width="350" }
*The culprit is a driver from the disc-burning era. It can linger on your PC for years after the software that installed it is gone. (Photo: Myloview)*

## The fix: rename one file from the recovery environment

If your PC still boots, skip ahead to the version check below. If it does not, here is the whole repair. You need nothing except the PC itself and, if you use BitLocker, your recovery key. Microsoft warns BitLocker users may need it before the recovery environment lets you touch system files, so grab it from another device first if you can.

1. **Force the recovery environment.** Turn the PC on. As soon as the manufacturer logo or the spinning dots appear, hold the power button for about five seconds to force it off. Do that twice. On the third boot, Windows loads Automatic Repair.
2. **Open a Command Prompt.** Pick **Troubleshoot**, then **Advanced options**, then **Command Prompt**.
3. **Find the right drive letter.** Inside the recovery environment, your Windows drive is often not C:. Microsoft publishes a one-line loop that hunts for the file and prints the exact rename command for your setup:

   ```
   for %d in (C D E F G H I J K L M N O P Q R S T U V W Y Z) do @if exist %d:\Windows\System32\drivers\PxHlpa64.sys echo ren %d:\Windows\System32\drivers\PxHlpa64.sys PxHlpa64.sys.old
   ```

4. **Run the rename command it prints.** It looks like `ren D:\Windows\System32\drivers\PxHlpa64.sys PxHlpa64.sys.old`, with whatever letter it found in place of D:. Renaming instead of deleting is deliberate. Windows simply skips a driver it cannot find, and you keep the original file around in case you ever need it back.
5. **Type `exit`, pick Continue, and let the PC restart.** It should boot straight to your desktop.

![A laptop showing the Windows Automatic Repair screen (Photo: Marple Tech)](https://www.marpletech.co.uk/images/failedrepair_help_hub.webp){: width="350" }
*This is the screen that starts the repair. Pick Advanced options, not Shut down.*

That is the entire fix, and it is Microsoft's own workaround, not a forum hack. The driver is the only thing being removed from the boot path. Your files, apps, and settings are untouched.

## After you are back in, finish the job

Renaming the file gets you booting, but the old software can put the bad driver back. Do one of these two things while you still remember the morning:

- **Update the software that installed it.** A newer Roxio, Corel, or Adobe release ships driver 3.1.17 or later, which loads fine with VBS on.
- **Uninstall it if you no longer use it.** Settings, then Apps, then Installed apps. If nothing on your PC burns discs anymore, and be honest, it probably does not, removing the program removes the reason the driver exists at all.

A couple of community alternatives exist if the rename route gives you trouble. Winhelponline's write-up notes Safe Mode still boots on affected machines, which lets you delete the driver service and remove its LowerFilters registry entry from inside Windows instead. And some users report that switching virtualization off in the BIOS gets the PC booting long enough to remove the driver, then switching it back on. I would try the official rename first. It is the shortest path and the one Microsoft actually stands behind.

## Check before you update

If your PC still boots normally, a one-minute check saves you from ever meeting this problem. Open `C:\Windows\System32\drivers`, find PxHlpa64.sys, right-click it, and open Properties, then the Details tab. If the file version reads 3.1.16 or lower, update the software or uninstall it, then run Windows Update as normal. If the file is not there at all, you were never at risk, and you can stop worrying about this one.

That is really the story of this bug. Not a broken update, not a dying drive, just a leftover driver from the era when burning a DVD was a normal thing to do on a Tuesday. It took Microsoft until December 2 to confirm it, but the repair was always one rename away.

## Frequently asked questions

**Which Windows update causes the boot loop?**
The problem started with KB5127936, the October 28, 2026 preview update, and carries into later updates including the November 10 Patch Tuesday release KB5132061. It affects Windows 11 versions 24H2, 25H2, 26H1, and 26H2 with virtualization-based security enabled.

**What is PxHlpa64.sys?**
It is a kernel driver from Corel's PxEngine disc-burning library, originally from Sonic Solutions. It was installed by Adobe Photoshop Elements 9 and older Roxio, Corel, or Sonic disc-burning software, and it can stay on your PC long after you stop using that software. Versions 3.1.16 and earlier fail to load when virtualization-based security is on; 3.1.17 and later are fine.

**Will renaming the driver delete my files?**
No. Renaming PxHlpa64.sys to PxHlpa64.sys.old only stops Windows from loading that one driver at startup. Your files, apps, and settings are untouched. After you boot back in, update or uninstall the software that installed the driver so the old version does not come back.

**Is there a permanent fix coming?**
Microsoft says it is working on a resolution planned for release in the coming days, as of its December 2 confirmation. Until then, the rename workaround is the official fix, and checking the driver version before updating prevents the problem entirely.
