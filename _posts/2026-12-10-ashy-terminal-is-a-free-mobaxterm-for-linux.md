---
title: "Ashy Terminal Is a Free MobaXterm for Linux"
date: 2026-12-10 08:00:00 +0700
categories: [Linux]
tags: [ashy-terminal, mobaxterm, ssh, sftp, terminal, linux, flathub]
description: "Ashy Terminal packs SSH sessions, SFTP, and split panes into one free Linux terminal. It is the closest thing to MobaXterm on Linux, and it comes with real trade-offs."
author: jonas
image:
  path: /assets/img/posts/ashy-terminal-hero-lead.svg
  alt: "Ashy Terminal with the sessions sidebar and fastfetch output (Screenshot: Ashy Terminal project)"
og_image: /assets/og/ashy-terminal-is-a-free-mobaxterm-for-linux.png
faq:
  - q: "Is Ashy Terminal really free?"
    a: "Yes. It is released under the MIT license, and there is no paid tier. The project is maintained by BigCommunity and ships as the default terminal on the BigLinux and BigCommunity distributions."
  - q: "Does Ashy Terminal replace MobaXterm?"
    a: "On Linux, it is the closest free equivalent for the SSH and SFTP workflow: saved sessions, a file panel built into each connection, split panes, and broadcast commands. It has no X11 server, RDP, or VNC client, and it does not run on Windows or macOS."
  - q: "How much memory does Ashy Terminal use?"
    a: "More than a lean terminal. In one reviewer's measurement with ps, it used about 250 MB with one tab, 393 MB with ten, and 561 MB with twenty. Konsole measured 107 MB, 121 MB, and 139 MB in the same test."
  - q: "Is the Flatpak version sandboxed?"
    a: "Not in the usual sense. The Flatpak build uses flatpak-spawn to open a shell on the host, with filesystem=host permission, so it can reach your files and programs. Flathub's linter flags this as a warning and accepts it as a justified exception for terminal emulators."
---

If you manage servers from a Linux desktop, you know the window dance. One terminal for SSH, a second app for SFTP, a third window for the second server you are watching. MobaXterm ends that dance on Windows, and it has done it so well for so long that Linux users keep asking for a version of it. There is not one. There is now something close, and it is free.

Ashy Terminal, or Ashyterm, is a GTK4 terminal that folds an SSH session manager, an SFTP file panel, and a tabbed terminal into one window. Version 1.17.2 is on Flathub for any distro, and the project is MIT licensed, maintained by BigCommunity, and the default terminal on BigLinux. My verdict up front: if your workday is mostly SSH sessions, install it and try it for a week. If you open a terminal twice a day to run a command or two, skip it. It is an operations center, not a lightweight terminal, and it charges you for that in memory and rough edges.

One thing to know before you trust anyone's praise, including mine. The most thorough review of Ashyterm so far, on [It's FOSS](https://itsfoss.com/ashy-terminal/), was written by Igor Giamoniano, the same person who ported the app to Flathub and maintains the package there. He discloses that in the review, and he is harder on the app than a maintainer usually is. I am going to lean on his testing here, because it is the only hands-on testing published so far, and I will say where his findings are his alone.

## The idea is the session, not the terminal

A normal terminal opens a shell. Ashyterm opens a session. You save a connection once, with a name, a folder, a key or a password, and from then on one click connects you and opens everything that goes with it. Your `~/.ssh/config` hosts show up automatically, and you can jump straight to a host from the command line with `ashyterm --ssh user@host`.

The part that makes it feel like MobaXterm is what happens after you connect. SFTP is not a separate session type you have to open. It comes with the SSH session, as a file panel below the terminal, logged in with the same credentials. Browse the remote filesystem, open a config file, and it loads in your local editor. Save it, and Ashyterm uploads it back automatically. The reviewer watched the "Upload Complete" message appear after saving, and that single loop, edit locally, save, done, is the whole pitch. No download, edit, upload cycle. No second app.

![Ashy Terminal with several tabs open, showing colored output from uptime](/assets/img/posts/ashy-terminal-main-window.svg){: width="350" }
*Ashyterm's main window: tabs, a session sidebar, and colorized command output. (Screenshot: It's FOSS)*

There is more in the bundle. Split panes let you watch two servers side by side. Tab groups work the Chrome way, with the current directory in the tab title. A command manager holds ready-made forms for things like `find` and `journalctl`, so you fill in fields instead of remembering flags. And there is an optional AI assistant that can call Groq, Gemini, OpenRouter, or a local model, with command suggestions you can copy or run in place. I would call the AI panel a bonus, not a reason to install, and the next section explains why.

## Where it genuinely saves you time

The SFTP panel is the feature I would install it for. Everything else is a nice extra. The second thing worth your attention is broadcast: type a command once and send it to several sessions at once, which is the difference between patching four servers in four minutes and patching them in one. The reviewer found the broadcast flow works through the Command Manager, where you right-click a command, pick "Execute in All Terminals", and choose which terminals receive it. That selection step matters. Broadcasting `reboot` to every open tab by accident is the kind of mistake you make exactly once.

The third is output highlighting. Ashyterm colors command output inside the terminal, without touching your shell config, which means it works on servers and containers where you cannot customize anything. It ships with more than 50 rule sets for tools like `ping`, `docker`, `systemctl`, and `kubectl`, plus `cat` with syntax highlighting through Pygments. The catch is that highlighting is off by default, and nothing in the app tells you it exists. You have to find Highlight Settings in the Command Palette and turn on Local Terminals or SSH Sessions yourself. I nearly missed it entirely, and it is one of the best features in the app.

![The file manager panel below the terminal, listing remote directories](/assets/img/posts/ashy-terminal-file-manager.svg){: width="350" }
*The SFTP panel sits under the terminal and shares the SSH login. Edit a remote file and it uploads on save. (Screenshot: It's FOSS)*

## The price, in memory and rough edges

Here is the honest accounting. Ashyterm is a Python app on GTK4, and it eats like one. The reviewer measured resident memory with `ps`, summing every process of the app, at one, ten, and twenty tabs. Ashyterm came in at about 250 MB with one tab, 393 MB with ten, and 561 MB with twenty. Konsole, tested the same way, used 107 MB, 121 MB, and 139 MB. No slowdowns or instability showed up in testing, but if you run twenty sessions on a jump host with 4 GB of RAM, that gap is your whole afternoon.

The Flatpak build has a second cost, and it is the one I would think hardest about. A Flatpak app normally runs sandboxed, which would stop a terminal from reaching your programs and files. So this package uses `flatpak-spawn --host` to open a shell on the host system, with `--filesystem=host` permission. In practice it is not confined like a typical Flatpak. Flathub's linter flags the combination as a warning and accepts it as a justified exception for terminals, but you should know what you are installing. The Flathub listing also carries an "unverified" label, meaning the package is community maintained and not affiliated with the upstream project.

Then there are the bugs, and a young project has them. The default AI model, `llama-3.1-8b-instant`, no longer exists in Groq's API, so a new user's very first question to the assistant fails until they switch models in settings. The `Ctrl+Shift+B` broadcast shortcut and the "Broadcast to All Tabs" palette entry do nothing at all; the reviewer found the bug while testing and sent a fix that is still awaiting review. And the file panel does not follow the terminal's `cd`, so you navigate to the same directory twice, once in each pane. The README says the panel tracks the directory, so this one is contested, but the tester's experience is what you will actually feel.

## How it stacks up against MobaXterm

| | Ashy Terminal | MobaXterm |
|---|---|---|
| Price | Free, MIT license | Home free, Professional $69 per user, one time |
| Platforms | Linux | Windows only |
| Saved sessions | Unlimited | 12 in the free Home edition |
| SFTP panel | Built into every SSH session | Built into every SSH session |
| X11 server, RDP, VNC | No | Yes |
| AI assistant | Optional, Groq, Gemini, OpenRouter, local | No |

The table makes the gap clear. Ashyterm matches the core MobaXterm workflow, the session manager plus the file panel, and it does it on the platform MobaXterm will never run on. It does not match the breadth. If you need RDP tabs and an X server in the same window, Ashyterm is not your tool. If you need SSH and SFTP without paying $69 per user, it is.

![Two split panes side by side, each showing a different server session](/assets/img/posts/ashy-terminal-split-panes.svg){: width="350" }
*Split panes with two servers side by side, toggled with Ctrl+Shift+O. (Screenshot: It's FOSS)*

## Install it in two minutes

Ashyterm is on Flathub, which is the easiest route on any distro. If Flathub is not set up yet, add it first:

```
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

Then install and run it:

```
flatpak install flathub org.communitybig.ashyterm
flatpak run org.communitybig.ashyterm
```

Arch users can build from source, and there is a Nix flake too; the [project README](https://github.com/big-comm/ashyterm) covers both. If you are on BigLinux or BigCommunity, it is already installed as the default terminal.

Once it opens, do three things before you judge it. Save one SSH session and connect, so you see the file panel appear under the terminal. Open Highlight Settings in the Command Palette and turn highlighting on for SSH sessions, because the default off state hides one of its best features. And if you try the AI assistant, change the default model first, because the pre-filled one is dead. Give it a week of real server work. A terminal you only open to check a version number will never show you what this one is for, and a terminal you live in all day will show you within a day whether the memory cost is worth the saved window switching.

## Frequently asked questions

**Is Ashy Terminal really free?**
Yes. It is released under the MIT license, and there is no paid tier. The project is maintained by BigCommunity and ships as the default terminal on the BigLinux and BigCommunity distributions.

**Does Ashy Terminal replace MobaXterm?**
On Linux, it is the closest free equivalent for the SSH and SFTP workflow: saved sessions, a file panel built into each connection, split panes, and broadcast commands. It has no X11 server, RDP, or VNC client, and it does not run on Windows or macOS.

**How much memory does Ashy Terminal use?**
More than a lean terminal. In one reviewer's measurement with ps, it used about 250 MB with one tab, 393 MB with ten, and 561 MB with twenty. Konsole measured 107 MB, 121 MB, and 139 MB in the same test.

**Is the Flatpak version sandboxed?**
Not in the usual sense. The Flatpak build uses flatpak-spawn to open a shell on the host, with filesystem=host permission, so it can reach your files and programs. Flathub's linter flags this as a warning and accepts it as a justified exception for terminal emulators.
