---
title: "Firefox 162 Imports Your Arc Data"
date: 2026-12-09 08:05:00 +0700
categories: [Software]
tags: [firefox-162, firefox, arc-browser, browser-migration, mozilla]
description: "Firefox 162 can finally import your Arc spaces and favorites as bookmarks, and it lands two weeks before Arc stops working for good on December 22."
author: daniel
image:
  path: /assets/img/posts/firefox-162-arc-import-lead.svg
  alt: "A hand dragging browser tabs across a laptop screen (Photo: Lifehacks24)"
og_image: /assets/og/firefox-162-imports-your-arc-data.png
faq:
  - q: "When does Arc stop working?"
    a: "December 22, 2026. Arc for Mac and Windows stops opening, Arc accounts are deactivated, and The Browser Company deletes account data within 30 days. December 15 is the last day to request a copy of your Arc account data."
  - q: "What does Firefox 162 import from Arc?"
    a: "Your Arc spaces and favorites, which arrive as bookmarks. Because Arc is built on Chromium, the import wizard may also offer browsing history, saved passwords, and form data."
  - q: "Do my Arc Spaces stay Spaces in Firefox?"
    a: "No. Firefox has no Spaces, so each Space becomes a bookmark folder on the bookmarks toolbar, holding that Space's pinned tabs and folders. Your links survive, but the sidebar layout does not."
  - q: "Do I need Arc installed to run the import?"
    a: "Yes. Keep Arc installed on the same Mac or Windows computer until the import finishes, because Firefox reads Arc's data from the local installation."
---

Arc dies on December 22. Not the slow kind of dying, where a browser stops getting updates and limps along for years. On that date Arc stops opening on Mac and Windows, accounts get deactivated, and The Browser Company deletes your account data within 30 days. If your tabs and Spaces are still sitting in Arc that morning, they are gone.

Firefox 162, [released December 8](https://www.mozilla.org/en-US/firefox/162.0/releasenotes/), is the lifeboat that showed up just in time. It can finally import your data from Arc, bringing your spaces and favorites over as bookmarks. My verdict up front: run the import this week, while Arc still opens. Just know what you are getting. Your links survive. Your Spaces do not, at least not as Spaces.

## Fourteen days is not a lot of time

The Browser Company [announced the shutdown](https://shutdownwatch.com/shutdowns/arc/) on October 22, and it has been staged ever since. New Arc accounts closed immediately. On November 23, Arc Search on iOS and Android lost its AI features, sign-in, and tab sync. December 15 is the last day to request a copy of your Arc account data. Then December 22 is the hard stop: no opening Arc, no signing in, no retrieving anything later. The company says it will no longer be able to retrieve your Arc account data after that date.

That is why the timing of Firefox 162 matters. Mozilla's release calendar had it due December 8, and it landed on schedule, which leaves a two-week window between a working importer and a dead browser. Two weeks sounds comfortable until you remember that most people only think about migrating on the weekend, or after the first reminder email they actually read. I would not leave this one to December 21.

## What comes over, and what does not

Here is the honest version, because the release note is one cheerful sentence and the reality has edges. Firefox imports your Arc spaces and favorites as bookmarks. [Each Space becomes a bookmark folder](https://supasidebar.com/blog/arc-browser-to-firefox) on the bookmarks toolbar, holding that Space's pinned tabs and folders. Your favorites become bookmarks too. Because Arc is built on Chromium, the wizard may also offer the same categories Firefox already pulls from Chrome: browsing history, saved passwords, and form data. The exact list depends on the source browser, so check what the wizard actually offers before you click through.

What stays behind is just as important. Only pinned items come across, so unpinned tabs are left in Arc. Split views get flattened into separate links. Little Arc windows are skipped. And the thing Arc fans will feel most: there is no sidebar of color-coded Spaces waiting for you in Firefox. You get folders. Folders work, and you can nest them, rename them, and drag links between them, but they are not the same workspace you built in Arc.

![Five color-coded Arc Spaces side by side in the Arc sidebar](/assets/img/posts/firefox-162-arc-spaces.svg){: width="350" }
*Arc's Spaces, side by side. This is the layout Firefox flattens into bookmark folders. (Screenshot: Note)*

If keeping Spaces as Spaces is non-negotiable, Firefox is the wrong destination and you should know that before you migrate. Dia, The Browser Company's own replacement, turns your Spaces into Profiles and carries over passwords and extensions. Zen, a browser built on Firefox, has its own Arc import that keeps Spaces as Zen Spaces. Both are real options. But if you were heading to Firefox anyway, or you just want a browser that will still exist next year, the built-in importer is the easy path.

## Run the import in five minutes

You need Firefox 162 or newer, and Arc still installed on the same Mac or Windows machine. Arc never shipped for Linux, so this is a Mac and Windows story. Then:

1. Update Firefox first. Open the menu, go to Help, then About Firefox, and let it pull 162. If it says you are up to date on an older version, grab the installer from Mozilla and run it.
2. Open the import wizard. The quickest route is Firefox menu, then Settings, then Account and sync, then Import Data under Import browser data. The other route is Bookmarks, then Manage bookmarks, then Import and Backup, then Import Data from Another Browser.
3. Choose Arc in the wizard. If you have more than one Arc profile, pick the one holding the Spaces and favorites you care about.
4. Review the data categories the wizard offers and tick what you want. If it asks for your system password, that is normal: Firefox needs permission to read Arc's locally stored data.
5. Click Done, then check your work before you touch Arc again. Open the bookmarks toolbar, look inside a Space folder or two, and open a favorite from each one. Click a site that needs a login and confirm the password came over.

That last step is the one people skip, and it is the only one that matters. An import that reports success but dropped half your favorites is worse than one that visibly fails, because you only find out after Arc is gone.

## After the import, do the boring checks

Give Firefox a day or two of real use before you uninstall anything. Open a favorite from each Space folder. Log in somewhere and confirm the saved password works. If a Space folder looks thin compared with what you remember in Arc, check whether the missing tabs were unpinned: those never cross over, and your only copy is the one still sitting in Arc.

While Arc still opens, make a second safety net. Arc can export your data as a Markdown file listing each Space's favorites, pinned tabs, and folders. On Mac that is Settings, then Advanced, then Export Data; on Windows it is the Arc menu, then Settings, then Advanced, then Export Spaces and tabs, then Export Data. It is a plain list of links, not a browser backup, but a plain list beats nothing if the import misses something. Do this before December 22, because after that date there is no Arc left to export from.

![A laptop on a dark desk with many browser windows open at night](/assets/img/posts/firefox-162-tab-overload.svg){: width="350" }
*If your Arc looked like this, the import saves the links. Rebuilding the layout is the part only you can do. (Photo: TechHustle)*

## The rest of Firefox 162 is worth a minute

The Arc importer is the headline, but 162 carries a couple of small quality-of-life changes I actually like. The keyboard shortcut for copying the current tab's URL now strips tracking parameters from the copied link, so you stop pasting `fbclid` and `utm_source` junk into chats. One catch: no shortcut is assigned by default, so you have to set one yourself in `about:keyboard` before it does anything.

On Android, the default Standard tracking protection now reveals less about your device and browser, making cross-site tracking harder. Firefox Suggest now works in Canada. Mac users get two small native touches: right-clicking text selects the word or link under the pointer, like other Mac apps, and Use Selection for Find finally shows up in the Edit menu. There is also a `--start-maximized` command-line option and a fix for HDR videos looking washed out in full screen on Windows with a non-HDR display.

None of that changes the assignment. If you used Arc, you have fourteen days, a working importer, and no excuse to wait. Run it this week, check the folders, export the Markdown backup, and then you can forget Arc ever existed. The browser that replaces it matters less than the links you keep.

## Frequently asked questions

**When does Arc stop working?**

December 22, 2026. Arc for Mac and Windows stops opening, Arc accounts are deactivated, and The Browser Company deletes account data within 30 days. December 15 is the last day to request a copy of your Arc account data.

**What does Firefox 162 import from Arc?**

Your Arc spaces and favorites, which arrive as bookmarks. Because Arc is built on Chromium, the import wizard may also offer browsing history, saved passwords, and form data.

**Do my Arc Spaces stay Spaces in Firefox?**

No. Firefox has no Spaces, so each Space becomes a bookmark folder on the bookmarks toolbar, holding that Space's pinned tabs and folders. Your links survive, but the sidebar layout does not.

**Do I need Arc installed to run the import?**

Yes. Keep Arc installed on the same Mac or Windows computer until the import finishes, because Firefox reads Arc's data from the local installation.
