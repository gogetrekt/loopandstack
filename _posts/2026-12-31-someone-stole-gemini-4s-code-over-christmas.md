---
title: "Someone Stole Gemini 4's Code Over Christmas"
date: 2026-12-31 08:05:00 +0700
categories: [AI Tools]
tags:
  - google
  - gemini
  - gemini-4
  - ai-security
  - data-breach
description: "An attacker copied Gemini 4 Hydrogen and Carbon code on December 24 and 25. Google confirms the theft, but will not say whether the model weights went too."
author: daniel
image:
  path: /assets/img/posts/gemini-4-code-theft-lead.svg
  alt: "The Gemini desktop web interface, prompt box and model picker visible (Screenshot: Humai)"
og_image: /assets/og/someone-stole-gemini-4s-code-over-christmas.png
faq:
  - q: "What exactly was stolen from Google?"
    a: "Google says an attacker obtained copies of code from versions of Gemini 4 Hydrogen and Gemini 4 Carbon, taken from a standalone cloud testing environment on December 24 and 25, 2026. It has not said how much code was copied or which files were involved."
  - q: "Were Gemini model weights stolen?"
    a: "Google has not said. Neither its December 29 statement nor Alphabet's securities disclosure mentions weights, the trained numbers that determine how a model behaves. That silence is the biggest open question in the incident."
  - q: "Was my Gemini data or account affected?"
    a: "Google says there are no signs of unauthorized access to customer, user, or training data, no model tampering, and no insider involvement. It also says its products and operations continue to run normally, so there is nothing for Gemini users to change or reset based on what has been disclosed."
  - q: "How did the attacker get in?"
    a: "Google says the attacker exploited a vulnerability involving an employee credential to reach the testing environment. It has not described the vulnerability, whether the credential was stolen or misused, or who the attacker was. It says it is working with law enforcement to identify them."
---

Somebody spent Christmas inside Google's Gemini testing environment, and they did not leave empty-handed.

On December 29, [Google confirmed](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) that an attacker broke into a standalone cloud testing environment on December 24 and 25 and obtained copies of code from versions of Gemini 4 Hydrogen and Gemini 4 Carbon. Entry came through a vulnerability involving an employee credential. Google says it blocked the access, found no sign of model tampering or insider involvement, and saw no unauthorized access to customer, user, or training data.

That is the confirmed part. I keep coming back to the word Google chose, and the one it avoided. It said code, repeatedly. It never said weights. Until it does, nobody outside Google actually knows how bad this is.

## Two new models, one quiet holiday

These were not dusty legacy systems. Carbon was announced on October 28 and began rolling out more widely on November 10. It is still Google's highest-end model, with advanced cybersecurity capabilities that are exactly why its early access was restricted. Hydrogen followed on November 12, aimed at development work, and has since been superseded by Helium.

So the attacker copied code for a current flagship and a model that was current about six weeks earlier. Both were, in Google's phrase, widely available. Neither was the unreleased next generation, and Google says it has seen no indication the attacker reached those systems. That sentence is doing a lot of reassuring, and I believe it as far as it goes. It just does not go very far.

![Timeline from Carbon's October 28 announcement to Google's December 29 disclosure](/assets/img/posts/gemini-4-code-theft-timeline.svg)
*Carbon was nine weeks old when its code was copied. Hydrogen was younger. (Chart: loop and stack)*

The timing was not subtle either. Christmas Eve and Christmas Day are when skeleton crews watch dashboards and everyone else is offline. Attackers know that. Google's security teams did block the access, but the company has not said when it detected the intrusion, how long the attacker was inside, or how much left before the door closed. Those are normal things to withhold during an investigation. They are also the difference between a smash-and-grab and a long, careful shopping trip.

## Code is not weights, and that gap is the story

A frontier model is not one file. Around the trained model sits a large amount of ordinary, if very valuable, software: serving code, evaluation harnesses, tooling, configuration, safety plumbing. Stealing that tells a rival how Google builds and runs Gemini. It could reveal architecture choices, scaling tricks, and where the guardrails sit. That is a genuine loss.

Weights are something else. They are the trained numbers that make Carbon behave like Carbon. With weights, someone can run a working copy on their own hardware, study it for flaws, or retrain it cheaply so it stops refusing harmful requests. For a model with Carbon's cybersecurity strength, an unguarded copy is the nightmare version of this story.

![Diagram contrasting confirmed stolen code with the unmentioned model weights](/assets/img/posts/gemini-4-code-theft-code-vs-weights.svg)
*One column is confirmed. The other is where the real damage would live, and Google has said nothing about it. (Chart: loop and stack)*

[Reuters quoted](https://www.reuters.com/business/what-we-know-about-hack-that-hit-googles-ai-models-2026-12-30/) Juan Andres Guerrero-Saade of SentinelOne making exactly this split: if model code means the software that runs a trained model, the theft "isn't all that worrying." If it means weights, "that's a different level of concern altogether."

I would put it less calmly. Google is a company that writes careful sentences for a living, and this statement was clearly lawyered within an inch of its life. If the weights were untouched, saying so would have been the single most reassuring line available, right next to the assurances about user data. Google gave us those assurances. It did not give us that one. That is not proof the weights were taken. It is a reason to keep asking.

## Why Alphabet told the SEC

There is a second signal, and it points the same way. Alphabet disclosed the breach to US securities regulators under the rules for material cybersecurity incidents. Companies do not file those disclosures for embarrassment. Material means important to a reasonable investor, and Alphabet judged a theft with no customer data, no outage, and no tampering to clear that bar anyway.

Read those two facts together. Publicly, Google stresses what was not touched. Legally, its parent tells investors the incident matters. Both can be true, and I think both are. The value at risk here was never your chat history. It was the asset Google has spent billions training, and even a partial copy of the machinery around it has competitive value that is hard to price and impossible to un-steal.

Experts told Reuters this is the first disclosed theft of its kind from a major Silicon Valley AI firm. Isaac Evans of Semgrep called it the first publicly known theft of code from a leading AI company, and added the uncomfortable corollary: Google's security is strong enough that it may simply be better at noticing. Other labs may have been robbed and never known, or known and never said. I find that more plausible than the idea that everyone else's testing environments are spotless.

![The Google sign at 1250 Charleston Road in Mountain View](/assets/img/posts/gemini-4-code-theft-google-sign.svg)
*Google says products and operations are running normally. The investigation is about what left, not what broke. (Photo: History-Computer)*

## This was not a one-off attempt

Google's statement widens the frame in a way I wish more companies would. It says it has seen a number of attempts to access, distill, or exfiltrate AI model code, aimed at Google and other AI companies. Distillation is the quiet version of the same crime: querying a model at scale to train a copy of its behavior without ever touching its files. Google says it counters these campaigns with automated detection, anti-distillation sampling, and rapid account enforcement, layered under its Secure AI Framework.

Two days before Google's disclosure, French AI company Mistral said a security incident had affected some of its sandboxes, the controlled environments where models get stress-tested. Stolen credentials were revoked and the affected environments decommissioned. Reuters could not determine whether the two incidents were related, and neither can I. But the pattern is hard to miss: testing environments and credentials, at two labs, disclosed within 48 hours of each other, over the same holiday week.

That pattern should worry anyone who builds on these models. The weak point was not some exotic flaw in Gemini itself. It was an employee credential and a testing environment, the unglamorous plumbing every lab has. Carbon can reportedly find vulnerabilities in other people's code at a level that made Google restrict who could use it. None of that helps if the door to the room it lives in opens with the wrong key.

## What I am watching next

For Gemini users, there is nothing to do. No passwords to reset, no data exposure announced, no service change. If you were hoping for a chore, this incident does not give you one.

What I want is one sentence from Google about the weights, in either direction. If they were not taken, saying so ends the worst speculation and costs Google nothing it has not already spent. If they were, then the industry just learned that a frontier model's core can walk out over Christmas, and every lab's security budget is about to get a lot bigger. Google says it is working with law enforcement to identify the attacker. Fine. Identify them, by all means. But tell us what they carried out.

## Frequently asked questions

**What exactly was stolen from Google?**

Google says an attacker obtained copies of code from versions of Gemini 4 Hydrogen and Gemini 4 Carbon, taken from a standalone cloud testing environment on December 24 and 25, 2026. It has not said how much code was copied or which files were involved.

**Were Gemini model weights stolen?**

Google has not said. Neither its December 29 statement nor Alphabet's securities disclosure mentions weights, the trained numbers that determine how a model behaves. That silence is the biggest open question in the incident.

**Was my Gemini data or account affected?**

Google says there are no signs of unauthorized access to customer, user, or training data, no model tampering, and no insider involvement. It also says its products and operations continue to run normally, so there is nothing for Gemini users to change or reset based on what has been disclosed.

**How did the attacker get in?**

Google says the attacker exploited a vulnerability involving an employee credential to reach the testing environment. It has not described the vulnerability, whether the credential was stolen or misused, or who the attacker was. It says it is working with law enforcement to identify them.
