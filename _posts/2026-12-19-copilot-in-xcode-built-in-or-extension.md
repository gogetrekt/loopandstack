---
title: "Copilot in Xcode: Built-In or Extension?"
date: 2026-12-19 19:56:00 +0700
categories: [Dev Tools]
tags: [xcode, github-copilot, copilot, swift, apple]
description: "Copilot is now built into Xcode 27.3, but the old extension still documents more features. Here is which route fits your Mac, your Xcode version, and your plan."
author: priya
image:
  path: /assets/img/posts/copilot-xcode-lead.svg
  alt: "GitHub Copilot highlighted in Xcode's coding assistant agent picker, next to Antigravity, Claude Agent, and Codex. Image: GitHub"
og_image: /assets/og/copilot-in-xcode-built-in-or-extension.png
faq:
  - q: "Do I still need the Copilot for Xcode extension?"
    a: "Only if you want what the extension documents and the built-in route does not: inline completions as you type, Next Edit Suggestions, Copilot code review, and the MCP registry. GitHub's December 16 announcement describes the built-in integration as agentic coding inside Xcode's coding assistant, and neither GitHub nor Apple has published a feature-parity list. If you are on Xcode 27.3 and mainly want an agent that edits across files, the built-in route covers that. If completions are your daily driver, keep the extension."
  - q: "What do I need for the built-in Copilot in Xcode?"
    a: "Xcode 27.3 on a Mac running macOS Tahoe 26.6 or later, plus a GitHub account with any Copilot plan, including Free. Setup happens in Xcode, under Settings, then Intelligence: click Get next to GitHub Copilot, install it, then sign in from the Account row. No beta version of Xcode is needed anymore."
  - q: "Does Copilot Free work in Xcode?"
    a: "Yes. GitHub says all Copilot plans are supported in the built-in integration, and the extension works with Free too. Free gives you 2,000 code completions a month, limited chat and agent usage, and automatic model selection only, with no choice of model. Paid plans start at Pro for $10 a month and lift the completion cap while adding a monthly AI credit allowance for chat and agent work."
  - q: "Can my organization turn Copilot in Xcode off?"
    a: "Apple documents an MDM switch for managed Macs: setting the CodingAssistantAllowExternalIntegrations key to false turns off the coding assistant for managed devices. Apple describes that key in terms of the coding assistant and external integrations generally, and neither Apple nor GitHub has published a Copilot-specific MDM note, so confirm the behavior on a test device before you rely on it as a Copilot block."
---

GitHub Copilot now lives inside Xcode itself, and that sentence needs an asterisk. Since December 16, Copilot is generally available in the coding assistant built into Xcode 27.3, no beta required. The older Copilot for Xcode extension is still right there next to it. Two routes, one product name, and they are not the same thing.

My call, before the details: if your Mac can run Xcode 27.3, turn the built-in route on for agent work, because it is clearly where Apple and GitHub are heading. But do not uninstall the extension yet. On paper, the extension is still the fuller Copilot, and neither company has said the built-in version matches it. If you are stuck on an older Xcode or macOS, this decision makes itself, and the extension is your only door.

## What actually changed this week

Apple shipped Xcode 27.3 (build 27C47) on December 14. It includes Swift 6.4 and the 27.3 SDKs for iOS, iPadOS, tvOS, watchOS, macOS, and visionOS, and it requires a Mac running macOS Tahoe 26.6 or later. Two days later, [GitHub's changelog](https://blog.github.com/changelog/2026-12-16-github-copilot-in-xcode-now-in-stable-ga/) moved Copilot in the built-in assistant from public preview to general availability. During the preview period, which started November 4, you needed a beta Xcode to use it. That requirement is gone.

Apple's own release notes give the whole thing one line: "GitHub Copilot is now available in the coding assistant." That brevity is worth noticing, because it sets the pattern for everything below. The announcement is real, the feature list is thin.

The built-in route is also not arriving in an empty room. Xcode's assistant already hosts ChatGPT, Claude Sonnet and Opus, custom Chat Completions providers including locally hosted models, and agents that speak the Agent Client Protocol. The lead image above is GitHub's announcement graphic: Copilot in the agent picker beside Antigravity, Claude Agent, and Codex. [Antigravity hit 5 million users](/posts/google-antigravity-hit-5-million-users/) this month, and Apple is now the shelf all of these agents compete on. Distribution is the story here as much as capability.

![Two panels comparing requirements: the built-in route needs Xcode 27.3 and macOS Tahoe 26.6 or later, the extension runs on Xcode 14 and macOS 13 or later](/assets/img/posts/copilot-xcode-requirements.svg)
*What each route needs, per GitHub's December 16, 2026 announcement and the extension's documentation. GitHub has not announced feature parity between the two.*

## The built-in route: an agent, native to Xcode

What GitHub actually promises for the built-in integration is agentic coding in the native Xcode workflow: writing code, exploring your codebase, and making changes across files. Apple adds one important mechanical detail in its setup documentation. When you choose an agent in the coding assistant, it automatically has access to Xcode capabilities such as building and testing your app. That is a real advantage over anything bolted on from outside. An agent that can build, run tests, and see the results inside the same window closes the loop faster than one guessing from file contents.

Xcode 27.3 also ships four new skills for coding agents: one for adding touch support to Mac apps on touch displays, one that helps agents write localizable code and catch localization mistakes (with new tools for manipulating String Catalogs), one for writing and analyzing Siri Evaluations tests, and one for building with Apple's Foundation Models framework, including sessions, tool calling, and @Generable. Those skills serve whichever agent you pick, Copilot included, and they are the kind of Xcode-native depth an external app cannot easily copy.

Setup is short, and it happens entirely in Xcode:

1. Update to Xcode 27.3 on macOS Tahoe 26.6 or later.
2. Open Xcode, then Settings, then Intelligence.
3. Click Get next to GitHub Copilot under Agents, then Install.
4. Sign in from the Account row using the More button, and follow the browser sign-in if one appears.
5. Pick Copilot in the coding assistant and start prompting.

Two practical notes from Apple's documentation. First, an agent you enable may access your project files and other information when processing requests, and Apple points you to the "About Intelligence in Xcode & Privacy" page in the same settings pane for the details. Read it before you point an agent at a client codebase. Second, you control which commands, tools, and skills agents may use on your behalf. That control surface is part of the product, not fine print.

![Xcode's coding assistant working through a todo list beside Swift code in the Landmarks project](/assets/img/posts/copilot-xcode-assistant.svg)
*Xcode's coding assistant planning a multi-step change next to the code it will edit. Copilot now works through this same native surface. Image: Apple*

## The extension is still the fuller Copilot

The separate GitHub Copilot for Xcode app has been shipping since 2024, and its documented feature list is longer than anything GitHub claims for the built-in route: inline completions, chat, code review, Agent Mode, Next Edit Suggestions, an MCP registry, and Copilot Vision. Its Agent Mode edits files directly, runs terminal commands with visible output, searches the codebase, creates files, and runs MCP tools you configure.

It also runs in far more places. The extension needs macOS 13 or later, Xcode 14 or later, and a GitHub account. Plenty of teams are pinned to older Xcode versions by a macOS ceiling, a CI image, or a client project that will not move until spring. For them, the built-in announcement changes nothing this quarter.

The trade-off is friction, and anyone who has installed the extension knows the ritual. You install a separate app, either with `brew install --cask github-copilot-for-xcode` or a DMG, then grant three permissions: Background, Accessibility, and the Xcode Source Editor Extension, the last of which you enable by hand in System Settings. Sign-in copies a code to your clipboard for you to paste into GitHub's login page. After every update, Xcode must restart before the new version works correctly. None of this is hard. All of it is the texture of a tool living outside the IDE it serves.

GitHub's own feature matrix adds a useful honesty check. For Xcode as a client, agent mode, chat, code completion, code review, and MCP are marked supported, while Next Edit Suggestions and Vision are still preview, and workspace indexing and code referencing are not supported in Xcode at all. The matrix itself is labeled public preview. So even the fuller route has unfinished corners, and the matrix does not separate the built-in integration from the extension, which tells you how unsettled the bookkeeping still is.

One setup tip from the extension's documentation is worth repeating: GitHub recommends disabling Xcode's own Predictive code completion under Preferences, Text Editing, Editing, to avoid two completion systems fighting over the same keystrokes. Press Tab to accept the first line of a Copilot suggestion, hold Option to see the full suggestion, and Option plus Tab to accept all of it.

![The Copilot for Xcode extension in agent mode, answering a question about compile errors beside SwiftUI code](/assets/img/posts/copilot-xcode-extension.svg)
*The separate extension in agent mode, working through compile errors in a SwiftUI file. Image: GitHub*

## Side by side

| Built-in (Xcode 27.3) | Extension (Copilot for Xcode) |
| --- | --- |
| **Requires:** Xcode 27.3 and macOS Tahoe 26.6 or later | **Requires:** Xcode 14 or later and macOS 13 or later, plus a GitHub account |
| **Status:** Generally available since December 16, 2026, in stable Xcode | **Status:** Still available as a separate option, per GitHub |
| **Setup:** Xcode, Settings, Intelligence, then Get next to GitHub Copilot and sign in | **Setup:** Separate app install, then Background, Accessibility, and Xcode Source Editor Extension permissions |
| **Plans:** All Copilot plans supported, including Free | **Plans:** Works with Free and paid plans; GitHub's plans page lists Xcode agent mode on every plan |
| **Documented features:** Agentic coding in the native workflow, with Xcode build and test tools available to the agent | **Documented features:** Inline completions, chat, agent mode, Next Edit Suggestions, MCP registry, code review, Copilot Vision |

Read that last row again, because it is the whole decision. The built-in column is one strong capability. The extension column is a product. GitHub may close that gap quickly, and the direction of travel is obvious, but "may" is doing real work in that sentence. Nobody at GitHub or Apple has published a parity list, a migration guide, or a date.

## What it costs, either way

The route you pick does not change the price. Copilot Free costs $0, needs no credit card, and gives you 2,000 code completions a month with limited chat and agent usage and automatic model selection only. You do not get to choose the model on Free, and Copilot Chat skills in IDEs are excluded. Pro is $10 a month with 1,500 AI credits, Pro+ is $39 with 7,000, and Max is $100 with 20,000. For organizations, Business is $19 per seat with 1,900 credits per user pooled across the org, and Enterprise is $39 with 3,900, with usage beyond the pool billed at $0.01 per credit.

The billing shape matters for agent work specifically. Chat and agent sessions consume AI credits based on the tokens a model reads and writes, while inline completions on paid plans are not metered that way. A developer who lives on completions and a developer who delegates multi-file agent tasks are buying two different products under one subscription. If your team uses Copilot code review, note that [who pays for those reviews changes on December 30](/posts/copilot-code-review-is-changing-who-pays/) for organizations that never saved a billing choice. That deadline is two weeks away and easy to miss.

## Managed Macs and the fine print

If you administer Macs, Apple documents one switch: setting the `CodingAssistantAllowExternalIntegrations` key to `false` in an MDM profile turns off the coding assistant for managed devices. Apple describes the key in terms of the coding assistant and external integrations generally. Neither Apple nor GitHub has published a note confirming exactly how that key treats Copilot specifically, so treat it as the documented lever and verify on a test machine before you promise your security team anything.

One more Xcode 27.3 detail that will bite somebody's CI script: 27.3 is the final release supporting the .xip format. Xcode now also ships as an Apple Encrypted Archive, extracted with `archiveutil extractXcodeAEA`. If your pipeline downloads Xcode .xip files by URL, this is the release to fix that, not the next one.

## My call

I keep coming back to the same split. The built-in route wins on integration: native build and test access, Xcode's new agent skills, no separate app, no permission ritual, updates handled by Xcode itself. The extension wins on documented capability and on reach: completions, code review, Next Edit Suggestions, and a requirements bar low enough for almost any Mac still doing iOS work.

So here is the practical version. On Xcode 27.3, enable the built-in Copilot today and use it for the multi-file agent tasks it is built for. Keep the extension installed for completions and code review until GitHub publishes a parity list that says otherwise. On anything older, install the extension and stop feeling behind; you are not missing a different Copilot, you are missing a different doorway to it.

The thing to watch is not the next model announcement. It is whether GitHub ever writes the sentence "the built-in integration now includes completions" in a changelog. Until that sentence exists, the honest answer to "built-in or extension" is "both, for different jobs," and I would rather give you that than a tidy migration story neither vendor has actually told.

## Frequently asked questions

**Do I still need the Copilot for Xcode extension?**

Only if you want what the extension documents and the built-in route does not: inline completions as you type, Next Edit Suggestions, Copilot code review, and the MCP registry. GitHub's December 16 announcement describes the built-in integration as agentic coding inside Xcode's coding assistant, and neither GitHub nor Apple has published a feature-parity list. If you are on Xcode 27.3 and mainly want an agent that edits across files, the built-in route covers that. If completions are your daily driver, keep the extension.

**What do I need for the built-in Copilot in Xcode?**

Xcode 27.3 on a Mac running macOS Tahoe 26.6 or later, plus a GitHub account with any Copilot plan, including Free. Setup happens in Xcode, under Settings, then Intelligence: click Get next to GitHub Copilot, install it, then sign in from the Account row. No beta version of Xcode is needed anymore.

**Does Copilot Free work in Xcode?**

Yes. GitHub says all Copilot plans are supported in the built-in integration, and the extension works with Free too. Free gives you 2,000 code completions a month, limited chat and agent usage, and automatic model selection only, with no choice of model. Paid plans start at Pro for $10 a month and lift the completion cap while adding a monthly AI credit allowance for chat and agent work.

**Can my organization turn Copilot in Xcode off?**

Apple documents an MDM switch for managed Macs: setting the CodingAssistantAllowExternalIntegrations key to false turns off the coding assistant for managed devices. Apple describes that key in terms of the coding assistant and external integrations generally, and neither Apple nor GitHub has published a Copilot-specific MDM note, so confirm the behavior on a test device before you rely on it as a Copilot block.
