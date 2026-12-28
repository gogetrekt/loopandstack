---
title: "PocketNT Runs Windows Apps on Your Android Phone"
date: 2026-12-28 09:49:00 +0700
categories: [Mobile]
tags:
  - pocketnt
  - android
  - windows 11
  - arm64
  - prism
description: "PocketNT runs real Windows programs on Android with no virtual machine and no root. ARM64 apps run natively, x64 apps use Microsoft's Prism translator."
author: marcus
image:
  path: /assets/img/posts/pocketnt-windows-android-lead.svg
  alt: "PocketNT's Start menu over the Windows 11 wallpaper, running on a Pixel 10 Pro (Image: PocketNT project)"
og_image: /assets/og/pocketnt-runs-windows-apps-on-your-android-phone.png
faq:
  - q: "Does PocketNT need root or a computer?"
    a: "No. You install the APK from the project's GitHub releases on the phone itself, and setup happens on the phone alone. You do need an arm64 phone or tablet on Android 12 or later, about 13GB of free space, and a license for Windows 11."
  - q: "Which Windows programs run in PocketNT?"
    a: "ARM64 programs run natively, and since version 0.2.0 x64 programs run through Prism, the translator built into Windows 11 for Arm. The project lists Edge, Firefox, Visual Studio Code, LibreOffice, VLC, 7-Zip, Notepad++, Git, Node.js and Python among the programs that work, plus x64 builds of Audacity, Obsidian, qBittorrent and RetroArch. Microsoft Store and other packaged apps do not run yet, and neither do 32-bit programs in the current release."
  - q: "Is PocketNT a virtual machine?"
    a: "No. PocketNT is a user-mode NT kernel. It loads unmodified Windows programs and Microsoft's own DLLs into ordinary Android processes, where ARM64 code runs directly on the phone's CPU, and it answers the system calls those programs make. There is no emulated PC and no second operating system booting underneath."
  - q: "Is PocketNT safe to use?"
    a: "Programs run with the rights of the Android app that hosts them, and nothing more. Inside PocketNT, though, Windows' own boundaries are not enforced: file permissions, restricted tokens and app containers are kept but not checked, and a browser sandbox protects less than it does on Windows. The project's own warning is plain. Do not use PocketNT to open what you do not trust."
---

Every few years someone tries to put Windows on a phone, and it usually means a virtual machine chewing through your battery to emulate a PC your phone never was. [PocketNT](https://github.com/everettjf/PocketNT) skips that entirely. It runs real Windows programs on Android with no VM, no root, and no computer involved in setup. I have seen a lot of clever phone tricks. This one made me sit up.

The trick is that your phone already speaks the right language. Modern Android phones and Windows on Arm PCs both run on ARM64 processors, so a Windows program built for ARM64 does not need its instructions translated at all. It needs something to answer when it asks Windows for a file, a window, or a network socket. PocketNT is that something: a user-mode NT kernel, written from scratch, that loads unmodified Windows programs and Microsoft's own DLLs into ordinary Android processes and services the system calls they make.

## What actually runs

The list is longer than a proof of concept has any right to be. The project names Microsoft Edge, Firefox, Visual Studio Code, LibreOffice, Paint.NET, VLC, 7-Zip, Notepad++, Git, Node.js and Python, along with Windows' own Notepad, Registry Editor and Task Manager. Explorer windows browse, copy and rename. There is a desktop with icons and a Recycle Bin, a clipboard shared with Android, your phone's files exposed as a drive, and PocketNT's own Start menu, taskbar and notification area, because the real Windows 11 shell is a packaged app and packaged apps do not run yet.

![Windows File Explorer running in PocketNT on a Pixel 10 Pro](/assets/img/posts/pocketnt-explorer.svg)
*File Explorer, with the old ribbon, running on a Pixel 10 Pro. The taskbar underneath is PocketNT's own. (Image: PocketNT project)*

Underneath, .NET 10 and .NET Framework 4.8 work, WinForms and WPF included, along with PowerShell 5 and 7, Electron apps, and MSI installers that register properly in Start. Direct3D 11 draws on the phone's GPU through Vulkan, sound plays and records through Android's audio, and sockets, DNS, HTTPS and even `ping` behave. That is not a demo. That is a working, if young, Windows environment.

Then there is the part that should not work. Most Windows software in the wild is still built for Intel and AMD processors, the x64 kind. Since PocketNT 0.2.0, those programs run too, through Prism, the translator Microsoft ships inside Windows 11 for Arm. PocketNT did not write a translator. It taught its kernel what Prism expects from a real Windows kernel, including a second view of the system DLLs, so only the program's own code gets translated while Microsoft's libraries stay native ARM64. In the project's own test, the x64 build of 7-Zip reached 80 percent of its ARM64 version's benchmark score on the same phone. For translated code on a phone, that is a number worth bragging about.

![LibreOffice Calc for x64 running in PocketNT with a sales table and chart](/assets/img/posts/pocketnt-libreoffice-calc-x64.svg)
*The x64 build of LibreOffice Calc, chart and all, running through Prism. (Image: PocketNT project)*

The x64 list already includes LibreOffice, Audacity 4, Obsidian, qBittorrent, RetroArch, ScummVM, Chocolate Doom, MPC-HC, Node.js and Python, with Direct3D 11 and sound. Where a program offers an ARM64 build, take that one. It starts faster, and the project says so plainly.

## How it pulls this off

The mechanism is elegant enough that I want to walk through it once. PocketNT maps `ntdll.dll` and the program into memory, sets up what Windows would normally set up, and lets Microsoft's own loader do the rest. When Windows code executes a system call instruction, the processor raises a signal, PocketNT catches it with seccomp, and serves the call itself. It reads the call numbers from the DLLs at startup, so it is not welded to one Windows build.

Every Windows process is a real Android process. Registry changes and shared kernel objects live in memory all of them map, and the DLLs programs share exist in the phone's memory once, not once per program. The desktop icons and folder windows are Microsoft's code. Start, the taskbar and notifications are a small program of PocketNT's own. It is clean-room work, written from public documentation and from watching what programs ask for at runtime, and the developer credits iDroid, which runs iOS on Android, for the original idea. PocketNT itself is GPL-3.0. Windows and the programs you run keep their own licenses, which matters in a moment.

![PowerShell on the PocketNT desktop on a Pixel 10 Pro](/assets/img/posts/pocketnt-powershell.svg)
*PowerShell on the desktop. Yes, on a phone. (Image: PocketNT project)*

Touch is handled the way you would hope. A tap is a click, a long press is a right click, one finger scrolls and two zoom. There is also a mouse mode that turns the screen into a trackpad with a drawn pointer, for the programs that still assume one.

## The fine print, which is real

Here is where I slow down, because the caveats decide whether you should install this today. PocketNT is days old. Version 0.1.0 was its first public release, the current release is 0.2.3, and the project says outright that many programs will not start yet. It has been tested on exactly one device, a Pixel 10 Pro, running Windows 11 Pro 26H2, build 26300.10251, in English and Simplified Chinese. The developer has no other phones to test on and is asking owners of other hardware to report what works. Your mileage will vary, and nobody can tell you by how much yet.

You also need to bring your own Windows. The APK contains no Windows files. During setup it downloads Windows 11 for Arm from Microsoft's servers, about 6.4GB, checks it and installs it, in English or Simplified Chinese. Budget about 13GB of free space, an arm64 phone or tablet on Android 12 or later, and a Windows 11 license. No root, no PC, but that license is on you, and a key covering your desktop may not cover your phone.

The unsupported list is specific: Microsoft Store and other packaged apps, which includes the Windows 11 Start menu, taskbar and Settings, plus printing, AAC sound, and Windows' own firewall and task scheduler. Thirty-two-bit programs do not run in the current release either, and that catches many 64-bit programs' 32-bit installers. PocketNT can often pull the real program out of such an installer, and ZIP, portable and MSI downloads dodge the problem. Support for 32-bit programs is already in the changelog for 0.2.5, marked not out yet, along with Android 10 and 11 support. This project moves fast enough that today's limit list has a short shelf life.

Security deserves its own sentence. Programs run with the rights of the Android app hosting them and no more, so PocketNT cannot reach beyond what Android allows it. Inside, though, Windows' own boundaries are not enforced. File permissions, restricted tokens and app containers are recorded but not checked, and a browser's sandbox protects less than it does on a real Windows PC. Treat it like a workshop, not a vault. Do not open anything in there that you do not trust.

## My take

I think this is the most interesting thing to happen to Windows on phones since Microsoft gave up on it, precisely because it refuses to emulate anything. The phone's processor does the work, Microsoft's own libraries do the heavy lifting, and one developer's kernel answers the phone when programs call home to an operating system that is not there.

Should you install it? If you have a spare Pixel-class phone, 13GB to burn, and a Windows license, yes, and report what breaks, because that is how the tested list grows. If this would go on your only phone and you need a specific Windows program to work for your job on Monday, wait. One tested device and a version number starting with 0.2 is the project being honest with you. Believe it, and enjoy watching where this goes.

## Frequently asked questions

**Does PocketNT need root or a computer?**

No. You install the APK from the project's GitHub releases on the phone itself, and setup happens on the phone alone. You do need an arm64 phone or tablet on Android 12 or later, about 13GB of free space, and a license for Windows 11.

**Which Windows programs run in PocketNT?**

ARM64 programs run natively, and since version 0.2.0 x64 programs run through Prism, the translator built into Windows 11 for Arm. The project lists Edge, Firefox, Visual Studio Code, LibreOffice, VLC, 7-Zip, Notepad++, Git, Node.js and Python among the programs that work, plus x64 builds of Audacity, Obsidian, qBittorrent and RetroArch. Microsoft Store and other packaged apps do not run yet, and neither do 32-bit programs in the current release.

**Is PocketNT a virtual machine?**

No. PocketNT is a user-mode NT kernel. It loads unmodified Windows programs and Microsoft's own DLLs into ordinary Android processes, where ARM64 code runs directly on the phone's CPU, and it answers the system calls those programs make. There is no emulated PC and no second operating system booting underneath.

**Is PocketNT safe to use?**

Programs run with the rights of the Android app that hosts them, and nothing more. Inside PocketNT, though, Windows' own boundaries are not enforced: file permissions, restricted tokens and app containers are kept but not checked, and a browser sandbox protects less than it does on Windows. The project's own warning is plain. Do not use PocketNT to open what you do not trust.
