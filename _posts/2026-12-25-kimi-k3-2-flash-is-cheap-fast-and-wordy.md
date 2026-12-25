---
title: "Kimi K3.2 Flash Is Cheap, Fast and Wordy"
date: 2026-12-25 14:28:09 +0700
categories: [AI Tools]
tags:
  - kimi
  - moonshot-ai
  - ai-models
  - api-pricing
  - open-weights
description: "Moonshot's first Flash model ties K3.1 Pro on an independent index at a fraction of the token price, then burns 3.4x the output tokens. The math still works, mostly."
author: daniel
image:
  path: /assets/img/posts/kimi-k32-flash-pricing-lead.svg
  alt: "Moonshot's Kimi K3.2 Flash pricing table: $0.30 input, $1.20 output and $0.006 cached input per million tokens (Image: Moonshot AI)"
og_image: /assets/og/kimi-k3-2-flash-is-cheap-fast-and-wordy.png
faq:
  - q: "How much does Kimi K3.2 Flash cost?"
    a: "Moonshot lists $0.30 per million input tokens and $1.20 per million output tokens, with cached input at $0.006 per million. Cache writes cost $0.30 per million for a 5-minute cache and $0.60 for a 1-hour cache. Those are the planned API rates. The API itself is not open yet, so treat the numbers as a rate card until you can actually call it."
  - q: "Can I use Kimi K3.2 Flash through the API today?"
    a: "No. As of 25 December, Flash is live in Kimi.ai, the Kimi mobile apps, Kimi Work and Kimi Code, where you pick it with the /model command. Moonshot says API access and open model weights arrive in the coming weeks, with no exact date and no licence announced yet."
  - q: "Is K3.2 Flash as smart as K3.1 Pro?"
    a: "On Artificial Analysis's Intelligence Index v5.1 both score 43, and Moonshot's own table has Flash ahead of DeepSeek V4.1 Flash on most rows. Moonshot still says K3.1 Pro is stronger on demanding tasks and that a gap remains to frontier models, so the tie flatters Flash a little."
  - q: "Why do people call K3.2 Flash wordy?"
    a: "Artificial Analysis measured about 277,000 output tokens per Intelligence Index task, roughly 3.4 times K3.1 Pro's 81,200. Moonshot admits the model over-explains and overthinks at Max reasoning effort, and recommends Low or High for everyday use."
---

Moonshot has spent a year selling one idea: a huge open model that punches at frontier weight. [Kimi K3.2 Flash](https://www.kimi.ai/blog/kimi-k3-2-flash), announced on 22 December, is the opposite pitch. It is Moonshot's first Flash model, smaller, built for speed and cost, and priced like it wants to be left running all day. My verdict up front: the price is real enough to matter, the intelligence is better than a budget model has any right to be, and the catch is that this thing talks. A lot. Whether that catch eats the discount depends entirely on how you run it.

## The rate card is the headline

Flash carries a 1M-token context window with native image and video input, text out. Planned API pricing is $0.30 per million input tokens and $1.20 per million output tokens. Cached input is $0.006 per million, which Moonshot points out is 98% below uncached input, and cache writes run $0.30 per million for a 5-minute cache or $0.60 for an hour.

Put that next to its big sibling. K3.1 Pro lists at $2.00 input and $10.00 output on the Kimi API Platform, with cache hits at $0.20. So Flash is 85% cheaper on input, 88% cheaper on output, and its cached input is about 97% below Pro's cache hit price. A full 1M-token context read costs thirty cents fresh and well under a cent cached. I keep checking that cached number because it looks like a typo. It is not, at least on the published table.

One honest caveat before anyone budgets around this: you cannot buy it yet. As of today Flash is live in Kimi.ai, the mobile apps for iOS, Android and HarmonyOS, Kimi Work on Windows and macOS, and Kimi Code, where you select it with the `/model` command. Moonshot says API access and open weights arrive "in the coming weeks." No date, no licence, no parameter count. The platform page I checked this afternoon still lists K3.1 Pro, its Highspeed variant and K3, and no Flash. So everything below is rate-card math, not a bill I have paid.

## It ties the flagship, then out-talks it 3.4 to 1

Here is the part that made Hacker News sit up. [Artificial Analysis](https://the-decoder.com/moonshots-kimi-k3-2-flash-matches-pro-in-benchmarks-but-burns-through-far-more-tokens/) scores Flash at 43 on its Intelligence Index v5.1, level with K3.1 Pro and MiniMax M4, five points ahead of DeepSeek V4.1 Flash 1214 at 38. On AA-Briefcase, its multistep office and research test, Flash reached 1,747 Elo, a hair under GPT-6.3 Astra's 1,750. Moonshot's own 33-row table, run at Max reasoning effort with temperature 1.0 and top-p 0.95, has Flash beating DeepSeek's Flash on most rows, including APEX-Agents at 76.2 and a GDP.pdf score of 49.0, while Claude Opus 5.5 still takes the hard end of the table. Moonshot is candid about that: Pro remains stronger on demanding tasks, and a gap to frontier models remains. When a vendor volunteers that sentence, I tend to believe the rest of the page a bit more.

![Moonshot's benchmark table for Kimi K3.2 Flash against DeepSeek V4.1 Flash, MiniMax M4, GPT 6.2 Sol and Claude Opus 5.5](/assets/img/posts/kimi-k32-flash-benchmarks.svg)
*The top half of Moonshot's table. Blue is a Flash win, grey is somebody else's. The coding rows are closer than the price gap suggests. (Image: Moonshot AI)*

Then the verbosity number lands. Artificial Analysis measured roughly 277,000 output tokens per Intelligence Index task for Flash, against 81,200 for K3.1 Pro. That is 3.4 times as much output, among the highest averages on the index. Moonshot's own limitations section basically confesses to it in advance: Flash over-explains ("sometimes you ask for a sentence and get an essay"), overthinks at Max reasoning effort, and occasionally wanders into files outside a task's scope.

So does the wordiness kill the deal? Run the output math. 277,000 tokens at $1.20 per million is about $0.33 per task. Pro's 81,200 tokens at $10 per million is about $0.81. Flash still lands roughly 59% cheaper on output cost for the same index score, just nowhere near the 88% the rate card advertises. The discount survives. It just arrives smaller than the brochure.

![Bar chart comparing output tokens per task and output cost per task for Kimi K3.2 Flash and K3.1 Pro](/assets/img/posts/kimi-k32-flash-token-cost.svg)
*Output tokens per task from Artificial Analysis, priced at each model's list output rate. Input and cache costs are not in this chart.*

Two things soften the catch further. First, that 277k figure comes from Max reasoning effort, the setting Moonshot itself tells you not to use for everyday work; it recommends Low or High, reserving Max for the hardest tasks. Run Flash at High and both the token count and, presumably, some of the score come down. Second, in agentic setups most tokens are input, not output. A coding agent re-reads the same repo context on every step, and that is exactly where a $0.006 cached input price does quiet, enormous work. Output verbosity is the visible flaw. Cache pricing is the actual weapon.

## What I would actually use it for

Moonshot's suggested split is sensible, and for once it is not just marketing. Let K3.1 Pro orchestrate: decompose the task, plan, review. Let a pile of Flash instances execute in parallel: explore the codebase, implement the boring changes, run the tests. That pattern is where cheap-and-fast beats smart-and-slow, because exploration is mostly reading, and reading is mostly cached input.

The other fits are the unglamorous high-volume ones: document processing, extraction, classification, browser automation across hundreds of sequential steps, literature review, pulling numbers out of filings. Video input at this price also opens a door I did not expect from a budget tier. Moonshot says its own marketing team is using Flash to analyse footage and plan storyboards. A model that can watch the video and costs thirty cents per million tokens of context is a genuinely new tool for that kind of pipeline, not just a cheaper chatbot.

Where I would not use it, at least not unsupervised, is anything where scope discipline matters. A subagent that "may occasionally explore files or directories outside the scope of a task" needs a sandbox, directory permissions and approval controls, which Moonshot also recommends. Prompting it to behave is not a control. We covered in December how far [K3.1 Pro's open weights already push capability into anyone's hands](/posts/kimi-k3-1-pro-matches-claude-in-cyber-tests/); a cheap, fast, slightly feral sibling raises the same governance question at the workflow level rather than the model level.

There is one more detail worth noting for the self-hosting crowd. Moonshot says Flash has been adapted and optimised for Huawei Ascend 950DT and T-Head Zhenwu M890 chips, claiming full compute use with no quality loss. Read that as a supply-chain signal: this model is meant to run on Chinese silicon at scale, which is how you sustain prices like these. When the weights land, the licence terms will tell us how open "open" really is this time.

## The honest summary

Flash is not a frontier model and Moonshot does not claim otherwise. It is a 43-on-the-index model with a 1M context, video input, and a cached-input price that makes always-on agents look financially plausible instead of like a bonfire. The wordiness is real, measured, and admitted, and it trims an 88% output discount to about 59% at Max effort. I can live with that trade, especially with the reasoning dial turned down where Moonshot tells you to turn it.

What I cannot do yet is verify any of it against a real API bill, because there is no API. If the weights and the endpoint arrive in the coming weeks at these prices, this becomes the model I would default to for the scut work and save Pro for the thinking. If the launch slips or the rate card quietly changes, then Flash is a very promising press release. We will know soon enough.

## Frequently asked questions

**How much does Kimi K3.2 Flash cost?**

Moonshot lists $0.30 per million input tokens and $1.20 per million output tokens, with cached input at $0.006 per million. Cache writes cost $0.30 per million for a 5-minute cache and $0.60 for a 1-hour cache. Those are the planned API rates. The API itself is not open yet, so treat the numbers as a rate card until you can actually call it.

**Can I use Kimi K3.2 Flash through the API today?**

No. As of 25 December, Flash is live in Kimi.ai, the Kimi mobile apps, Kimi Work and Kimi Code, where you pick it with the /model command. Moonshot says API access and open model weights arrive in the coming weeks, with no exact date and no licence announced yet.

**Is K3.2 Flash as smart as K3.1 Pro?**

On Artificial Analysis's Intelligence Index v5.1 both score 43, and Moonshot's own table has Flash ahead of DeepSeek V4.1 Flash on most rows. Moonshot still says K3.1 Pro is stronger on demanding tasks and that a gap remains to frontier models, so the tie flatters Flash a little.

**Why do people call K3.2 Flash wordy?**

Artificial Analysis measured about 277,000 output tokens per Intelligence Index task, roughly 3.4 times K3.1 Pro's 81,200. Moonshot admits the model over-explains and overthinks at Max reasoning effort, and recommends Low or High for everyday use.
