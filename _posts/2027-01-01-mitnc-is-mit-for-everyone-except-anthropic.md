---
title: "MITNC Is MIT for Everyone Except Anthropic"
date: 2027-01-01 08:00:00 +0700
categories: [AI Tools, Software]
tags:
  - anthropic
  - claude
  - mit-license
  - open-source
  - ai-licensing
description: "MITNC grants MIT-style rights to everyone except Anthropic. Here is what versions 1.0 and 1.1 actually block, and why neither counts as open source."
author: daniel
image:
  path: /assets/img/posts/mitnc-no-claude-lead.svg
  alt: "The MIT + NO CLAUDE license text, granting permission to any person except any Excluded Party, defined first as Anthropic, PBC (License text: the-shop/mitnc, redrawn)"
og_image: /assets/og/mitnc-is-mit-for-everyone-except-anthropic.png
faq:
  - q: "Is MITNC an open source license?"
    a: "No. The Open Source Definition bans discrimination against persons or groups, and MITNC excludes Anthropic in version 1.0 and labs meeting its conduct test in version 1.1. The project itself calls both versions source-available, and GitHub shows the license as Other."
  - q: "Can I still use Claude Code on MITNC code?"
    a: "Yes, for your own non-Anthropic purposes. Section 2(c) of MITNC-1.0 says independent licensees may use the work with their own chosen tools, while granting Anthropic no right to retain, train on, evaluate, or distill from it. Whether a given product's data settings honor that is a separate question worth checking."
  - q: "Does MITNC ban commercial use?"
    a: "No. NC stands for No Claude in version 1.0 and No Capture in version 1.1, not Creative Commons NonCommercial. Everyone who is not an Excluded Party gets MIT-style rights, including selling copies."
  - q: "What changed in MITNC-1.1?"
    a: "Version 1.1, published December 24, 2026, drops the company name. It excludes any lab that trains on publicly available work and then restricts public research while keeping its internal model unrestricted, or gates a frontier model to invited users. Rights return after 30 consecutive days of publicly verifiable change."
---

The most honest license I have read in years opens by giving everything away, then takes it back from exactly one company.

MITNC-1.0, short for MIT + NO CLAUDE, grants the familiar MIT rights to use, copy, modify, publish, sublicense, and sell. Then Section 2 names the exception: Anthropic, PBC, its affiliates, people acting for it, and its systems, Claude and Claude Code included, get nothing. No crawling, no training, no benchmarking, no retaining. I think the protest is justified and the drafting is sharper than most protest documents manage. I also would not put a library I depend on under it, and the reasons why are the interesting part.

## One sentence from Anthropic started this

On December 18, Anthropic co-founder Sam McCandlish [announced](https://www.anthropic.com/news/expanding-safeguards-ai-research) that starting with the next Opus model, Claude will block work on LLM pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes. Blocked requests fall back to an earlier model. Since Fable 5.2, Anthropic has also been training its public models to improve more slowly at exactly this kind of research.

Then comes the sentence that lit the fuse: "Our internal research models do not have these limits." McCandlish argues that when Anthropic's own models find a compute multiplier, an algorithmic trick that does the same work with fewer chips, the company can guard it and slow down if needed. When a released model helps you find one, it cannot. That is a coherent safety argument. It is also, from the outside, a lab telling the public that the frontier is now a staff-only area. We saw a smaller version of this pattern when [Anthropic banned Claude from breaking encryption](/posts/anthropic-just-banned-claude-from-breaking-encryption/). This time the restriction is on building models at all.

The Shop, a Croatian web development agency, published MITNC-1.0 the next day, December 19 at 13:24 UTC. When I checked the [repository](https://github.com/the-shop/mitnc) on January 1, it had more than 26,000 stars. Licenses do not get stars. Grievances do.

![Timeline from Anthropic's December 18 announcement to 18,875 repositories on MITNC-1.0 by December 31](/assets/img/posts/mitnc-no-claude-timeline.svg)
*Thirteen days, start to finish. The repository count covers version 1.0 only. (Chart: loop and stack)*

## What the text actually does

Read the [frozen 1.0 text](https://github.com/the-shop/mitnc/blob/main/versions/MITNC-1.0/LICENSE) and the first surprise is how broad the Work is. Not just software: research, prose, documentation, benchmarks, datasets, weights, configurations. This is a license written by people thinking about training corpora, not just npm packages.

The exclusion is equally broad. An affiliate means more than 50 percent of voting interests or the power to direct management. The named systems run from ClaudeBot and Claude-SearchBot to any successor or internal research model, whenever they operate for Anthropic's benefit. Section 2 reserves every use you can list, and invokes the text and data mining opt-out in Article 4(3) of the EU copyright directive for good measure. The exclusion also flows down: derivatives, trained weights, and datasets built from the work stay under Section 2, and any purported sublicense to an Excluded Party is void.

Two details show real care. A non-excluded licensee who breaches unintentionally gets 30 days from written notice to cure before losing rights, so an honest mistake is not fatal. And Section 2(c) protects you: using the work with your own chosen tools for your own purposes is explicitly allowed. You can run Claude Code on MITNC code. The license just insists that doing so grants Anthropic no right to retain or train on it. Whether every product's data settings live up to that sentence is on you to check, because a license cannot reach into a settings page.

![Who gets what under MITNC-1.0: everyone else gets MIT rights, Anthropic gets none, your own tool use stays allowed](/assets/img/posts/mitnc-no-claude-who-gets-what.svg)
*The whole license in three boxes. The middle one is the point. (Chart: loop and stack)*

## It is not open source, and it says so

Here is the cost, stated plainly by the project itself. Criterion 5 of the [Open Source Definition](https://opensource.org/osd) says a license must not discriminate against any person or group of persons. A license built around excluding one company fails that on purpose. MITNC is source-available, GitHub displays it as Other, and the custom identifier is `LicenseRef-MITNC-1.0`.

That label has teeth. The README warns that MITNC is incompatible with GPL and AGPL copyleft code and with OSI-only archives such as Debian main, Fedora, F-Droid, and CRAN. Adopt it for a library and you have quietly cut that library off from a chunk of the ecosystem that made MIT code valuable in the first place. The suggested workaround, a thin MIT adapter around an MITNC core, tells you how real the friction is.

Adoption is real too, with caveats. The independent tracker [MITNC.fyi](https://mitnc.fyi/) verified 18,875 public GitHub repositories using MITNC-1.0 in its December 31 snapshot, across 4,733 owners, with partial coverage. It also counted 1,376 repositories that had already moved back off it. And it is not only hobby repos: Ant Group's inclusionAI team released its RefineICL-2 tabular model under MITNC-1.0 on December 22, checkpoints and all, keeping only a small integration under plain MIT. When a research lab picks your protest license for model weights, the protest has landed.

## Version 1.1 is smarter and harder

On December 24, The Shop published MITNC-1.1, MIT + No Capture. The name change is the tell. Version 1.1 names no company. Instead it excludes any controlled group that trains a general-purpose model on publicly available third-party work and then either restricts public research while its internal model stays unrestricted, or ships a frontier model to invited and vetted users with no public equivalent on fair terms.

I like this version more as an argument. It turns a grudge into a rule, and it comes with an exit ramp: stop the conduct, verifiably, for 30 consecutive days, and the rights come back automatically. There are safe harbors too, for open weights, narrow safety safeguards, export controls, and one non-commercial pre-release window of up to 90 days per model family. Somebody thought hard about the edge cases.

But a rule needs a referee, and 1.1 proudly has none. No blacklist, no registry, nobody maintains a list. Every project owner decides for themselves which labs meet the test, and every downstream user inherits that judgment call. Version 1.0 you can apply with a search box. Version 1.1 you apply with an opinion. For a protest that is fine. For a dependency tree, that ambiguity is exactly what corporate compliance teams are paid to reject.

![MITNC 1.0 names Anthropic with no way back, while 1.1 excludes labs by conduct with a 30-day cure and no registry](/assets/img/posts/mitnc-no-claude-versions.svg)
*Same letters, different theory. NC means No Claude in 1.0 and No Capture in 1.1. (Chart: loop and stack)*

## Should you use it?

If you publish research, datasets, or weights and your goal is to deny one lab your work while keeping it free for everyone else, MITNC-1.0 is the clearest tool anyone has shipped for that job, and the SPDX identifier, npm and PyPI settings, and badge in the README make it a 30-second adoption. Just go in clear-eyed: enforceability against training on public code is untested, the README itself says it is not legal advice, and you can only relicense work you own, with every contributor's consent if you are upgrading versions. Copies already released under plain MIT stay under plain MIT.

If you maintain a library that other people build on, my answer flips. You would be trading Debian, Fedora, GPL compatibility, and every cautious employer's approval process for a statement. Statements matter. So does being installable.

What I keep coming back to is that MITNC exists because Anthropic's sentence was honest. Internal models unrestricted, public models capped, said out loud. Developers answered in the same register: fine, then our work is unrestricted for everyone except you, also said out loud, in a LICENSE file. Whatever a court eventually makes of it, as a piece of communication it is flawless. Anthropic has not, so far, answered in kind.

## Frequently asked questions

**Is MITNC an open source license?**

No. The Open Source Definition bans discrimination against persons or groups, and MITNC excludes Anthropic in version 1.0 and labs meeting its conduct test in version 1.1. The project itself calls both versions source-available, and GitHub shows the license as Other.

**Can I still use Claude Code on MITNC code?**

Yes, for your own non-Anthropic purposes. Section 2(c) of MITNC-1.0 says independent licensees may use the work with their own chosen tools, while granting Anthropic no right to retain, train on, evaluate, or distill from it. Whether a given product's data settings honor that is a separate question worth checking.

**Does MITNC ban commercial use?**

No. NC stands for No Claude in version 1.0 and No Capture in version 1.1, not Creative Commons NonCommercial. Everyone who is not an Excluded Party gets MIT-style rights, including selling copies.

**What changed in MITNC-1.1?**

Version 1.1, published December 24, 2026, drops the company name. It excludes any lab that trains on publicly available work and then restricts public research while keeping its internal model unrestricted, or gates a frontier model to invited users. Rights return after 30 consecutive days of publicly verifiable change.
