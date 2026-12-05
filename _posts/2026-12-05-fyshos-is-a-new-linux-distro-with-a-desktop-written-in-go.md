---
title: "FyshOS Is a New Linux Distro With a Desktop Written in Go"
date: 2026-12-05 08:05:00 +0700
categories: [Linux]
tags: [fyshos, tyde, fyne, go, linux, debian]
description: "FyshOS 0.1 ships a whole Linux desktop written in Go, from the login screen to its own web browser. It is rough, but it is real, and you can try it today."
author: jonas
image:
  path: https://fyne.io/blog/img/tyde-0.5-light.jpg
  alt: "Tyde 0.5 in light mode, with the redesigned settings window, the About box, and a terminal open over a beach wallpaper (Screenshot: Fyne)"
og_image: /assets/og/fyshos-is-a-new-linux-distro-with-a-desktop-written-in-go.png
faq:
  - q: "What is FyshOS?"
    a: "FyshOS 0.1 is a new Debian-based Linux distribution whose entire desktop environment, Tyde, is written in Go using the Fyne GUI toolkit. The login screen, file manager, terminal, browser, settings, and even the games are all built in the same language. The one exception is the installer, which is the ordinary Debian installer."
  - q: "Can I try Tyde without installing FyshOS?"
    a: "Yes. On a Debian-based system, add the FyshOS package archive from packages.fyshos.com and run sudo apt install tyde, then pick Tyde from your login manager's session list. You can also build it from source with git clone https://github.com/fyshos/tyde followed by make and sudo make install."
  - q: "Is FyshOS ready to be a daily driver?"
    a: "Not yet. It is a 0.1 release and reviewers found it rough around the edges: The Register could not complete an install in VirtualBox, though it ran in QEMU. It is best tried in a virtual machine or live mode first, on a spare machine or a USB stick, not on the only computer you depend on."
  - q: "What hardware does FyshOS 0.1 support?"
    a: "There are three ISO images: 64-bit Intel and AMD PCs at about 1.5 GB, 64-bit Arm at about 1.5 GB, and 32-bit x86 PCs at about 1.2 GB. The 32-bit image is built on an older Debian release and does not include the Surfy web browser. Every image can run in live mode before you install."
---

Every Linux desktop you have ever used was written in C or C++. GNOME, KDE Plasma, Xfce, even the new kid COSMIC in Rust: the language changes, but the idea stays the same, a desktop is a pile of components in systems languages, glued together over decades. FyshOS 0.1, released this week, asks what happens if you throw that out and write the whole thing in Go.

I mean the whole thing. The login screen, the file manager, the terminal, the settings app, the web browser, the app store, and a small shelf of games are all Go, all built on one GUI toolkit called Fyne. The only part that is not is the installer, which is the plain Debian installer, and the project is open about that. It boots, it installs, and it is ready to poke at. It is also rough, which is exactly what a 0.1 should be.

## A 0.1 release with six years behind it

The version number is the least interesting thing here. FyshOS itself is brand new, but the desktop underneath it is not. The Fyne toolkit has commits going back seven years and hit version 2.8 in July. The desktop started life as FyneDesk, reached a demo LiveCD back in 2021, and was renamed Tyde when version 0.5 shipped on November 23. So this is a first release the way a band's first album is a first release: years of practice, one public debut.

That history matters because it answers the question I had the moment I read the announcement. A desktop written in a language nobody associates with desktops, shipped by a small team, in the same year every other project is an AI wrapper? The Register asked the same question and came back reassured. FyshOS does ship an AI assistant called Fathom, which defaults to Claude, and the 64-bit images include a local model runner called Kronk. But the project predates the LLM gold rush by years. Nobody prompted this into existence.

What Go buys them is a single language across the entire graphical stack. Every other desktop is a federation: a C compositor, a C++ toolkit, a Python settings app, a Rust something. When everything is Go and Fyne, one person can read and change any part of it. That is the bet. A small team can move fast when the whole system speaks one language.

## What you actually get

Tyde 0.5, the desktop inside FyshOS, is more complete than I expected from a first release. The headline change in 0.5 is its own compositor, written with Fyne, which replaced the external compton dependency and brought window shadows, rounded corners, blurred backgrounds behind menus, and 3D transitions when you switch desktops. You can change any window's opacity with meta plus mouse scroll, which is the kind of small delight that tells you someone actually uses this thing.

Virtual desktops got real attention too. You choose how many you want, give them names, pin windows so they stay put as you move between desktops, and a zoom-out overview shows every window across every desktop at once. Window positions and your selected desktop survive a restart. Settings were redesigned with a home screen layout, changes apply immediately, and there are new sections for accounts including fingerprint enrolment, software updates, and date and time. New users get an animated welcome screen that helps with network setup, and everyone gets a beach themed wallpaper. The desktop follows Google's Material Design principles, with light and dark themes.

![Tyde's zoom-out overview shows all four virtual desktops at once](https://fyne.io/blog/img/tyde-0.5-zoom-out.jpg){: width="350" }
*Tyde's zoom-out view across four virtual desktops (Screenshot: Fyne)*

The app list reads like someone building an operating system from scratch and enjoying it. Fin is the login manager. Fyles handles files. FyneTerm is the terminal, and yes, it defaults to the fish shell. Surfy is the built-in web browser. There is a text editor, a calculator, a video player, a presentation app called Slydes, and an app store. Then there are the games: Solitaire, Mines, Fong, Tidebreaker, Elemental, Starbreaker, and Froggy. There is even a module system with an emoji picker, an on-screen keyboard, launcher tricks like unit conversion and QR codes, and gloriously unserious modules called Flames, Christmas, eSheep, and Sloth. The sheep wander along your window borders. I respect that.

For developers, the Go toolchain and Fyne development tools ship in the box, alongside Apptrix, an app editor. The system you are using is also the system you can extend, which is a neat trick: write a Go program, and it can run natively in the desktop you are already looking at.

## The rough edges are real

None of this makes FyshOS a daily driver yet, and I would not pretend otherwise. The Register tried installing it and hit a black screen freeze at the GRUB bootloader stage in VirtualBox, though it ran fine, if slowly, in the QEMU-based UTM hypervisor. Surfy, the built-in browser, works but slowly in their testing. Their verdict was blunt: quite rough and unfinished, but functionally complete, more so than the Lumina desktop, which is nearly twice as old.

That is the honest shape of a 0.1. The pieces are all there and they mostly work, but the polish and the hardware compatibility are not. If you install it expecting a finished product, you will be disappointed. If you install it expecting a fascinating work in progress, you will have a good weekend.

There are practical limits to know before you download. The three ISO images are about 1.5 GB for 64-bit Intel and AMD, 1.5 GB for 64-bit Arm, and 1.2 GB for 32-bit x86. The 32-bit image is built on an older Debian release and does not include Surfy. Every image runs in live mode first, with the live user `user` and the password `live`, so you can try the whole desktop before committing to an install. The project also ships Ferry, its own USB creator, for writing the image to a stick.

## You do not need the distro to try the desktop

Here is the part I like most. If a whole new distribution feels like too much commitment, and it should, you can try just the desktop. On a Debian-based system, add the FyshOS package archive by following the quick start at packages.fyshos.com, then run `sudo apt install tyde`. Log out and Tyde shows up in your login manager's session list. Or build it from source if you already have Go and the Fyne dependencies:

```bash
git clone https://github.com/fyshos/tyde
cd tyde
make
sudo make install
```

There is also a `tyde_ctl` tool for controlling the desktop from scripts or the command line: launching apps, switching desktops, managing windows. That is the Go philosophy showing through again, everything scriptable, everything in one language.

![Tyde's app store, terminal, calculator, and USB creator side by side](https://fyne.io/blog/img/tyde-0.5-apps.jpg){: width="350" }
*Tyde 0.5 running its app store, terminal, calculator, and the Ferry USB creator (Screenshot: Fyne)*

## My call

FyshOS is not going to replace your desktop this week, and it does not pretend it will. What it does is prove something I was not sure anyone would try: a complete modern desktop, login screen to games, in a single approachable language. System76's COSMIC showed a new desktop in Rust could move fast, about four years from nothing to shipping. Tyde took longer, six-plus years of evenings and weekends, and it shows in a different way: slower, stranger, more personal. The sheep on the window borders give it away. This is a desktop built by people who enjoy building desktops.

Try it in a virtual machine or from a live USB this weekend. If you are a Go developer, that is a direct invitation: the barrier to hacking on a desktop environment has never been this low, because the whole thing is written in a language you already know. If you just want a stable machine on Monday morning, wait for 0.2. Either way, it is worth watching. New independent desktops are rare, and ones in a new language are rarer still. This one joins good company.

It is also a good week for desktop Linux in general. If you missed it, [SteamOS finally runs on a regular desktop PC](/posts/steamos-on-a-desktop-pc-actually-works-now/), which is a very different kind of arrival, Valve's console OS escaping the handheld. FyshOS is the opposite bet: not a big company's platform play, but a small team's proof that one language can carry a whole desktop.

## Frequently asked questions

**What is FyshOS?**
FyshOS 0.1 is a new Debian-based Linux distribution whose entire desktop environment, Tyde, is written in Go using the Fyne GUI toolkit. The login screen, file manager, terminal, browser, settings, and even the games are all built in the same language. The one exception is the installer, which is the ordinary Debian installer.

**Can I try Tyde without installing FyshOS?**
Yes. On a Debian-based system, add the FyshOS package archive from packages.fyshos.com and run sudo apt install tyde, then pick Tyde from your login manager's session list. You can also build it from source with git clone https://github.com/fyshos/tyde followed by make and sudo make install.

**Is FyshOS ready to be a daily driver?**
Not yet. It is a 0.1 release and reviewers found it rough around the edges: The Register could not complete an install in VirtualBox, though it ran in QEMU. It is best tried in a virtual machine or live mode first, on a spare machine or a USB stick, not on the only computer you depend on.

**What hardware does FyshOS 0.1 support?**
There are three ISO images: 64-bit Intel and AMD PCs at about 1.5 GB, 64-bit Arm at about 1.5 GB, and 32-bit x86 PCs at about 1.2 GB. The 32-bit image is built on an older Debian release and does not include the Surfy web browser. Every image can run in live mode before you install.
