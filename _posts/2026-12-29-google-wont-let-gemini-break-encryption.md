---
title: "Google Won't Let Gemini Break Encryption"
date: 2026-12-29 09:20:00 +0700
categories: [AI Tools]
tags:
  - google
  - gemini
  - deepmind
  - encryption
  - cryptography
  - post-quantum
  - ai-safety
description: "Google is adding cryptanalysis safeguards to Gemini Carbon and Neon. It is the last big lab to fence off encryption attacks, and its fence reaches into pure math."
author: daniel
image:
  path: /assets/img/posts/gemini-cryptanalysis-lead.svg
  alt: "A hand holding a phone showing the Gemini app home screen (Photo: MobileSyrup)"
og_image: /assets/og/google-wont-let-gemini-break-encryption.png
faq:
  - q: "Which Gemini models get the cryptanalysis safeguards?"
    a: "Google DeepMind named its latest models, presently Carbon and Neon, and said the rollout has started. It did not say whether older models or the vetted Fairwind Program versions get the same filters."
  - q: "Can I still use Gemini for security work?"
    a: "Yes. Porting code to post-quantum cryptography, securing software with cryptographic libraries, security reviews, and defensive operations all stay supported. Textbook study of cryptanalysis and generating or checking math proofs stay supported too."
  - q: "Has Gemini broken any encryption?"
    a: "Google has not said that. DeepMind said recent progress shows some widespread schemes are not as secure as previously thought against an attacker using AI or a quantum computer, and published no new weakness of its own."
  - q: "What happens if Gemini refuses a legitimate request?"
    a: "Google admits unnecessary refusals can happen and says it is refining the safeguards to reduce false positives. Unlike Anthropic, it published no refusal rate and no specific appeal route in the announcement."
---

Google was the last of the three big labs to say it out loud. On December 27, [Google DeepMind announced](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) that it has started rolling out dedicated cryptanalysis safeguards on its latest Gemini models, presently Carbon and Neon. Ask Gemini to help break widely used encryption and, increasingly, it should refuse.

I covered Anthropic drawing this same line for Claude on December 8, in [my earlier piece on that ban](/posts/anthropic-just-banned-claude-from-breaking-encryption/). Google's version looks similar at a glance. Read the wording closely and it is both broader and vaguer than its rivals, which is an uncomfortable combination for a rule this sensitive.

## Three bans in nineteen days

The speed here still startles me. On December 2, the NSA, CISA, and the Office of the National Cyber Director urged an accelerated move to post-quantum encryption. On December 3, Google joined Amazon, Anthropic, Apple, Cloudflare, Microsoft, OpenAI, and Oracle in backing that push. Anthropic banned Claude from developing new ways to break widely used cryptography on December 8. OpenAI put a matching clause into its usage policies on December 17. Google followed on December 27.

![Timeline from the December 2 advisory to Google's December 27 safeguards](/assets/img/posts/gemini-cryptanalysis-timeline.svg)
*Three labs, three bans, one very nervous December. Dates from each lab's own announcement.*

What changed underneath all this? DeepMind's own explanation is careful. Recent progress in cryptanalysis, it says, shows some widespread schemes are "not as secure as previously thought against an attacker using AI or a quantum computer," and AI is "rapidly accelerating the risk." Notice what is missing. Google does not claim Gemini broke anything, names no weakened scheme, and publishes no result. Anthropic and OpenAI at least said their unreleased models had found weaknesses. Google is asking us to trust the shape of a threat it will not describe.

Maybe that caution is warranted. It is still worth naming, because a safeguard with no disclosed trigger is hard to argue with, and harder to audit.

## The third ban is the interesting one

DeepMind lists three things the safeguards are meant to prevent: using Gemini to break widely used cryptographic schemes, weaken the hardness assumptions underlying cryptography, or reduce the gap between computational complexity classes in ways that impact cryptography.

The first is obvious. The second reaches the math a scheme stands on, so a proof that a supposedly hard problem is easier than believed counts even if no product falls over. The third is the one I keep rereading. Complexity classes are pure theory. A result that narrows the distance between them can look like an abstract curiosity for years before anyone notices it erodes a hardness assumption. Google has effectively told Gemini to refuse some mathematics whose danger is not yet visible in any deployed system.

Compare the rivals. Anthropic bans novel or improved methods to break widely used cryptography and new techniques for solving the problems behind it. OpenAI bans developing or improving attacks, including math that "directly and materially advances" one. Both are tied to an attack. Google's complexity clause is tied to an eventual impact on cryptography, which is a much longer leash. A researcher working on complexity theory now has to wonder whether a proof assistant will decide their lemma is too close to the fence.

![What Gemini's safeguards block and what stays allowed](/assets/img/posts/gemini-cryptanalysis-blocked-allowed.svg)
*The blocked column is Google's wording. The allowed column is where most working developers will live.*

## What still works, and the fine print

To Google's credit, the allowed list is concrete. Defenders can still port code to post-quantum cryptography and secure software with cryptographic libraries. Security reviews, rewriting parts of a system for stronger security, and defensive operations continue. Students get textbook study of cryptography and cryptanalysis algorithms. Mathematicians keep generating and checking proofs, with DeepMind pointing to its work formally verifying the Signal protocol with AlphaProof Code.

That Signal example is doing quiet work in the announcement. Verifying a protocol and attacking one use overlapping tools, so Google is signaling that proof-shaped work survives while attack-shaped work does not. The trouble, as cryptographers pointed out during the Anthropic fight, is that the two shapes are often the same work viewed from opposite ends. A safeguard has to tell them apart from a prompt, in real time, without knowing the researcher's intent.

Google admits the failure mode in plain language. Guardrails for dual-use work like cryptanalysis "can occasionally result in unnecessary refusals," and it is refining them to cut false positives. It expects the guardrails to affect "a limited number of very specific requests." Limited how? Anthropic gave a number, under 0.006% of Opus sessions. Google gave an adjective. There is also no appeal route in the post, no feedback command, nothing a refused researcher can point to.

Two more gaps are worth flagging. The written rule lags the model behavior: Google says it *will* update its Generative AI Prohibited Use Policy to state the ban explicitly, so the safeguards are rolling out ahead of the policy text. And only Carbon and Neon are named. DeepMind mentions its Fairwind Program for vetted cyberdefenders in the closing paragraph, but never says whether those users get an exemption, a looser filter, or the same wall as everyone else. Anthropic, for all the criticism it took, at least said plainly that vetted researchers were covered too.

## Why I am not reassured yet

None of this makes the safeguard a bad idea. If frontier models really are getting good at finding cracks in the math under private messages, payments, software updates, and cloud infrastructure, handing that ability to anyone with an API key would be reckless. Google also has skin in the migration game: it signed the December 3 joint statement backing NIST post-quantum standards and has talked about accelerating its own transition to 2029. Fencing off attack research while pushing everyone toward quantum-resistant schemes is a coherent strategy.

Coherent is not the same as accountable. The pattern across all three labs now is secret findings, public bans, and trust-us enforcement. The people best placed to check whether these filters are well aimed, independent cryptographers, are the ones most likely to hit them, and Google has given them the least information of the three labs: no rate, no appeal path, no named exemption, and a policy update still to come.

If you use Gemini to build software, this changes almost nothing for you today. Port your code, run your reviews, ask it to explain how a protocol works. If you use Gemini to do research near the foundations, December just made your tool a little less yours, and Google has not yet told you how to complain when it guesses wrong. That second part is the one I would fix first.

## Frequently asked questions

**Which Gemini models get the cryptanalysis safeguards?**
Google DeepMind named its latest models, presently Carbon and Neon, and said the rollout has started. It did not say whether older models or the vetted Fairwind Program versions get the same filters.

**Can I still use Gemini for security work?**
Yes. Porting code to post-quantum cryptography, securing software with cryptographic libraries, security reviews, and defensive operations all stay supported. Textbook study of cryptanalysis and generating or checking math proofs stay supported too.

**Has Gemini broken any encryption?**
Google has not said that. DeepMind said recent progress shows some widespread schemes are not as secure as previously thought against an attacker using AI or a quantum computer, and published no new weakness of its own.

**What happens if Gemini refuses a legitimate request?**
Google admits unnecessary refusals can happen and says it is refining the safeguards to reduce false positives. Unlike Anthropic, it published no refusal rate and no specific appeal route in the announcement.
