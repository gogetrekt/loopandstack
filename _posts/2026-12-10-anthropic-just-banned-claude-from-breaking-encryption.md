---
title: "Anthropic Just Banned Claude From Breaking Encryption"
date: 2026-12-10 14:22:00 +0700
categories: [AI Tools]
tags: [anthropic, claude, encryption, cryptography, ecc, post-quantum, ai-safety]
description: "Anthropic now blocks Claude from research that could break widely used encryption. The ban is narrow, but cryptographers say it locks out the wrong people."
author: daniel
image:
  path: /assets/img/posts/anthropic-claude-encryption-lead.svg
  alt: "A combination padlock resting on a laptop keyboard (Photo: Sasun Bughdaryan / Unsplash)"
og_image: /assets/og/anthropic-just-banned-claude-from-breaking-encryption.png
faq:
  - q: "Can I still use Claude for security work?"
    a: "Yes. Adding encryption to an app, finding bugs in cryptography code, and fixing weak configurations are all still allowed. Only developing new or improved ways to break widely used cryptography is banned."
  - q: "Does the ban apply to vetted security researchers?"
    a: "Yes. The safeguards apply to all customers, including members of Anthropic's Cyber Verification Program. That is the part researchers object to most."
  - q: "Is my encrypted data at risk right now?"
    a: "The US government has said there is no immediate widespread threat to deployed cryptography. The weakness Anthropic and OpenAI found affects a weaker variant of elliptic curve cryptography, and the details have not been disclosed."
  - q: "Why did Anthropic do this now?"
    a: "Anthropic's own models found weaknesses in the math behind elliptic curve cryptography in October, and OpenAI replicated the findings in November. The NSA called for a faster move to post-quantum cryptography on December 2, and Anthropic published the ban on December 8."
---

On December 8, Anthropic drew a line through one of the most sensitive jobs you can give an AI: figuring out how to break encryption. Claude's Usage Policy now prohibits using it to develop new or better ways to break widely used cryptography, or to solve the math problems that cryptography's security rests on. The safeguards are already live on Opus 5.5, Fable 5.2, and Mythos 5.2.

My take, up front: the ban makes sense as a stopgap and fails as a strategy. The risk Anthropic is guarding against is real, and I will get to it. But the people most likely to trip over this ban are not attackers. They are the researchers who find the flaws before attackers do, and Anthropic's own announcement admits the net will catch them.

## A very strange week

This did not come out of nowhere. It came out of a week that moved fast, and the order of events matters.

On November 30, Anthropic published papers on lattice cryptography, including a theoretical algorithm against the math behind two post-quantum standards. The company stressed it had no practical consequences for today's systems. Two days later, on December 2, the NSA urged owners and operators of national security systems to speed up their move to post-quantum cryptography, citing undisclosed discoveries by frontier AI companies.

On December 3, nine big tech companies signed a joint statement endorsing the NSA and CISA calls to adopt post-quantum cryptography. On December 5, OpenAI and Anthropic confirmed they were the source, saying they had found weaknesses in the math behind some cryptography while testing unreleased models, and were restricting access to their findings.

Then on December 7, the New York Times named the area of concern: elliptic curve cryptography, the math that protects web browsing, messaging, bank transactions, and Bitcoin. The Times reported Anthropic first found the weakness in October, OpenAI largely replicated it in November, and exploiting it does not need a quantum computer. It appears to affect only a weaker variant of ECC. The specific curve, the severity, and the computing power needed remain undisclosed, and the US government has said there is no immediate widespread threat to deployed cryptography.

One day later, Anthropic published the ban.

![A red padlock sitting on a backlit laptop keyboard](/assets/img/posts/anthropic-red-padlock-keyboard.svg){: width="350" }
*Encryption went from a math problem to a policy fight in about a week. (Photo: rupixen.com / Pexels)*

## What Claude can and cannot do now

The new rule is narrower than the headlines make it sound, and wider than Anthropic probably intends. The [Usage Policy](https://claude.com/changelog/cyber-safeguards-cryptanalysis) now bans developing novel or improved methods to break widely used cryptography, including legacy or deprecated schemes, or solving the mathematical problems behind them. The safeguards cover research aimed at new attacks on today's standard algorithms, their post-quantum replacements, and the design of secure communication protocols. Requests caught by the safeguards will soon show up under a "cryptanalysis" category.

It applies to everyone, including members of Anthropic's Cyber Verification Program, the vetted security professionals who get broader access to the models precisely so they can do security research. Anthropic expects the safeguards to affect less than 0.006% of sessions on Opus, which sounds tiny until you remember that the people in that 0.006% are, by definition, the people doing this exact work.

What still works: adding encryption to an app, developing non-cryptographic quantum algorithms, finding bugs in cryptography code, and fixing flaws like outdated cipher suites or weak random seeds. Teaching or explaining published work is fine too. If your job is building software with encryption in it, rather than breaking encryption itself, this ban should not touch you.

Here is the catch, and it comes from Anthropic itself. The safeguards may block some non-violative work, including the design of new cryptography and math research that overlaps with it, like number theory and computational complexity theory. They may also flag permitted work by mistake. If that happens to you, Anthropic says to report it with `/feedback` in Claude Code.

## The researchers who hate it

The strongest pushback arrived the same day as the ban, from Paul Grubbs, a cryptography researcher at the University of Michigan. I read his [essay](https://web.eecs.umich.edu/~paulgrub/essay.html), and the part that stayed with me is the bluntness: the restrictions could be "nothing short of a catastrophe for public cryptographic research." Of Anthropic's announcement, he wrote that it "chills me to the bone."

His central point is one that non-cryptographers tend to miss: attacking cryptography and building cryptography are the same activity. When Grubbs sits down to prove a new construction is secure, a substantial part of the job is designing a cryptanalytic attack against it. The proof works by showing that an attack on the construction can be turned into an attack on some underlying hard problem. It is not a metaphor. It is literally what he is doing.

He has history on his side. Paul Kocher's work on side-channel attacks and Serge Vaudenay's work on padding oracle attacks both came out of public research, and both changed how the whole internet thinks about secure systems. Grubbs asks the obvious question: would a researcher trying to do that kind of work today, with a frontier model, even get an answer? Read Anthropic's list and the worry sharpens. The third item is not attacks on protocols. It is "the design of secure communication protocols" itself. Taken at its word, the policy puts constructive protocol design, the bread and butter of applied cryptography, inside the cryptanalysis safeguards.

![JavaScript code on a laptop screen in an editor](/assets/img/posts/anthropic-code-screen.svg){: width="350" }
*Cryptographers do their attack work in editors like this one. Grubbs' point is that the attack is the proof. (Photo: Marc Mueller / Pexels)*

The false positives are already visible. Matthew Green, an associate professor at Johns Hopkins, posted a screenshot showing Claude Fable 5.2 refusing a range of cryptography prompts, from elliptic-curve discrete logs to AES-128. Lukasz Olejnik, an independent cybersecurity researcher, [told The Register](https://www.theregister.com/ai-and-ml/2026/12/08/anthropic-forbids-claude-from-being-used-to-conjure-hostile-math/5315434) the policy will impair legitimate independent researchers while barely slowing serious threat actors. "At best, this policy buys a brief, largely symbolic delay," he said.

And the week kept escalating past Anthropic. On December 8, Microsoft president Brad Smith proposed that certain dangerous AI capabilities, explicitly including the ability to break encryption, might be reserved for government institutions and national laboratories. The Financial Times reported the NSA had asked frontier labs to pause their cryptographic investigations and confine further work to small teams cooperating with the agency.

Grubbs is not just complaining. He wants safeguards co-designed with academic and industry cryptographers, plus access programs that let independent researchers use the models without the new limits, with no citizenship or security clearance required. As a hedge, he suggests cryptographers invest in open-weight model infrastructure so the field does not depend on a frontier lab's permission. His suggested hardware: a Mac Studio with the top M5 Ultra chip, 512 GB of memory, and a 1 TB SSD. Price: $22,299. That is what independence costs when the tools live in someone else's cloud.

## What changes for you

If you are an ordinary Claude user, almost nothing. You can still ask it to add encryption to your app, review your crypto code for bugs, or explain how a protocol works. The ban targets a thin slice of advanced research, and Anthropic's 0.006% estimate says most people will never see it.

The part worth watching is not your own usage. It is the migration clock. The discoveries behind this whole episode are still secret, but the industry response is public and moving fast. Google has already announced Chrome will stop trusting certificate authorities using ECDSA P-256 keys starting March 15, 2027, and I covered what that means for site owners in my earlier piece on [Chrome dropping trust in some HTTPS certificates](/posts/chrome-will-stop-trusting-some-https-certificates-in-march/). The post-quantum transition, which was supposed to take years, is now being talked about in months.

I think Anthropic had to do something. A company that discovers its own product can find holes in the math protecting the internet cannot just ship that capability to everyone and hope for the best. But a blanket ban that also covers vetted researchers, with false positives admitted in advance, is the bluntest possible version of something. The people who keep encryption honest try to break it in public, with their names on the work. Push that work behind closed doors and the internet does not get safer. It gets quieter, and quiet is not the same thing.

The details of what the models found are still undisclosed, and that is the part that should bother you most. Until Anthropic and OpenAI say what they found, nobody outside a small circle can judge whether this ban is proportionate or an overreaction. Cryptographers, reasonably, want to see the math.

## Frequently asked questions

**Can I still use Claude for security work?**
Yes. Adding encryption to an app, finding bugs in cryptography code, and fixing weak configurations are all still allowed. Only developing new or improved ways to break widely used cryptography is banned.

**Does the ban apply to vetted security researchers?**
Yes. The safeguards apply to all customers, including members of Anthropic's Cyber Verification Program. That is the part researchers object to most.

**Is my encrypted data at risk right now?**
The US government has said there is no immediate widespread threat to deployed cryptography. The weakness Anthropic and OpenAI found affects a weaker variant of elliptic curve cryptography, and the details have not been disclosed.

**Why did Anthropic do this now?**
Anthropic's own models found weaknesses in the math behind elliptic curve cryptography in October, and OpenAI replicated the findings in November. The NSA called for a faster move to post-quantum cryptography on December 2, and Anthropic published the ban on December 8.
