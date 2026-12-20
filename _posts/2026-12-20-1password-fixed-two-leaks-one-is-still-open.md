---
title: "1Password Fixed Two Leaks. One Is Still Open"
date: 2026-12-20 15:27:11 +0700
categories: [Security Tools]
tags:
  - 1password
  - password-manager
  - browser-extension
  - autofill
  - privacy
description: "1Password fixed card digits and names leaking from its extension menu, but Terra says emails still leak by default. Update, then turn off one setting."
author: tomas
image:
  path: /assets/img/posts/1password-leak-lead.svg
  alt: "The 1Password extension Suggestions list showing an email address, an Identity, and saved cards (Screenshot: 1Password)"
og_image: /assets/og/1password-fixed-two-leaks-one-is-still-open.png
faq:
  - q: "Did this leak my 1Password passwords?"
    a: "No. Terra's research covers names and Identity labels, the first and last four digits of saved cards, and email addresses. It does not report passwords or full card numbers leaking, and the page needed your vault unlocked while you visited it."
  - q: "Which 1Password extension version do I need?"
    a: "Version 8.12.50.20 or newer, released December 15, 2026. That build fixed the name leak and added the email setting. The card digit leak was fixed earlier, in 8.12.48.25 on December 1. I checked the Chrome Web Store on December 20 and 8.12.50.20 was still the current stable build."
  - q: "Do emails still leak after I update?"
    a: "On default settings, Terra's December 15 retest says yes. Version 8.12.50.20 added a setting, Show emails and usernames in autofill suggestions, under Settings, then Autofill & save, then Suggestions. It is on by default, so updating alone does not close the email leak. Turn it off."
  - q: "Is this the same as the November 1Password breach?"
    a: "No. November was a backend breach where an attacker reached 1Password's servers and took account records, while encrypted vaults stayed untouched. This one is client side: a web page measuring your unlocked browser extension's autofill menu on your own machine. Different mechanism, different fix."
---

If you use the 1Password browser extension, do two things today. Update it to 8.12.50.20 or newer, then turn off one setting that the update leaves on. That is the whole job. The rest of this article is why a password manager that survived a server breach last month can still leak your email address to a web page, and why I think the leftover default is the real story here.

The short version: a researcher found that any page you visited while your vault was unlocked could work out your saved name, your email addresses, and the first and last four digits of your saved cards, without you clicking anything. 1Password fixed the card digits on December 1 and the names on December 15. Email addresses, according to the researcher's retest of the current build, still leak until you flip a setting yourself. I checked the Chrome Web Store this afternoon, December 20: 8.12.50.20, updated December 15, is still the stable build, so there is no newer fix quietly waiting for you.

One honesty note up front, because it matters. [BleepingComputer tried to reproduce the email leak and could not](https://www.bleepingcomputer.com/news/security/side-channel-attack-could-leak-1password-vault-data-to-any-site/). I will lay out both sides below. My advice does not change either way, because the fix costs you about twenty seconds.

## What leaked, and what did not

Precision first, since headlines about password managers tend to run hot. This was not "websites can steal your passwords." [Terra's research](https://www.terra.security/blog/1leak-1password-autofill-leak), published December 17 by researcher Oren Yomtov, lists three kinds of data a page could infer from the extension's autofill menu: your full name or Identity label, the first and last four digits of each saved card, and your email addresses. Passwords are not on that list. Neither are full card numbers.

The conditions matter too. Your vault had to be unlocked, and you had to open the malicious page. No click on the autofill menu was needed, and the page could run the whole thing with its form field and the menu hidden, looking like any other page while it worked. That last part is what makes this more than a curiosity. A locked vault was not exposed, and a page you never visited could not do anything. But most of us keep our vaults unlocked for long stretches, which is exactly the window this attack uses.

| Data | Status on 8.12.50.20 |
|---|---|
| First and last four digits of saved cards | Fixed December 1, in 8.12.48.25 |
| Full name from saved Identities | Fixed December 15, in 8.12.50.20 |
| Email addresses and usernames | Still leak on default settings, per Terra's retest |

## How a page measures a menu it cannot see

This is the clever part, and I mean that as a compliment to the research, not to the flaw. The 1Password inline menu, the drop-down that offers to fill a name, email, or card field, is drawn inside a closed shadow root. Page JavaScript cannot read its contents, and Terra confirms that protection holds. The page never sees your entries.

What it can see is size. 1Password filters the menu as text changes in the field: entries that do not match drop out, and the menu gets shorter. So the page focuses one of its own inputs, writes a guess into it, then asks the browser which element sits at a point below the field. Checking points further down reveals where the menu ends, which reveals how tall it is. If the menu is still there, something you saved contains the guess, so the page adds a character and tries again. If the menu vanished, the guess was wrong and gets dropped. Each guess costs one frame of rendering, so the brute force moves fast. On Terra's test vault, getting the first and last four digits of three saved cards took about 15 seconds, and adding a full email address took under 30. Those are the researcher's numbers on their vault, not a promise for every vault, but they tell you the scale: this is a coffee sip, not an afternoon.

![Diagram showing the leak chain: you visit a malicious page, the page types guesses into form fields, the page measures the autofill menu height, and it repeats per character to reconstruct names, emails, and card digits](/assets/img/posts/1password-leak-chain.svg)
*The menu contents stay hidden from the page. Its height does not, and height turns out to be enough.*

The hiding trick, running the brute force with the field and menu completely invisible, comes from Marek Tóth's DOM-based extension clickjacking research presented at DEF CON 33. Terra also points at an uncomfortable contrast: 1Password's own clickjacking advisory says no webpage can directly access your information without interaction with the autofill element. This page needed no interaction at all.

## Two fixes, and a decision that changed

Terra reported the flaw to 1Password through HackerOne in October 2026, against extension version 8.12.41.1 on default settings. Per Terra's timeline, 1Password confirmed that a page can infer saved information through inline suggestions without autofilling anything.

On December 1, version 8.12.48.25 fixed the card leak by matching card suggestions on the item's title instead of its number, taking the digits out of the menu's search entirely. For names and emails, Terra says 1Password initially decided to keep field matching because it helps people find the right entry, accepting what it called the residual exposure. A week later, on December 8, that position changed: name matching would go, and an email setting would be added.

December 15 delivered both. Version 8.12.50.20 shipped, and [1Password's release notes](https://www.1password.community/product-updates/1password-in-the-browser-8-12-50-26495) describe the changes in plain feature language: "Identity suggestions in forms now match the identity's title instead of the name saved in it," and "You can now turn off email and username suggestions." No mention of Terra, no mention of a leak. Terra retested that build and reports the split result: names no longer leak, email addresses still do, because the menu still shrinks as entries drop out and the new setting ships on.

![Timeline from Terra's October 2026 report through the December 1 card fix and December 15 name fix, ending with Terra's December 17 retest showing emails still leak](/assets/img/posts/1password-leak-timeline.svg)
*The December 8 reversal is the part I keep coming back to. The safer design was available all along; it just needed a push.*

I want to be fair about the engineering trade here. Matching suggestions against your actual email is genuinely useful when you have three logins for the same site. But usefulness is an argument for offering the feature, not for defaulting it on after a researcher has shown it leaks. The card fix proves 1Password knows how to remove a field from the menu's search when it wants to. Email got a toggle instead of the same treatment, and toggles that ship on protect almost nobody, because almost nobody goes looking for them. That is the lazy part of this story, and I do not think "lazy" is too strong a word.

## The part where the evidence disagrees

Here is the asterisk, stated plainly. BleepingComputer tested Terra's 1Leak demo page in Chrome and Edge with an unlocked vault holding up to 10 logins and every option under Autofill & save, then Suggestions, switched on. No data leaked. They say the reason is unclear: during the test the demo reported that 1Password had stopped responding, paused for 25 seconds, then resumed, ending with 26 recovery attempts on Edge and 12 on Chrome. As of December 20, BleepingComputer's article still carries its original December 18 line that it reached out to 1Password and had not received a response. 1Password has not commented publicly on the research, at least not anywhere I could find today; the release notes are the whole public record from its side.

So we have a researcher retest saying emails leak, and a newsroom test that could not make it happen. I am not going to pretend that settles into a clean verdict. What I will say is this: the mechanism is not in dispute, both fixes match between Terra's account and 1Password's release notes, and the remaining question is how reliably the email inference runs against real vaults in real browsers. When the cost of closing the hole is one toggle and the cost of being wrong is your email addresses handed to any page you open, you do not wait for perfect certainty. You flip the toggle.

## Do this now

1. Update the extension in every browser you use, then confirm the version is 8.12.50.20 or newer. In Chrome, open chrome://extensions, find 1Password, and open Details to read the version. Restarting the browser usually pulls a pending extension update.
2. Open the 1Password extension's Settings, then Autofill & save, then Suggestions.
3. Turn off "Show emails and usernames in autofill suggestions." This is the researcher's recommendation for eliminating the attack, and it is the step the update does not do for you.
4. Repeat in each browser and each browser profile. Extension settings do not follow you across profiles.
5. Optional, if you want to see it with your own eyes: [Terra's 1Leak demo page](https://1leak.orentest.workers.dev/) runs locally in your browser and sends nothing to a third party, per both Terra and BleepingComputer. Open it with your vault unlocked, before and after the toggle, and watch what it can still infer.

![Diagram showing where the setting lives: Settings, then Autofill and save, then Suggestions, with the Show emails and usernames toggle on by default](/assets/img/posts/1password-leak-setting.svg)
*The setting exists because of this research. It ships on anyway, which is why this article exists.*

The trade for step 3 is small: suggestions stop matching on your email and username, so finding the right login among several for one site takes a beat longer. I will take that beat. One more habit is mine rather than the researcher's, so I will label it as such: lock your vault when you step away from the machine. Every version of this attack needs an unlocked vault, and a shorter unlocked window is a smaller target.

A scope note so I do not overclaim: Terra's report covers the Chromium extension. I found nothing in the research or the release notes that settles whether other browsers' extensions behave the same way. The setting lives in the extension either way, so flipping it wherever you run 1Password costs nothing.

## This is not the November breach

If you read [my November piece on the 1Password breach](/posts/1password-got-hacked-but-your-passwords-are-safe/), you may be wondering how both stories can be true. They can, because they are opposites. In November, an attacker reached 1Password's backend through a hijacked employee GitHub account and took account records, while encrypted vaults stayed untouched because the keys never leave your devices. I argued then that the design held, and I still think it did.

This leak never touches a server. It happens on your machine, in your browser, after you have unlocked the vault yourself. Zero-knowledge encryption protects your data from everyone who does not have your keys. It says nothing about what your own unlocked extension reveals to the page in front of you. The vault door is excellent. The little window the extension opens to help you fill forms turned out to be measurable from outside, and that is a different kind of problem, with a different owner: the defaults.

## My take

I still use a password manager, and this does not change that. The alternative, reused passwords typed from memory, leaks far worse things than an email address. But the pattern in this timeline bugs me. A researcher reports a leak in October. The first response fixes the scariest field, keeps the others for convenience, and accepts the exposure in writing. Only after a second round does the name fix land, and email, the identifier that ties your accounts together and feeds phishing, is left as an opt-out. If 1Password believes email matching is worth keeping, the honest version of that choice is a prompt that explains the trade, not a silent default.

Until then, the protection is in your hands, which is at least a place it works. Update, flip the toggle, and get on with your Sunday. Then go read the November piece if you want the full picture of what 1Password's design does and does not protect, because between the two incidents you get the honest version: strong vault, leaky window, defaults doing quiet damage.

## Frequently asked questions

**Did this leak my 1Password passwords?**

No. Terra's research covers names and Identity labels, the first and last four digits of saved cards, and email addresses. It does not report passwords or full card numbers leaking, and the page needed your vault unlocked while you visited it.

**Which 1Password extension version do I need?**

Version 8.12.50.20 or newer, released December 15, 2026. That build fixed the name leak and added the email setting. The card digit leak was fixed earlier, in 8.12.48.25 on December 1. I checked the Chrome Web Store on December 20 and 8.12.50.20 was still the current stable build.

**Do emails still leak after I update?**

On default settings, Terra's December 15 retest says yes. Version 8.12.50.20 added a setting, Show emails and usernames in autofill suggestions, under Settings, then Autofill & save, then Suggestions. It is on by default, so updating alone does not close the email leak. Turn it off.

**Is this the same as the November 1Password breach?**

No. November was a backend breach where an attacker reached 1Password's servers and took account records, while encrypted vaults stayed untouched. This one is client side: a web page measuring your unlocked browser extension's autofill menu on your own machine. Different mechanism, different fix.
