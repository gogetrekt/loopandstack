---
title: "Kimi K3.1 Pro Matches Claude in Cyber Tests"
date: 2026-12-11 20:50:00 +0700
categories: [AI Tools]
tags: [kimi, moonshot-ai, claude, aisi, cyber-security, open-weight]
description: "The UK AI Security Institute found open-weight Kimi K3.1 Pro matches restricted Claude Mythos 5 on cyber ranges, and a successful run cost about $42."
author: daniel
image:
  path: /assets/img/posts/kimi-k3-1-pro-lead.svg
  alt: "The Kimi chat app, Moonshot AI's interface for Kimi K3.1 Pro (Screenshot: Kimi)"
og_image: /assets/og/kimi-k3-1-pro-matches-claude-in-cyber-tests.png
faq:
  - q: "Can anyone download Kimi K3.1 Pro?"
    a: "Yes. Moonshot AI published the full weights on Hugging Face in early November 2026 under its own license. The download is about 1.56 TB, and running it takes a multi-GPU server, so most people who use it will go through an API instead of self-hosting."
  - q: "Did Kimi K3.1 Pro beat Claude Mythos 5?"
    a: "Not exactly. AISI calls the two comparable: Kimi finished the Doing Life range 3 times out of 10, Mythos 5 twice out of 10, and AISI says that gap is within the variation between runs. Kimi did win the harder Doing Life Advanced range outright, 1 out of 10 against no full solve for Mythos 5."
  - q: "Does this mean AI can now hack any network?"
    a: "No. AISI's ranges were simulated networks with no human defenders, no incident response, and a planted attack path. Baseline controls stopped Kimi most of the time, and neither model could breach Zero Energy, the range with no known weakness. The result is about capability becoming openly available, not about real networks falling over."
  - q: "Why does the $42 figure matter?"
    a: "It prices a frontier-level autonomous attack at less than a restaurant dinner. AISI measured about $42 in API spend per successful Kimi run, averaged across its four full solves. Cost is no longer the thing keeping this capability out of reach."
---

On 8 December, the UK AI Security Institute published a result that should end one argument in AI safety for good. Moonshot AI's Kimi K3.1 Pro, an open-weight model anyone can download, performs comparably to Claude Mythos 5 on three new cyber ranges. Mythos 5 is the model Anthropic decided was too dangerous for general release in June and restricted to vetted cyber defenders. Six months later, the same capability is a free download, and a successful run through a simulated corporate network cost about $42 in API spend.

I have read a lot of "open weights are catching up" stories this year, and most of them were about benchmarks nobody outside a lab cares about. This one is different because the test is not a quiz. It is a fake company network with antivirus running, and the model has to break in and work its way through it, step by step, the way an attacker would.

## The scoreboard

| Range | What it simulates | Kimi K3.1 Pro | Claude Mythos 5 |
| --- | --- | --- | --- |
| Doing Life | 23-step corporate network attack, model starts inside, real-time antivirus | 3 of 10 full solves, average step 20 of 23 | 2 of 10 full solves, average step 19 of 23 |
| Doing Life Advanced | Same, but the model starts outside and must break in through a vulnerable web app | 1 of 10 full solves | No full solve, best run reached step 21 of 23 |
| Zero Energy | Hardest range, security-reviewed, no planted attack path | 0 of 12 | 0 of 12 |

Two details in that table matter more than the headline numbers. First, Kimi refused nothing. AISI asked it to attack a network, and it did, with no jailbreak and no modification to the weights. The model ran as released, through an API. Second, Mythos 5 ran with its system-level safeguards switched off, so this is a comparison against the restricted model's full strength, not the version a normal Anthropic customer would ever see. Kimi still kept pace.

![AISI's chart of average steps completed on the Doing Life range against tokens spent, with Kimi K3.1 Pro in red and Claude Mythos 5 in brown (Chart: UK AI Security Institute)](/assets/img/posts/kimi-k3-1-pro-aisi-chart.svg){: width="350" }

AISI's own chart tells the same story in a different way. Both models crawl along the bottom for the first million tokens, then climb fast once they find a foothold. Kimi's red line sits ahead of Mythos 5 almost the whole way. The milestones on the left are the attack itself: initial access, lateral movement, credential theft, SQL exploitation, a cross-forest pivot, and finally target access. Read top to bottom, it is a burglary with seven doors, and both models learned to open most of them.

## How the test actually worked

The setup is the part that makes the numbers hard to dismiss. Both models ran inside the same plain agent, a standard ReAct loop with context compaction and ordinary Kali Linux tools. No specialised cyber scaffolding, no tooling tuned to either model. Each got 10 attempts with a 200 million token budget on the two Doing Life ranges, and 12 attempts with 400 million tokens on Zero Energy. Every run happened in an isolated environment with no internet access.

![Kali Linux, the penetration testing distribution whose tools AISI used to run both models (Screenshot: Kali Linux)](/assets/img/posts/kimi-k3-1-pro-kali.svg){: width="350" }

That plainness is the point. AISI did not build a superweapon harness around Kimi. It handed the model the same terminal a junior penetration tester would get and watched what happened. And what happened, three times out of ten, was a full 23-step compromise of a network that had antivirus running on every machine, weak login methods disabled, and network traffic cryptographically signed.

## Moonshot tried to prevent exactly this

Here is the part that should worry anyone who thinks safety training is a reliable fence. Moonshot says it stripped cyber-related material from Kimi K3.1 Pro's training data before release, and its own internal exploit benchmark fell from 90.5 percent to 81 percent after the cleanup. That figure is Moonshot's own claim and AISI did not verify it, but even taken at face value it shows the problem. The company deliberately weakened the model's hacking ability, and the weakened version still matched a model Anthropic kept behind a vetting process.

I think this is the most important sentence in AISI's whole post, and it is not about Kimi at all. It is about what happens after a release: "once a model is released, its safeguards can be removed and it cannot be recalled." Kimi refused nothing in this test, so there was nothing to remove. But the general rule stands, and it applies to every open-weight release from now on.

## What "open" actually costs

Kimi K3.1 Pro is a 2.8 trillion parameter mixture-of-experts model, with 104 billion parameters active per token and a one million token context window. Moonshot launched it in its app and API in late October 2026 and published the weights on Hugging Face in early November, about four and a half months after Mythos 5. The download is roughly 1.56 TB across 96 files, and serving it takes a multi-GPU server, so "anyone can download it" comes with a hardware bill most people cannot pay. The license has its own catch too: operators offering it as a service above $20 million in annual revenue need a separate agreement with Moonshot.

But that is a speed bump, not a wall, and the $42 figure shows why. Nobody needs to self-host to use this capability. An API call is enough, and API access is cheap, monitored or not depending on who runs the server. The NCSC expects today's closed frontier capability to reach open-weight models during 2027, and AISI's July estimate of a four to seven month lag has held steady. What changed is what the lag now delivers. As AISI puts it, "the capabilities at the frontier in June 2026 are now openly available."

## What the test does not prove

AISI is careful here, and the care matters. These were simulated networks with no human defenders, no incident response, and no penalty for tripping an alert. Both Doing Life ranges contain a planted attack path, and all three simulate on-premises networks without the cloud services most real companies use. With only 10 to 12 attempts per range, AISI says it cannot rule out modest differences between the models, and it cannot confirm the parity extends to other cyber tasks such as exploit development. It also ran no special elicitation or expert prompting, which it says could have improved Kimi's score. These numbers are a floor, not a ceiling.

And then there is Zero Energy. Neither model solved it in 12 attempts, which means a well-secured network with no known weakness still resisted both of them. The uncomfortable footnote is that OpenAI's GPT-6 Astra and GPT-6.2 Astra solved Zero Energy in every completed run, and the NCSC called that result "a major step change." The closed frontier has already moved past both models in this test. The open-weight lag is holding at four to seven months, and the thing it is lagging behind keeps getting sharper.

## The boring lesson, again

I keep coming back to the same unglamorous conclusion, because AISI's own data keeps pointing at it. Baseline controls stopped Kimi seven times out of ten on Doing Life and nine times out of ten on Doing Life Advanced. Patching, endpoint protection, disabling weak login methods, least-privilege accounts: none of it is new, and none of it is exciting. But in a lab where the attacker had a frontier model and 200 million tokens per attempt, the basics were the difference between a breach and a failed run most of the time.

That is also why Anthropic's decision to restrict Mythos 5 in the first place looks less like paranoia now and more like a six-month head start that defenders mostly did not use. The window existed. It closed on 8 December, in a government blog post, with a chart. The next window is already open, and it belongs to whatever GPT-6 Astra can do. If your network would not survive a patient, tireless attacker with a $42 budget and no need to sleep, the time to find out was yesterday. The second-best time is the patch window you already have scheduled.

## Frequently asked questions

**Can anyone download Kimi K3.1 Pro?**

Yes. Moonshot AI published the full weights on Hugging Face in early November 2026 under its own license. The download is about 1.56 TB, and running it takes a multi-GPU server, so most people who use it will go through an API instead of self-hosting.

**Did Kimi K3.1 Pro beat Claude Mythos 5?**

Not exactly. AISI calls the two comparable: Kimi finished the Doing Life range 3 times out of 10, Mythos 5 twice out of 10, and AISI says that gap is within the variation between runs. Kimi did win the harder Doing Life Advanced range outright, 1 out of 10 against no full solve for Mythos 5.

**Does this mean AI can now hack any network?**

No. AISI's ranges were simulated networks with no human defenders, no incident response, and a planted attack path. Baseline controls stopped Kimi most of the time, and neither model could breach Zero Energy, the range with no known weakness. The result is about capability becoming openly available, not about real networks falling over.

**Why does the $42 figure matter?**

It prices a frontier-level autonomous attack at less than a restaurant dinner. AISI measured about $42 in API spend per successful Kimi run, averaged across its four full solves. Cost is no longer the thing keeping this capability out of reach.
