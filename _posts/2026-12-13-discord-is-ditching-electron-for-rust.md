---
title: "Discord Is Ditching Electron for Rust"
date: 2026-12-13 13:57:00 +0700
categories: [Dev Tools]
tags: [discord, rust, electron, gpui, discord-phoenix, nitro]
description: "Discord Phoenix rebuilds the app in Rust and drops Electron. Early tests show 28% less RAM, not the viral 290 MB claim. Here is what changes and who should switch."
author: priya
image:
  path: /assets/img/posts/discord-phoenix-lead.svg
  alt: "Discord Phoenix welcome screen with the Discord logo over a fiery phoenix graphic (Screenshot: Discord)"
og_image: /assets/og/discord-is-ditching-electron-for-rust.png
faq:
  - q: "How do I switch to Discord Phoenix?"
    a: "If you have Nitro, open Settings, search for Phoenix, and select Switch to Phoenix. Discord restarts into the new client. The switch applies per device, so repeat it on each phone or computer where you want Phoenix. Nitro Basic does not qualify, and the browser version is excluded during early access."
  - q: "Will Phoenix cost money when it launches for everyone?"
    a: "No. Discord says Phoenix will roll out to all users as a free update once it is stable, though it has not announced a date. Nitro members only get it early. A small percentage of non-Nitro users will also receive it through Discord's usual A/B testing."
  - q: "How much RAM does Discord Phoenix actually save?"
    a: "The one independent test so far, by Notebookcheck on a Xiaomi 17, measured an average of 479 MB for Phoenix against 663 MB for the current Android app, about 28% less during basic chat testing. Discord's own 290 MB desktop figure came from an internal demo build and was not a controlled comparison."
  - q: "Can I switch back to the old Discord app?"
    a: "Yes. Open the Phoenix settings page and select Switch Back. Discord restarts into the old client, and your servers, messages, and settings carry over in both directions."
---

Discord is finally doing the thing PC gamers have begged for in every forum thread since 2019: rebuilding its app without Electron. The replacement, Discord Phoenix, started rolling out to Nitro subscribers on December 10, and it is a ground-up rewrite in Rust rather than another round of tuning.

My verdict before the details: this rewrite was overdue, and the early evidence says it works, just not as dramatically as the screenshots flying around suggest. The honest number so far is about 28% less memory on one Android phone. That is still a big deal for an app that lives next to your game. But Phoenix also ships with a broken Go Live on Android, a pre-1.0 UI framework, and bug-report logs that attach themselves by default. Switch if you are curious. Wait if any of those three things is your daily driver.

## Electron had run out of road

To understand why Discord paid for a rewrite, look at its own patch notes from September. Discord upgraded the desktop app to [Electron 42](https://discord.com/blog/discord-patch-notes-september-8-2026) and reported median CPU use down about 17%. Good news, except median memory use went up about 4% at the same time. A second rendering cleanup bought another 3% of CPU. On mobile, a React Native upgrade from .81 to .86 bought about 5%.

Those are Discord's own measurements, and I read them the way I read any vendor benchmark: directionally useful, not gospel. The pattern still tells the story. When your best tuning round trades CPU for memory and lands in single digits, the framework is the ceiling.

Discord had already admitted as much a year earlier. In December 2025 it tested an experiment that restarted the Windows client when memory use passed 4 GB, with careful guards: the app had to be running for at least an hour, you had to be idle, you could not be in a call, and it fired at most once a day. Discord said normal use was under 1 GB and called the restart a temporary fix while it hunted leaks. A chat app that needs a 4 GB tripwire is telling you something about its architecture. Electron bundles a full Chromium browser and Node.js into every install, and that floor never goes away no matter how well you tune what sits on top of it.

## What Phoenix actually changes

Phoenix replaces that stack with a shared Rust core. On desktop, the interface is drawn by GPUI, the GPU-accelerated framework Zed Industries built for its code editor. No embedded browser, no JavaScript runtime mediating layout. On phones, React Native goes away too, but the apps keep native iOS and Android interfaces on top of the same Rust logic.

That split is the part I like. Discord is not betting that one UI toolkit fits a gaming PC and a phone equally well. It is sharing the logic underneath and letting each platform draw its own interface, which is also how Phoenix promises better feature parity. Discord's example is account switching working on both desktop and mobile. Anyone who has watched a feature land on desktop months before mobile will appreciate why that matters.

Co-founder and CTO Stanislav Vishnevskiy confirmed the direction in November, noting Discord has used Rust since 2018 for infrastructure, voice, and parts of the client, with the whole client as the long-standing goal. He also shut down the obvious guess about the UI layer: it is GPUI, not Tauri, so there is no system webview hiding in the middle.

## The memory numbers, sorted by trust

You have probably seen the 290 MB figure. It comes from an early Windows build Vishnevskiy showed with two accounts signed in, set against an Electron client that can pass 700 MB and, in bad sessions, far more. Discord's demos also show near-instant startup against roughly 5.5 seconds for the old app. I am not dismissing those clips, but nobody outside Discord knows what was open in them, whether voice was active, or how many servers were loaded. Treat 290 MB as a demo, not a measurement.

The measurement we do have comes from [Notebookcheck](https://www.notebookcheck.net/Discord-opens-early-access-to-its-Rust-based-Phoenix-client-to-Nitro-subscribers-including-on-Android.1474745.0.html), which ran the early-access Android build on a Xiaomi 17 and read memory with Android's own tooling. Phoenix averaged 479 MB against 663 MB for the current app, a drop of 184 MB or about 28%. Just after a fresh launch it used 436 MB, which Notebookcheck put at 30% to 38% below the old app after its own restart.

![Bar chart of Notebookcheck memory measurements: Phoenix averaged 479 MB against 663 MB for the current Discord app, while graphics memory rose](/assets/img/posts/discord-phoenix-memory-chart.svg){: width="350" }
*The independent test: a real saving, and a real trade-off in graphics memory. (Chart: loop and stack, from Notebookcheck figures)*

Notice the second half of that chart. Phoenix used more memory for graphics rendering, 86 to 103 MB against 36 to 44 MB, because the interface is drawn natively on the GPU instead of by a web view. The total still fell by more than a quarter, and Notebookcheck found the build stable and noticeably more responsive, including proper support for Android's predictive back gesture. But anyone promising you a free lunch in every column is selling something. Native rendering moves work to the GPU. On a phone that is mostly fine. On an old laptop with weak integrated graphics, it is worth watching, and nobody has published that test yet.

One more caution from me: basic chat testing is not your life. The session that matters is six hours in, voice connected, screen share running, a few hundred servers in the sidebar. No public test covers that yet, on any platform.

## How to switch, and how to switch back

Phoenix is in [Nitro Early Access](https://support.discord.com/hc/en-us/articles/45653406599575-How-to-Try-Discord-Phoenix-with-Nitro-Early-Access) now, on Windows, Mac, Linux, iOS, and Android. Nitro Basic does not count, the browser version is excluded, and the rollout takes about a week, so the option may not appear for you on day one. Discord says a small share of non-Nitro users will get it through A/B testing, and everyone gets it free once it is stable. There is no date for that yet.

Switching takes under a minute:

1. Open User Settings with the cogwheel icon (Settings on mobile).
2. Type Phoenix in the settings search bar and open the Phoenix page.
3. Select Switch to Phoenix. Discord restarts into the new client.

![Discord settings showing the Phoenix page with a Switch to Phoenix button](/assets/img/posts/discord-phoenix-switch.svg){: width="350" }
*The whole migration is one button, per device. (Screenshot: Discord)*

The switch applies only to the device in front of you, so your phone and your PC can run different clients while you test. Servers, messages, and settings carry over. Switching back is the same page and a Switch Back button, which makes this about as low-risk as early access gets.

![Discord Phoenix settings on mobile, showing the switch applies to this device only](/assets/img/posts/discord-phoenix-mobile.svg){: width="350" }
*On mobile, Phoenix keeps native interfaces over the shared Rust core. (Screenshot: Discord)*

If you do not pay for Nitro, Notebookcheck found a cheaper door: a three-day Nitro credit in the Orb store costs 2,800 Orbs, earnable through Discord Quests, and it unlocks early access. Full Nitro is $9.99 a month. Paying that purely to beta-test a chat client is a choice I would not make, but the Orbs route costs you only some Quest grinding.

One warning while you search for downloads. There is an unofficial third-party Rust client on GitHub also calling itself Project Phoenix. It is not Discord's app, it says so itself, and third-party clients violate Discord's terms, which can get an account limited or terminated. The real Phoenix arrives through the settings toggle in the app you already have. If a website offers you a Phoenix installer, close the tab.

## The rough edges worth knowing

Discord calls this early access and tells you to expect rough edges, and for once the disclaimer has specifics behind it. In its [Town Hall announcement](https://discord.com/announcements/889960284020699156/1580724934261481522?utm_source=videocardz.com), Discord named one big known bug: Go Live streaming is broken on Android in this build, having broken right before the release cut, with a fix promised in a release a few days later. If you stream from your phone, wait for that fix before switching your main device.

The bug-report flow deserves a look too. Phoenix has a built-in feedback form, and its Attach logs toggle is on by default. Discord is upfront that those logs may include the recent servers and channels you visited, and you can turn the toggle off before sending. I would. Diagnostic logs are genuinely useful for fixing a beta, but "useful" and "automatic" are different things, and you should be the one deciding.

![Discord Phoenix settings showing the Switch Back button for returning to the old client](/assets/img/posts/discord-phoenix-switch-back.svg){: width="350" }
*Switch Back is right there if Phoenix misbehaves. (Screenshot: Discord)*

The deeper risks are the ones [Ars Technica](https://arstechnica.com/gadgets/2026/12/discord-is-ditching-electron-for-a-new-rust-based-client/) flagged, and they are about maturity rather than bugs. GPUI is still pre-1.0, and its own documentation warns there will often be breaking changes between versions. That is manageable for Discord, which has the engineers to absorb it, but it means Phoenix's foundation will keep shifting under it for a while. Accessibility is the sharper concern. Chromium brought years of mature screen-reader support with it. GPUI exposes interface elements through AccessKit instead, and Zed's documentation still describes its accessible mode as experimental and incomplete. If you rely on a screen reader or other accessibility tools in Discord, Phoenix may not match the old app yet, and Discord has not published an accessibility audit to prove otherwise. That is the group I would tell to wait, full stop.

## Should you switch now?

If you have Nitro and a gaming PC, yes, try it. The switch is reversible in one click, your data carries over, and even the conservative independent numbers say you get back roughly a quarter of Discord's memory footprint plus a faster launch. On a 16 GB machine, 180 MB is not life-changing, but Discord's problem was never just the average. It was the session that quietly ballooned. A native client with a lower floor is exactly the fix for that, and I would rather test it now than read about it.

If you stream from Android, depend on accessibility tooling, or simply hate beta software, wait. Phoenix becomes the standard Discord app for everyone once it is stable, free, with no action needed from you beyond an update. The Electron era ending is the news. Whether you ride the first build or the finished one is just scheduling.

## Frequently asked questions

**How do I switch to Discord Phoenix?**

If you have Nitro, open Settings, search for Phoenix, and select Switch to Phoenix. Discord restarts into the new client. The switch applies per device, so repeat it on each phone or computer where you want Phoenix. Nitro Basic does not qualify, and the browser version is excluded during early access.

**Will Phoenix cost money when it launches for everyone?**

No. Discord says Phoenix will roll out to all users as a free update once it is stable, though it has not announced a date. Nitro members only get it early. A small percentage of non-Nitro users will also receive it through Discord's usual A/B testing.

**How much RAM does Discord Phoenix actually save?**

The one independent test so far, by Notebookcheck on a Xiaomi 17, measured an average of 479 MB for Phoenix against 663 MB for the current Android app, about 28% less during basic chat testing. Discord's own 290 MB desktop figure came from an internal demo build and was not a controlled comparison.

**Can I switch back to the old Discord app?**

Yes. Open the Phoenix settings page and select Switch Back. Discord restarts into the old client, and your servers, messages, and settings carry over in both directions.
