---
title: "Windows 11 Search Is Finally Native"
date: 2026-12-11 09:05:00 +0700
categories: [Software]
tags: [windows-11, windows-search, kb5135566, winui-3, bing, microsoft]
description: "Microsoft rebuilt Windows 11 Search as a native WinUI 3 app in the December update KB5135566. It is faster, it can toggle settings from the results, and you can finally switch Bing off."
author: daniel
image:
  path: /assets/img/posts/windows-11-search-lead.svg
  alt: "The new Windows 11 Search panel with recent files and an inline action to turn on do not disturb (Screenshot: Microsoft)"
og_image: /assets/og/windows-11-search-is-finally-native.png
faq:
  - q: "Do I get the new Search just by installing the December update?"
    a: "Not necessarily. KB5135566 carries the new Search, but Microsoft is switching it on gradually and in English first. Your PC may need days after the update before the new panel appears, and there is no toggle to force it."
  - q: "How do I turn off web results in Windows Search?"
    a: "Open Settings, then Privacy and security, then Search. Expand Show suggested search results and switch off Web Searches and Microsoft Store. Local results keep working exactly as before."
  - q: "Does the new Search work from the Start menu?"
    a: "Not yet. Searching from the Start menu still shows the old experience. The new panel appears from the taskbar search box or by pressing Windows key plus S. Microsoft says Start menu support is coming in 2027."
  - q: "Did the December update break Bluetooth calling?"
    a: "Yes, for some PCs. Microsoft confirmed on December 9 that KB5135566 can break Bluetooth hands-free calling, and shipped an out-of-band fix, KB5143579, on December 10. Install that update, or check for updates again, if your headset calls stopped working."
---

Every time I pressed Windows key plus S, my PC quietly opened a web browser. Not Edge the app, but a slice of Edge running inside the search box, loading a page full of web suggestions and store promotions before it got around to showing me the app I had already typed the name of. That was Windows Search for years: a browser in a taskbar costume.

The December update, KB5135566, finally ends that. Microsoft rebuilt Search from scratch as a native app, and the change is the most useful thing in the last Windows 11 update of 2026. It is also a reminder of how Microsoft ships things: the good version arrives gradually, in English only, and the same update broke Bluetooth calling for some people before a fix followed two days later.

## What actually changed

The old Search ran on WebView2, which meant every query spun up Edge processes in the background. The new one is built on WinUI 3, Microsoft's native interface framework, so there is no browser runtime hiding underneath. In Windows Latest's testing, the new Search used 26.3 MB of RAM, roughly 15 to 20 percent less than the old one. That is not a number that will change your life, but it is the difference between a search box that feels instant and one that visibly thinks about it.

The layout changed too, and this is the part I like. The old panel split your screen in two: results on the left, a big preview pane on the right. Microsoft says its own data showed nearly every click landed on the results list anyway, so the preview pane is gone. Everything now sits in one compact list, with the search box at the bottom. File results carry more detail than before, so you can see when a file was last modified, where it is saved, and who created it without opening it.

![Inline previews of a PowerPoint deck, a Word document, and a photo inside Windows Search results](/assets/img/posts/windows-11-search-previews.svg){: width="350" }
*Inline file previews in the new Search (Screenshot: Microsoft)*

## It does things now, not just finds them

The real upgrade is inline actions. Type a plain phrase and Search carries it out instead of pointing you at a Settings page. "Switch to dark mode" flips the theme. "Turn on Bluetooth" turns it on. "Dim my screen" and "mute" work the same way, and so does "arrange windows on screen" if your desktop is a mess. Microsoft says phone actions through Phone Link are coming next, so you will be able to send a text from the search box too.

![Windows Search switching the system to dark mode from the results list](/assets/img/posts/windows-11-search-dark-mode.svg){: width="350" }
*An inline action switching to dark mode (Screenshot: Microsoft)*

I have wanted this since Windows 8, when Search first started pretending a local query needed the internet. A search box that can toggle a setting is a small thing, but it is the difference between a launcher and a billboard. Microsoft is also, finally, letting you take the billboard down.

## Turning off Bing

This is the change most people will actually feel. Open Settings, then Privacy and security, then Search, expand Show suggested search results, and switch off Web Searches and Microsoft Store. That is it. No registry edit, no group policy, no third party tool. Your searches stay on your PC, and the results list stops padding itself with web pages and app store listings you never asked for.

![The Privacy and security Search settings page with Web Searches and Microsoft Store switched off](/assets/img/posts/windows-11-search-bing-off.svg){: width="350" }
*Web and Store suggestions switched off (Screenshot: Windows Latest)*

Microsoft first added these toggles in a July preview, after years of complaints, and the December update makes the whole package permanent. If you have ever typed a filename and watched Search answer with a Bing result for a product you do not want, this is the fix. Keep the toggles off and Search becomes what it should have been all along: a way to find things on your own computer.

## How to get it

Install the December update first. Open Settings, then Windows Update, then Check for updates, and install KB5135566. It moves Windows 11 26H2 to build 26300.10248 and 25H2 to 26200.10248, and it covers 24H2 Enterprise and Education editions too. Restart when it asks.

Then wait. Installing the update does not guarantee the new Search shows up at once, because Microsoft is rolling it out gradually and English is the only supported language for now. If the panel still looks like the old one, you are in the waiting group, and there is no switch to jump the queue. Press Windows key plus S or click the taskbar search box to check: the new one is obvious, a single list with the search box at the bottom. Searching from the Start menu still brings up the old experience, which Microsoft says it will replace in 2027.

Two caveats before you install. First, the same update fixes the boot loop that stopped some PCs from starting after recent updates, the one caused by the old PxHlpa64.sys disc-burning driver. If your machine was hit by that, this update is the repair. I wrote up [the manual fix earlier this month](/posts/windows-update-broke-your-boot-fix-it-in-minutes/), and it is worth reading if you are still stuck on a machine that will not boot.

Second, the update broke something on its way in. Microsoft confirmed on December 9 that KB5135566 can break Bluetooth hands-free calling, so a paired phone or headset connects but calls do not go through. An out-of-band fix, KB5143579, shipped on December 10 and takes 26H2 to build 26300.10251. If your calls stopped working after the December update, check for updates again and install it. A Phone Link app update is also planned to restore the same feature. I am not going to pretend a mandatory security update breaking phone calls is fine. It is the usual Microsoft tax, and this time the fix arrived in two days instead of two months, which counts as progress around here.

The same update also rebuilds the Run dialog in the same native framework, though that stays optional, and search inside This PC now runs through the Windows search index instead of its own slower path. Microsoft is skipping its usual late-December preview update, so this is the last Windows 11 release of 2026, and the next changes arrive in January.

Search spent a decade as the place Microsoft showed you things you did not ask for, running on a browser engine it did not need. The native rebuild fixes the architecture, the toggles fix the clutter, and the inline actions finally give the box a reason to exist beyond finding files. If this update has you rethinking what Microsoft ships by default, [these free replacements for the built-in apps](/posts/replace-windows-11-built-in-apps-for-free/) are the next thing to look at. The rollout is slow and the Bluetooth bug was sloppy, but the direction is right, and for once the search box is on your side.

## Frequently asked questions

**Do I get the new Search just by installing the December update?**
Not necessarily. KB5135566 carries the new Search, but Microsoft is switching it on gradually and in English first. Your PC may need days after the update before the new panel appears, and there is no toggle to force it.

**How do I turn off web results in Windows Search?**
Open Settings, then Privacy and security, then Search. Expand Show suggested search results and switch off Web Searches and Microsoft Store. Local results keep working exactly as before.

**Does the new Search work from the Start menu?**
Not yet. Searching from the Start menu still shows the old experience. The new panel appears from the taskbar search box or by pressing Windows key plus S. Microsoft says Start menu support is coming in 2027.

**Did the December update break Bluetooth calling?**
Yes, for some PCs. Microsoft confirmed on December 9 that KB5135566 can break Bluetooth hands-free calling, and shipped an out-of-band fix, KB5143579, on December 10. Install that update, or check for updates again, if your headset calls stopped working.
