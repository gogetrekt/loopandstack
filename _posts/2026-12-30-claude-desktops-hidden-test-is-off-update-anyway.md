---
title: "Claude Desktop's Hidden Test Is Off. Update Anyway"
date: 2026-12-30 09:09:00 +0700
categories: [Security Tools]
tags:
  - claude
  - anthropic
  - privacy
  - device-fingerprinting
  - umber-finch
description: "Anthropic's hidden Claude Desktop test ran December 15 to 27 and is now off. Which versions remove the code, what it collected, and how to check your machine."
author: tomas
image:
  path: /assets/img/posts/claude-desktop-hidden-test-lead.svg
  alt: "The Claude Desktop app home screen, sidebar and prompt box visible (Screenshot: AI Interface Library)"
og_image: /assets/og/claude-desktops-hidden-test-is-off-update-anyway.png
faq:
  - q: "Was my account part of the Claude Desktop test?"
    a: "Anthropic has not given users a way to tell. The test ran from December 15 to 27 on fewer than 10% of Free, Pro, Max, and Ultra accounts using Claude Desktop. It never ran on Team, Enterprise, or API accounts, or in Claude Code in the terminal, though a personal account used on a work device may have been included."
  - q: "Which Claude Desktop version removes the test code?"
    a: "Version 20.3155.2 on the stable channel, 20.9373.0 or higher on the latest channel, and 19.39161.8 or higher on the staggered channel. The test itself is already switched off for everyone, so updating removes the inactive code rather than stopping live collection."
  - q: "Did the test read my chats or documents?"
    a: "Anthropic says no. Its list of what was collected covers hashed device identifiers, hardware details, operating system and security settings, network and region settings, remote access or management status, and whether certain device-disguising tools were present. It also admits the shipped code was broader than the test required and could have allowed access to data it says it did not collect."
  - q: "I found an Umber Finch file. Does that mean data was collected?"
    a: "No. Anthropic says Claude Desktop created that file when it asked its servers for permission to run the check, before collecting anything. An offline checker script can read local records and logs to show whether the check started, activated, or had a report accepted, but finding no trace is not proof that nothing ran, because logs rotate."
---

Anthropic has switched off the hidden device check it ran inside Claude Desktop this month, and it says the data is being deleted. Update the app anyway. The test being off and the code being gone are two different things, and only one of them is in your control.

Here is the short version. From December 15 to 27, Claude Desktop ran a fraud prevention test on fewer than 10% of Free, Pro, Max, and Ultra accounts. Anthropic did not announce it. Researchers found an encrypted module, codenamed Umber Finch, inside the app, and only then did the company explain itself in a [Help Center article](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) updated December 29. I cover privacy tools for a living, and the part that sticks with me is not the fingerprinting itself. It is that you still cannot find out whether you were in the test.

![Timeline of the Claude Desktop test from December 15 to December 29](/assets/img/posts/claude-desktop-hidden-test-timeline.svg)
*The test ran for twelve days over Christmas. The explanation arrived after the discovery, not before. (Chart: loop and stack)*

## Why Anthropic says it did this

The stated reason is account abuse. Anthropic says it saw a spike in fake accounts created in bulk and resold to people who had been banned or who live in regions it does not support. Device fingerprinting is a standard way to spot account farms, because a hundred "different" accounts signing in from the same machine tend to leave the same hardware-shaped hole.

That logic is not crazy. The execution is where it falls apart. The test never ran on Team, Enterprise, or API accounts, or in Claude Code in the terminal. It ran on personal plans, including, Anthropic admits, a personal account signed in on a work device. So the customers with contracts and procurement departments got a clean app, and the individuals got the experiment. If you are wondering why people are angry, that sentence is most of it.

## What it collected, and what the code could do

Anthropic's own list of what the test collected is specific enough to take seriously:

- Device identifiers: machine IDs, hardware serial numbers, and public keys from the computer's TPM security chip, hashed on your computer before the report was sent. One public key the app created itself was hashed before storage instead.
- Hardware: processor, memory, graphics card, and disk model.
- System and security settings: operating system version, disk encryption status, and antivirus status.
- Network and region: connection type, whether a VPN or proxy was in use, time zone, language, and country.
- Device setup: whether the computer was accessed remotely or managed by an employer or school, and whether certain tools used to disguise a device were present.

Anthropic says the check did not read chats, documents, or anything typed, and could not control your computer. I have no evidence against that, and neither, so far, does anyone else.

But keep the next part separate, because Anthropic itself does. The company admits the shipped code "was broader than the test required, and could have allowed for access to data that we did not collect." Independent teardowns of the module found a much wider capability than the collection list above. [MacRumors](https://www.macrumors.com/2026/12/29/anthropic-removes-claude-spyware/) reports the code could check things like the number of keyboard actions in five seconds, computer uptime, and whether the screen was locked, and other reporting on the teardown puts it at 153 system queries building a 136-field report on Windows. Capability is not collection. It is, however, exactly what you are asked to trust a vendor about, and Anthropic shipped that capability silently, encrypted, and remotely unlockable after sign-in. "Trust us, we only used the polite parts" is a hard sell after that.

Claude Code developer Addy Osmani apologised on Anthropic's behalf, saying the check was something "we should have been way more transparent about" and that the code "was broader than it needed to be." Notably, the official Help Center article contains no apology at all. It reads like a changelog entry for a feature nobody asked for.

## The update is the only step you can verify

The test is off for everyone, server-side. What remains on your machine, if you have not updated, is inactive code. These are the versions Anthropic names as removing it:

| Release channel | Clean version |
| --- | --- |
| Stable (the default) | 20.3155.2 |
| Latest | 20.9373.0 or higher |
| Staggered | 19.39161.8 or higher |

Claude Desktop updates itself on Mac and Windows unless your organisation manages updates, in which case Anthropic tells you to ask IT. On Linux, if you installed through apt, run `sudo apt update && sudo apt upgrade`. You can also grab the current build from claude.ai/download and compare version numbers yourself, which I would do rather than assuming the auto-updater got around to it over the holidays.

The phone apps are in a worse spot. Anthropic says iOS and Android included code for a similar test, that it is also turned off, and that upcoming app updates will remove it. No version numbers, no date. Until that update lands, the code sits on your phone, switched off by a server you do not control. That is the same arrangement that caused this mess, just with a promise attached.

As for the data already collected, Anthropic says it is being deleted and you do not need to request anything, except where the law requires it to keep records. There is no per-user confirmation and no way to check whether your account was included. You take the deletion on faith, same as the collection list.

## Can you check whether it ran on you?

Partly. Finding a file named Umber Finch proves nothing by itself, because Anthropic says the app created it when asking its servers for permission, before collecting anything. The more useful evidence is in the records and logs the app left behind, and a community script reads them: [Umber-Finch-check](https://github.com/LayoutXML/Umber-Finch-check) is a read-only Python 3.9+ script that makes no network requests and reports how far the check got on your machine.

![Four outcomes from the Umber Finch checker: no trace, started, activated, report accepted](/assets/img/posts/claude-desktop-hidden-test-traces.svg)
*Each stage leaves a different trace. Only the last one means a report reached Anthropic's server. (Diagram: loop and stack, trace behaviour from the Umber-Finch-check project)*

The affected builds shipped between December 15 and 28 across four version series: 19.28495.x, 19.39161.0 to 19.39161.7, 19.56994.x, and 20.3155.0 and 20.3155.1. Read the script before you run it, as you should with anything that inspects an app's data folder. Its limits are honest ones: logs rotate, records can be deleted, so "no trace" is not proof nothing happened, and it cannot tell you what any report contained. It was also built from reading the macOS builds, with Windows and Linux paths taken from the app code rather than tested.

Still, it beats the official answer, which is no answer. A vendor that runs a silent test on paying customers owes those customers a lookup, not a shrug and a deletion promise.

## My take

Fraud prevention is a real problem, and device signals are a legitimate tool against account farms. None of that required secrecy. A line in the release notes, a notice in the app, a narrower module that could only collect what the test needed: any of those would have turned this into a boring story about anti-abuse work.

Instead Anthropic shipped an encrypted, remotely activated fingerprinting module to personal accounts over Christmas, explained it only after researchers pulled it apart, and apologised through an employee's social post rather than its own statement. MacRumors notes this is not even the first time: in June, Claude Code was found carrying hidden code to identify some users, described then as an experiment against resellers, and removed after discovery. Once is a mistake. Twice is a process.

So update Claude Desktop to a clean version today, run the checker if you want to know what your logs say, and keep the episode in mind the next time any AI vendor asks for deeper access to your machine. The test is off. The habit that produced it is the thing to watch.

## Frequently asked questions

**Was my account part of the Claude Desktop test?**

Anthropic has not given users a way to tell. The test ran from December 15 to 27 on fewer than 10% of Free, Pro, Max, and Ultra accounts using Claude Desktop. It never ran on Team, Enterprise, or API accounts, or in Claude Code in the terminal, though a personal account used on a work device may have been included.

**Which Claude Desktop version removes the test code?**

Version 20.3155.2 on the stable channel, 20.9373.0 or higher on the latest channel, and 19.39161.8 or higher on the staggered channel. The test itself is already switched off for everyone, so updating removes the inactive code rather than stopping live collection.

**Did the test read my chats or documents?**

Anthropic says no. Its list of what was collected covers hashed device identifiers, hardware details, operating system and security settings, network and region settings, remote access or management status, and whether certain device-disguising tools were present. It also admits the shipped code was broader than the test required and could have allowed access to data it says it did not collect.

**I found an Umber Finch file. Does that mean data was collected?**

No. Anthropic says Claude Desktop created that file when it asked its servers for permission to run the check, before collecting anything. An offline checker script can read local records and logs to show whether the check started, activated, or had a report accepted, but finding no trace is not proof that nothing ran, because logs rotate.
