---
title: "Configure Your Logitech Mouse on Linux, No G HUB"
date: 2026-12-08 15:05:00 +0700
categories: [Linux]
tags: [logitech, g-hub, openmouse, piper, solaar, linux, gaming-mouse]
description: "Logitech G HUB does not run on Linux. OpenMouse configures 276 mice from a browser tab, and Piper and Solaar cover the rest. Here is which tool your mouse needs."
author: jonas
image:
  path: /assets/img/posts/logitech-g502x-lead.svg
  alt: "A white Logitech G502 X gaming mouse on a desk next to a keyboard (Photo: PCGamesN)"
og_image: /assets/og/configure-your-logitech-mouse-on-linux-no-g-hub.png
faq:
  - q: "Does Logitech G HUB work on Linux?"
    a: "No. Logitech ships G HUB for Windows and macOS only, and has never announced a Linux version. The community tools OpenMouse, Piper, and Solaar fill the gap instead."
  - q: "What is the easiest way to configure a Logitech mouse on Linux?"
    a: "Open control.openmouse.app in Chrome or Edge, plug in the mouse, and grant the browser access. It covers 276 mice from 43 brands, with no install and no account. Firefox users need the small Bridge helper app first."
  - q: "Will OpenMouse work with my mouse?"
    a: "Check the project's public device list first. Support is tracked per model, and what you can change depends on the mouse. A G502 Hero gets DPI stages, polling rate, lighting, and button remapping; some models support less."
  - q: "What about an MX Master or another productivity mouse?"
    a: "Use Solaar, not OpenMouse. Solaar manages Logitech's HID++ productivity line over Unifying, Bolt, and Bluetooth, with pairing, battery status, and button rules. Add logiops if you want gesture buttons and SmartShift."
---

Logitech G HUB has never run on Linux, and Logitech has never said it will. So a G502 on a Linux desk has always been a mouse running on whatever settings it arrived with, or whatever a Windows machine last wrote to it. That is a strange way to treat a $50 to $150 piece of hardware, and it is finally starting to change.

My verdict up front: if your mouse starts with a G, open a Chromium tab and use OpenMouse. If it starts with MX, install Solaar. Piper still earns its place for older gaming mice. The rest of this article is which one to pick, how to set it up, and where each tool stops.

## Which mouse is on your desk

The split matters because Logitech sells two different kinds of mouse that speak two different protocols. The G series is the gaming line: onboard profiles, DPI stages, per-button RGB, polling rate. The MX line and the M and K series are the productivity line: Unifying and Bolt receivers, gesture buttons, SmartShift scroll wheels, battery reporting over the HID++ protocol. No single community tool covers both well, and that is fine. Picking the wrong one is the most common way people conclude that none of this works.

If you are not sure which line you own, the model name on the bottom of the mouse settles it. G502, G305, G Pro, and anything with a G and a number is the gaming line. MX Master, MX Anywhere, M720, and M650 are the productivity line.

## OpenMouse: the browser tab that replaces G HUB

OpenMouse is the new arrival, and it is the reason this article exists now instead of a year ago. It is a free, open source configurator that runs in a browser tab over WebHID, the browser feature that lets a page talk to a USB device once you approve it. The project's own site lists 276 supported mice from 43 brands, Logitech and Razer at the top, and the list is public and tracked per model. The web app is at control.openmouse.app, and a standalone desktop app reached version 1.1.3 with Linux support on December 3. The desktop app is written in Rust, not Electron, and the project is licensed under AGPL 3.0.

The clearest test I found comes from It's FOSS, which ran it on Fedora Workstation 44 with a wired G502 Hero. Five DPI slots, polling from 125 to 1,000 Hz, two lighting zones, five onboard profiles, and more than 20 options per button, including a G-Shift layer. That is close enough to G HUB that the missing pieces are worth naming instead of hiding: there is no drag-and-drop button map, just a list, so you need to know which G number is which, and support varies by model. Some mice get less. Check the device list before you assume yours gets everything.

Setup in Chrome, Edge, or another Chromium browser:

1. Plug in the mouse and open control.openmouse.app.
2. Pick the mouse in the browser's device prompt and grant access.
3. If the page says it cannot open the device, that is Linux permissions, not a bug. The project's docs give per-device udev rules, or install Bridge and use its Fix permissions button, which asks for your password once.
4. Click Configure on your mouse. Performance covers DPI and polling rate, Lighting covers the zones and effects, Profiles covers the onboard profiles, and Buttons lives under Profiles.
5. Changes are staged until you hit Apply changes. Turn on Instant flash in settings if you would rather each change went straight to the mouse.
6. That is the whole job. Settings live in the mouse's onboard memory, so they survive a reboot, a distro hop, and a move to another machine.

![The OpenMouse web app on the Performance tab, showing DPI stages and report frequency](/assets/img/posts/openmouse-control.svg){: width="350" }
*The OpenMouse web app, with DPI stages and report frequency on a Razer Viper V3 Pro (Screenshot: OpenMouse)*

Firefox users take a different door, because Firefox has no WebHID. OpenMouse Bridge is a small helper app that sits in the system tray and gives the web app native access to the mouse. Download the Linux AppImage from the project's site, mark it executable, launch it, and grant the web app access when the browser asks. The It's FOSS tester hit exactly one snag here: Bridge listed the mouse as connected while the web app said otherwise, and the Fix permissions button in Bridge cleared it. If you would rather skip the browser entirely, the desktop app covers the same ground offline.

![The OpenMouse Bridge panel, showing a connected mouse and its battery level](/assets/img/posts/openmouse-bridge.svg){: width="320" }
*Bridge running in the tray, with a PRO X SUPERLIGHT 2c connected (Screenshot: OpenMouse)*

Two things worth knowing before you commit. First, the keyboard support is a beta in the honest sense of the word: the project says it detects keyboard command interfaces from Wooting, Razer, Logitech, and SteelSeries, and in the same breath admits no physical keyboard was connected during integration. Treat it as a preview, not a feature. Second, check one setting early. The web app has a Share anonymous diagnostics toggle that was switched on by default when It's FOSS tested it. It sends anonymous usage and device error reports to the developers. That is a reasonable default for a beta that needs bug reports, and it is also the first thing I would turn off if I did not want to send them.

The extras are genuinely nice. There are 13 themes, including Catppuccin and a NieR: Automata one, and Bridge carries 15 game presets, Apex Legends, Counter-Strike 2, Fortnite, and VALORANT among them, so DPI and lighting can switch per game. If your Linux box doubles as a gaming PC, [Valve's SteamOS now runs on desktop hardware too](https://loopandstack.tech/posts/steamos-on-a-desktop-pc-actually-works-now/), which is the other half of the same setup. I would not buy a mouse for the themes. I mention them because they show a project that is being actively shaped by people who actually use it, and that matters more than any feature list when you are trusting beta software with your hardware.

## Piper and Solaar: the older tools that still earn their keep

OpenMouse is the exciting one, but it is also the youngest, and the established stack has not gone anywhere. Piper is the graphical front end for libratbag, the daemon that reverse-engineers gaming mouse protocols and exposes them over D-Bus. Piper itself is only the window you click in. The real work happens in ratbagd, the libratbag daemon, and device support comes from libratbag's device database, not from Piper.

The honest caveat is the release dates. Piper's latest release is 0.8, from September 2024, and libratbag's newest tag is v0.18. That sounds abandoned until you remember what these tools are: a finished front end on top of a protocol library that grows one mouse at a time. For a G502, a G305, or a G600, Piper still does the job: DPI stages, polling rate, button remapping, LED control, and profiles saved to onboard memory.

Install it from your distro's repository where possible. Fedora takes `dnf install piper`, Debian and Ubuntu take `sudo apt install piper`, Arch takes `pacman -S piper`. The Flatpak exists, but ratbagd cannot be packaged as a Flatpak, so if you go that route you still install libratbag yourself. Then make sure ratbagd is running before you open Piper, or the window will greet you with nothing. Check libratbag's device list for your exact model first, because a mouse that is not in the database simply will not appear.

Solaar is the other half of the stack, and it is the one MX owners actually need. It manages the HID++ productivity line: pairing and unpairing Unifying and Bolt receivers, battery status in the tray, smooth scrolling, Fn key inversion, and button rules written in a portable rules.yaml file. A single Unifying receiver pairs up to six devices, and Solaar shows them all. For the extras Solaar does not touch, gesture buttons, SmartShift, and scroll wheel behavior on MX mice, the logiops daemon fills the gap, and a serious MX setup on Linux usually runs both. The rule of thumb holds: G mice go to OpenMouse or Piper, MX mice go to Solaar, and the two lines do not cross.

## Why onboard memory is the real fix

Here is the thing I keep coming back to. None of these tools is G HUB, and pretending otherwise would be dishonest. OpenMouse is in beta, Piper's last release is two years old, and Solaar plus logiops is two tools doing one vendor's job. But the settings they write land on the mouse itself, in onboard memory, which means they outlast the app that wrote them. Configure a G502 once in a browser tab and the DPI stages are still there when you plug it into a laptop that has never heard of OpenMouse. That is a better deal than a vendor app that needs an account, a background service, and an update every month to keep working. Logitech is not going to ship G HUB for Linux. After this week, I am not sure I would want it to.

## Frequently asked questions

**Does Logitech G HUB work on Linux?**

No. Logitech ships G HUB for Windows and macOS only, and has never announced a Linux version. The community tools OpenMouse, Piper, and Solaar fill the gap instead.

**What is the easiest way to configure a Logitech mouse on Linux?**

Open control.openmouse.app in Chrome or Edge, plug in the mouse, and grant the browser access. It covers 276 mice from 43 brands, with no install and no account. Firefox users need the small Bridge helper app first.

**Will OpenMouse work with my mouse?**

Check the project's public device list first. Support is tracked per model, and what you can change depends on the mouse. A G502 Hero gets DPI stages, polling rate, lighting, and button remapping; some models support less.

**What about an MX Master or another productivity mouse?**

Use Solaar, not OpenMouse. Solaar manages Logitech's HID++ productivity line over Unifying, Bolt, and Bluetooth, with pairing, battery status, and button rules. Add logiops if you want gesture buttons and SmartShift.
