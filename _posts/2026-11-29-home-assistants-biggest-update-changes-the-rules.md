---
title: "Home Assistant's Biggest Update Changes the Rules"
date: 2026-11-29 19:40:00 +0700
categories: [Software]
tags: [home-assistant, marketplace, hacs, smart-home, self-hosting]
description: "Home Assistant 2026.11 folds HACS into the core as the Marketplace and rebuilds how entities are named. Update to 2026.11.3, but back up first."
author: daniel
image:
  path: /assets/img/posts/home-assistant-2026-11-lead.svg
  alt: "A wall-mounted tablet running a Home Assistant dashboard (Photo: Android Police)"
og_image: /assets/og/home-assistants-biggest-update-changes-the-rules.png
faq:
  - q: "Do I need to do anything with HACS before updating to 2026.11?"
    a: "No. Home Assistant migrates your HACS install automatically on the first start after the update, and everything you installed stays installed and keeps getting updates. The old HACS installer stops at 2026.11 and will not get new releases."
  - q: "Will the new entity names break my automations?"
    a: "No. Entity IDs do not change, so automations, scripts, and dashboards keep working. Only the displayed names change, and any name you set yourself stays as an alias for voice assistants."
  - q: "Is the Marketplace the same thing as HACS?"
    a: "It is the HACS experience built into Home Assistant: the same community catalog of integrations, cards, themes, and templates, now under Settings, free, and with no GitHub account needed to install or update. Custom repositories still need a GitHub connection."
  - q: "Should I update to 2026.11 now?"
    a: "Yes, now that 2026.11.3 is out, but take a backup first and check the breaking changes for Z-Wave, Ring, and Telegram if you use them. Expect some dashboard names to look different after the update."
---

Home Assistant 2026.11 shipped on November 4, and the release notes call it the biggest release the project has ever shipped. That is the kind of line every release claims, so I read the whole thing. This one earns it. Two changes matter more than the rest: the community store HACS is now built into Home Assistant as the Marketplace, and entity naming got rebuilt from scratch after more than four years of work. The third patch release, 2026.11.3, landed on November 23, which is the version you actually want.

My verdict up front: update, but treat it like the major release it is. Take a backup first, check the breaking changes below, and expect your dashboards to look different the morning after. Nothing in your automations breaks. The names on your cards are another story.

## The Marketplace is the real story

For years, the good stuff in Home Assistant lived in HACS, the Home Assistant Community Store: custom integrations, dashboard cards, themes, and templates built by the community. HACS was a separate install, which meant following a wiki page and pasting a script before you could touch any of it. Plenty of Home Assistant users never bothered. Starting with 2026.11, that whole catalog is built in as the Marketplace, under **Settings** > **Marketplace**, on every installation type including Container. There is nothing to set up, everything in it is free, and you do not need a GitHub account to install or update anything. The move was a long time coming: HACS founder ludeeus donated the project to the Open Home Foundation about a year and a half ago, which is what made folding it into the core possible at all.

Installing something got shorter, too. In HACS you downloaded an integration, restarted, then went to Devices and services and searched for it again to set it up. In the Marketplace you hit **Install** and land straight in its setup flow, no restart. Updates still need a restart for now. Every project you install gets an update entity, so its updates show up under **Settings** > **Updates** next to Home Assistant itself. Project pages are better than HACS ever gave you: before you install anything, you see how often it was downloaded, its stars on GitHub, and the Home Assistant version it requires.

![The Marketplace in Home Assistant's settings](/assets/img/posts/home-assistant-marketplace-settings.svg){: width="350" }
*The Marketplace sits in Settings, between Apps and Dashboards. (Screenshot: Home Assistant)*

One thing to know before you browse: the Marketplace is a catalog, not an app store. The first time you open it, a notice tells you plainly that everything in it is made by the community, not tested, audited, or supported by the Home Assistant project, and it runs inside your Home Assistant. You accept the risks before you can install or update anything. That notice is doing real work, because the friction that kept casual users away from HACS is now gone, and the catalog is one click away for everyone.

![A Marketplace project page](/assets/img/posts/home-assistant-marketplace-project.svg){: width="350" }
*A project page shows downloads, GitHub stars, and the Home Assistant version it needs before you install anything. (Screenshot: Home Assistant)*

If you already use HACS, there is nothing to do. Home Assistant migrates it on the first start after the update: everything you installed stays installed and keeps getting updates, custom repositories and update entities carry over, and old HACS links and bookmarks now open the Marketplace. The HACS installer stops at 2026.11, and the old HACS will not get new releases. Two exceptions worth checking after you update: AppDaemon apps and Python scripts installed through HACS keep working but stop receiving updates, and dashboard resources now live under `/local/community/`, though the old `/hacsfiles/` paths keep working. Custom repositories, the projects that never made it into the catalog, still work through **Add from link**. That part still needs a GitHub connection, done through device sign-in, so you approve it on GitHub without typing your password into Home Assistant.

## Your dashboards are about to look different

The naming change is the one that will generate forum threads. The idea is simple: you name a thing once, and Home Assistant adds the context where it helps. Give an entity its own name, like "Temperature", and Home Assistant knows which device it belongs to and which area that device lives in. So the "Temperature" of a "Thermostat" in the "Bedroom" shows up as "Thermostat Temperature", and a card can add the area too, making it "Bedroom Thermostat Temperature". Rename the device and every entity on it follows. If an entity represents the main function of its device, turning on **Main entity of the device** in its settings lets it go by the name and area of the device. Devices with multiple parts, like a power strip, now get a child device per part, each with its own name and area. Integrations are moving to child devices one by one, starting with the multi-channel switches in Tuya.

Here is what does not change, and it matters more than the rest: entity IDs stay exactly as they are. Your automations, scripts, and dashboards keep working. Names you set yourself are migrated, and if a displayed name changes, the old one remains an alias for voice assistants, so "turn on the ceiling light" still works. What changes is the label you see. Cards, badges, and rows without their own name now show the device name followed by the entity name instead of the friendly name, and on a busy dashboard that adds up fast.

I think this is the right call and it will still annoy people, including me. Anyone who spent an evening hand-naming every entity with the room and device already baked in is going to see some doubled-up labels, and the fix is manual: rename the device or the entity, turn on **Main entity of the device**, or set a name on the card. It is a few minutes of tidying, not a rebuild, but do it after the update, not before, or you will be renaming things twice. One more thing for the template crowd: the `friendly_name` attribute is planned for deprecation. The release notes point you at `entity_name()`, `device_name()`, and `area_name()` to build the name you need, so move your templates now while you remember.

## The rest of the release, in short

The one I like most is target exclusions. Targets are how you keep automations smart: point one at a floor or an area and Home Assistant finds the matching entities, including ones you add later. Until now you could not leave one out. Turn on all the lights downstairs except the one in the kitchen meant listing every light by hand. Now you can exclude entities, devices, areas, floors, and labels from a target, and it stays smart when you add a light to the kitchen next month.

![Excluding an item from a target](/assets/img/posts/home-assistant-exclude-target.svg){: width="350" }
*Target exclusions let you leave one light out of a whole floor. (Screenshot: Home Assistant)*

Cameras got real attention. Matter 1.5 cameras are now supported, with live video over WebRTC and snapshots, and the camera entity mirrors whether privacy mode is on. There is also a Labs preview for two-way audio: a talk button on the live stream so you can speak to whoever is near your camera or doorbell. In this release that works for Matter cameras and Reolink, and it needs HTTPS for now because browsers only allow microphone access over a secure connection.

Backups and media can now live on a local disk, not just network storage: **Settings** > **System** > **Storage**, **Add storage**, **Local disk**. Home Assistant remembers the disk by its file system identifier, so it keeps working after a restart, and a repair tells you if the disk is disconnected. Restoring also got faster, since it no longer makes a temporary copy of the whole backup first. LoRaWAN joins the party too: connect a ChirpStack or The Things Network server and Home Assistant offers the matching device integrations, like SenseCAP, when a supported device shows up. And Zigbee Green Power landed in ZHA, so batteryless switches, Friends of Hue being the best-known example, finally work.

Around the edges: dashboards get copy and paste for sections, sections that fill themselves, a Date card, an Alert card that no longer needs YAML, and color control on light tiles. Debugging got a whole pass as well: the Activity panel has a **Triggered by** filter, traces link straight into the script they called, each integration gets live logs of its own, and you can delete a bad time range from a sensor's statistics instead of nuking its whole history. There are 38 new integrations on top, including A Better Routeplanner, HP Printer, Flic buttons over Bluetooth, and AnyList shopping lists.

## Before you hit update

1. Take a backup under **Settings** > **System** > **Backups**, and make sure you can actually reach it from somewhere other than the box itself. This release touches the naming of everything you see, so a rollback you can reach is worth more than usual.
2. Read the backward-incompatible changes in the [official release notes](https://www.home-assistant.io/blog/2026/11/04/release-202611/). The three that will bite people: Z-Wave needs zwave-js-server 3.11.0 or later, Ring removed the old ding, motion, last ding, last motion, and volume sensors plus the siren switch, and the legacy Telegram notify platform is gone, so move to Telegram bot notify entities and `notify.send_message`.
3. If you use network presence trackers like UniFi, FRITZ!Box, NETGEAR, or Nmap, new trackers are now created disabled. Existing ones keep their state, but anything that appears after the update needs enabling by hand.
4. Update to 2026.11.3, not 2026.11.0. Three weeks of patches is the difference between being an early adopter and being a tester.
5. After the update, walk your dashboards and fix the long names. Rename the device, turn on **Main entity of the device**, or set a name on the card, whichever is fastest for that card.

The Marketplace is the reason to update. The naming change is the reason to read the notes first.

## Frequently asked questions

**Do I need to do anything with HACS before updating to 2026.11?**

No. Home Assistant migrates your HACS install automatically on the first start after the update, and everything you installed stays installed and keeps getting updates. The old HACS installer stops at 2026.11 and will not get new releases.

**Will the new entity names break my automations?**

No. Entity IDs do not change, so automations, scripts, and dashboards keep working. Only the displayed names change, and any name you set yourself stays as an alias for voice assistants.

**Is the Marketplace the same thing as HACS?**

It is the HACS experience built into Home Assistant: the same community catalog of integrations, cards, themes, and templates, now under Settings, free, and with no GitHub account needed to install or update. Custom repositories still need a GitHub connection.

**Should I update to 2026.11 now?**

Yes, now that 2026.11.3 is out, but take a backup first and check the breaking changes for Z-Wave, Ring, and Telegram if you use them. Expect some dashboard names to look different after the update.
