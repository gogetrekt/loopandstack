---
title: "Replace Windows 11's Built-in Apps for Free"
date: 2026-12-01 20:20:00 +0700
categories: [Software]
tags: [windows-11, notepad-plus-plus, imageglass, vlc, paint-net, thunderbird, sharex, open-source, free-software]
description: "Six free open-source apps that replace Windows 11's built-ins, without the Copilot buttons, the nags, or the slow load times. Versions checked December 1, 2026."
author: jonas
image:
  path: /assets/img/posts/windows-11-apps-lead.svg
  alt: "A laptop on a desk running Windows 11 with the Start menu open (Photo: Upgrade to Windows 11)"
og_image: /assets/og/replace-windows-11-built-in-apps-for-free.png
faq:
  - q: "Is it safe to replace Windows 11's built-in apps?"
    a: "Yes, as long as you download from the project's official site. Every app in this list is open source with a public release history, and none of them touches system files. You are not uninstalling anything, just using a different app for the same job."
  - q: "Can I uninstall the built-in apps after switching?"
    a: "Some of them, yes, from Settings, then Apps, then Installed apps. Notepad, Photos, and Media Player can all be uninstalled that way. I leave them installed and just change the defaults, because a Windows update can reinstall them anyway and they cost almost no disk space sitting idle."
  - q: "Do these replacements work on Windows 10 too?"
    a: "Most of them do. Notepad++, VLC, Thunderbird, and ShareX all still support Windows 10. Paint.NET 5.2 needs Windows 10 version 21H2 or newer, and ImageGlass 10 needs Windows 10 version 1809 or newer. Check the download page for your exact build."
  - q: "Are these apps really free, or free with a catch?"
    a: "The six apps here are free in the real sense: no trial clock, no locked features that matter, no ads. ImageGlass and Paint.NET both sell an optional paid edition, but the free download is the full app. VLC, Notepad++, Thunderbird, and ShareX have no paid tier at all."
---

Microsoft spent two years cramming Copilot into every app that ships with Windows 11. Notepad got a Copilot button. Photos got one. So did Snipping Tool. Then, earlier this year, Microsoft started quietly pulling them back out again. The Ask Copilot buttons disappeared from Snipping Tool and Photos, and Notepad's Copilot icon got renamed to Writing Tools. I read that as an admission, and I stopped waiting for Microsoft to finish cleaning up its own apps.

The six replacements below are free, open source, and actively maintained, with every version number checked on the day I wrote this, December 1, 2026. None of them shows ads, none asks you to sign in, and none will change under you in the next feature update. Install one or install all six.

## Notepad becomes Notepad++

Windows Notepad is fine for a shopping list. The moment you open a config file, a log, or anything with more than a few hundred lines, it starts to feel thin. Tabs help, but the AI writing features want a Microsoft account sign-in, a strange price for a text editor.

Notepad++ has been the obvious answer for about twenty years, and it is still getting serious updates. The current release is 8.9.9.1, from November 11, 2026, and the release before it fixed six security flaws. You get tabbed editing, syntax highlighting for dozens of languages, regex find and replace across files, and a plugin system that adds everything from JSON formatting to FTP editing. It opens instantly, because there is nothing in it trying to sell you anything.

Get it from [notepad-plus-plus.org](https://notepad-plus-plus.org/). If you are running anything older than 8.9.9, update. Those six fixes are the kind you do not want to sit on.

## Photos becomes ImageGlass

The Photos app opens slowly, and opening a photo should be the fastest thing a computer does. ImageGlass opens the image and gets out of the way. It handles more than 90 formats, including WEBP, AVIF, HEIC, SVG, and camera raw files, which is the part that actually matters when someone sends you a file your viewer refuses to open.

Version 10 is the interesting one. It arrived in August 2026 as a complete rewrite on .NET and Avalonia, which means the same app now runs natively on Windows, macOS, and Linux. The current build is 10.0.6.906. The free edition is now called ImageGlass Classic and stays open source under the GPLv3. A Pro edition costs $14.90 one-time, but it only adds extras like an HDR tone mapper and a file watcher. The viewer itself is free.

![ImageGlass 10 running on Windows, macOS, and Linux, in dark and light themes](/assets/img/posts/imageglass-10-banner.svg){: width="350" }

*Image: ImageGlass*

One thing to know before you install it: version 9 is in a six-month hotfix window and then reaches end of life. If you are still on 9, this is the moment to move to 10.

## Media Player becomes VLC

This is the least controversial swap on the list. VLC plays almost anything you throw at it without a codec pack, a Microsoft Store detour, or a prompt to buy a codec. DVDs, network streams, half-broken downloads. It just plays them.

The current desktop release is 3.0.24, from September 22, 2026, and it is worth updating for even if you installed VLC years ago and forgot about it. VideoLAN calls it a major security update, with more than 130 fixes across VLC and its bundled libraries, an FFmpeg upgrade from 4.4 to 8.1.2, and updates to 49 third-party libraries. The next big version, VLC 4.0, is still in development, so 3.0.24 is the stable one to grab.

Get it from [videolan.org](https://www.videolan.org/). If a file will not play in Media Player, it will almost certainly play in VLC.

## Paint becomes Paint.NET

Paint got layers and a background remover, and I will give Microsoft credit for that. But it is still a sketchpad. Paint.NET sits in the gap between Paint and Photoshop, and that gap is where most real image work happens: cropping screenshots, resizing, annotating, cleaning up a photo, making a thumbnail.

Version 5.2 landed November 10, 2026, and it is a bigger release than the number suggests. The layer rendering engine was rewritten around 32-bit floating point, the file-type plugin system is new, it runs on .NET 11, and it adds eight effects: Linocut, Mosaic, Pointillism, Stained Glass, Ordered Dither, Spherize, Waves, and Halftone. The classic desktop edition is a free download from [getpaint.net](https://www.getpaint.net/), and the paid Store edition exists to support development, not to unlock features.

The honest limit: text cannot be re-edited once you commit it, and 16-bit editing is on the roadmap for version 6.0, not in this release. If you live in Photoshop, this will not replace it. If you live in Paint, it will feel like moving up two weight classes.

## Mail and Calendar become Thunderbird

Microsoft killed Mail and Calendar and replaced them with the new Outlook, which wants a Microsoft account and keeps steering you toward Microsoft 365. Thunderbird is the escape hatch, and it is a better mail app than the thing it replaces.

It handles Gmail, Outlook.com, Yahoo, and any plain IMAP account in one inbox, with a calendar and task list built in and an add-on library for the rest. The current release is Thunderbird 161, from late November 2026, and the 153 ESR line added native Exchange support, which used to be the one reason work accounts needed Outlook.

Download it from [thunderbird.net](https://www.thunderbird.net/). Setup takes about two minutes per account: type your address, type your password, and Thunderbird finds the server settings itself. It will not look like Outlook, though. If your muscle memory is the priority, stay put. If your inbox is the priority, switch.

## Snipping Tool becomes ShareX

Snipping Tool is genuinely good at taking a screenshot. ShareX is good at everything that happens after you take one. Capture a region, annotate it with arrows and blur, run text recognition on it, and upload it or save it, all without opening another app.

Version 22.5.0 came out November 26, 2026. The 22 series rebuilt the interface and added native screen recording without FFmpeg, and the latest release swaps Windows text recognition for PaddleOCR, which reads text in more than 100 languages and runs locally. Fair warning: the 22.0.0 rebuild shipped in October with a stability warning from its own developers, who said to expect it to be less stable than usual. Five patch releases later, 22.5.0 is the one to install. If you want the older interface, ShareX Classic continues the version 21 line separately.

![ShareX's image editor annotating its own logo](/assets/img/posts/sharex-screenshot.svg){: width="350" }

*Screenshot: ShareX*

The learning curve is real: the settings window can feel like a cockpit. Set it up once, pick a hotkey for region capture, and ignore the rest until you need it.

## Setting them as defaults

Installing the apps is the easy half. The second half is telling Windows to use them: Settings, then Apps, then Default apps, where you set ImageGlass for images, VLC for video and audio, and Notepad++ for text. Or right-click a file, choose Open with, and tick Always use this app.

## The swaps at a glance

| Built-in app | Replacement | Current version | Price |
|---|---|---|---|
| Notepad | Notepad++ | 8.9.9.1 | Free |
| Photos | ImageGlass Classic | 10.0.6.906 | Free |
| Media Player | VLC | 3.0.24 | Free |
| Paint | Paint.NET | 5.2 | Free |
| Mail and Calendar | Thunderbird | 161 | Free |
| Snipping Tool | ShareX | 22.5.0 | Free |

Every app here is free with no ads, no account, and no trial clock. ImageGlass and Paint.NET both offer a paid edition, but the free download is the full app in both cases, and the other four have no paid tier at all.

## What I kept

I did not replace everything. Windows Terminal is already good, Calculator is fine, and Clock does its job without bothering anyone. The point was never to purge Microsoft from the machine, only to fix the six apps that kept getting in my way. Start with the one that annoys you most. For me that was Photos, and it took about ninety seconds to never think about it again.

## Frequently asked questions

**Is it safe to replace Windows 11's built-in apps?**

Yes, as long as you download from the project's official site. Every app in this list is open source with a public release history, and none of them touches system files. You are not uninstalling anything, just using a different app for the same job.

**Can I uninstall the built-in apps after switching?**

Some of them, yes, from Settings, then Apps, then Installed apps. Notepad, Photos, and Media Player can all be uninstalled that way. I leave them installed and just change the defaults, because a Windows update can reinstall them anyway and they cost almost no disk space sitting idle.

**Do these replacements work on Windows 10 too?**

Most of them do. Notepad++, VLC, Thunderbird, and ShareX all still support Windows 10. Paint.NET 5.2 needs Windows 10 version 21H2 or newer, and ImageGlass 10 needs Windows 10 version 1809 or newer. Check the download page for your exact build.

**Are these apps really free, or free with a catch?**

The six apps here are free in the real sense: no trial clock, no locked features that matter, no ads. ImageGlass and Paint.NET both sell an optional paid edition, but the free download is the full app. VLC, Notepad++, Thunderbird, and ShareX have no paid tier at all.
