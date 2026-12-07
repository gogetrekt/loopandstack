---
title: "Google Antigravity Hit 5 Million Users"
date: 2026-12-07 19:15:00 +0700
categories: [AI Tools]
tags: [google-antigravity, gemini, gemini-4-neon, ai-coding, swarm, remote-agents]
description: "Google says Antigravity hit 5 million weekly users and reset everyone's Gemini quota. The number is a claim, but the remote-agent upgrade behind it is real, and it changes what the tool is."
author: daniel
image:
  path: /assets/img/posts/antigravity-night-coding-lead.svg
  alt: "A developer coding late at night, laptop and monitor glowing in a dark room (Photo: Powercode Group)"
og_image: /assets/og/google-antigravity-hit-5-million-users.png
faq:
  - q: "What is the Antigravity quota reset?"
    a: "Google reset every user's Gemini usage allowance in Antigravity on December 5, 2026, to mark 5 million weekly users. It refills your allowance. Google announced no new cap with it, and it does not touch Claude or GPT allowances."
  - q: "What are Antigravity remote agents?"
    a: "Agents that run in a cloud sandbox instead of on your computer. After the December update they can run /swarm teams, use a terminal, work with Git, and run scheduled tasks, even when your laptop is closed."
  - q: "Who gets the remote agent upgrade?"
    a: "It is rolling out gradually to personal Google AI Pro and Ultra accounts. Free, Workspace, and business accounts do not get it yet, and CLI users need version 1.4.12 or newer."
  - q: "Is 5 million weekly users an official number?"
    a: "It comes from a post by Varun Mohan, who leads Antigravity, on X on December 5. Google has not published it on its blog or an earnings call, and has not said how it counts an active user."
---

Google says Antigravity just passed 5 million weekly users, and to celebrate it reset everyone's Gemini quota. That is the headline, and it is also the least interesting part of the weekend. The number arrived in a post on X from Varun Mohan, who leads Antigravity at Google DeepMind, not in a blog post or an earnings call, and Google has not said what counts as an active user. I am not going to pretend a round number from a social post is an audited fact.

The part worth your attention is what shipped alongside it. Remote agents in Antigravity can now do almost everything local agents can, including working while your laptop is closed. That changes what the tool is. A weekly user count is a press release. An agent that keeps coding after you shut the lid is a different product.

## Five million, with an asterisk

The growth arc is real even if the counting is fuzzy. Alphabet's earnings calls put Antigravity past 1.5 million weekly users in February, then past 2.4 million in July. Five million in December would be more than double the July figure in under five months. A day before Mohan's post, CEO Sundar Pichai said daily active users were up more than 60 percent, paid Google AI Ultra subscriptions had more than doubled since the Gemini 4 family launched in October, and Gemini app usage was at an all-time high.

Read that paragraph again and notice what is missing. Nobody at Google has defined a weekly active user for this tool, and the December figure comes from the product lead's personal account, not from a filing. The February and July numbers were stated by the CEO on earnings calls. The December number was stated by the person whose job is to grow the product, on a platform built for announcements. That does not make it false. It makes it a claim, and claims from interested parties deserve a footnote in your head until something independent backs them.

The quota reset is easier to check. Google reset the Gemini allowance for everyone on December 5. It is a refill, not a raise. Google announced no new cap or faster refresh with it, and it does not touch the Claude or GPT allowances inside Antigravity. If your quota was spent, you can work again.

## Remote agents just became the real product

Until this weekend, Antigravity's remote agents were the weaker sibling. They ran in a Google cloud sandbox instead of on your machine, which sounded great, but they could do far less than a local agent. Google says it has now closed that gap, and the list is long enough to take seriously.

The headline feature is /swarm, which spins up a coordinated team of parallel cloud agents on a shared board to split coding, testing, and verification across isolated workers. Each worker gets its own workspace, so edits never collide, and verifier agents run the tests and challenge the diffs. Google says it refined the design during five weeks of internal testing on multi-package migrations and cross-subsystem bug hunts. You watch it all in a Swarm UI with a live message board, an agent roster, and a trajectory graph, so you can inspect or steer any agent mid-run instead of staring at a black box.

![A /swarm session in Antigravity, with coordinator, stats, dedupe, and verifier agents working a Go task on a shared board](/assets/img/posts/antigravity-swarm-board.svg){: width="350" }
*A /swarm session: separate workers write the code, a verifier runs the tests, and the board shows the whole conversation (Screenshot: Ashutosh AI)*

The rest of the upgrade fills in the gaps that made remote sessions feel crippled. There is now an interactive terminal inside the running sandbox, so you can run commands, inspect files, and check dev servers alongside the agent. Git integration covers file-by-file diffs, staging, commit messages, and pushing straight to GitHub without leaving Antigravity. Repo-scoped setup scripts install runtimes and dependencies every time a new cloud environment boots, your own skill folders follow you into every cloud session, and a built-in browser lets agents click through a web app and visually verify UI changes.

Two additions matter more than they sound. More than 80 plugins arrived, including Firebase, Flutter, Vercel, Supabase, and Stripe, which means the agent can pull real context from the services your code actually talks to. And a bring-your-own-credentials mechanism stores API keys as network secrets outside the sandbox, injected by a proxy only on requests to hosts you allow. That is the kind of boring security detail that decides whether a team can use the feature at all.

Then there are scheduled automations: recurring cloud tasks that run hourly, daily, or weekly in the background, even when your laptop is closed. That is the sentence that reframes the whole release. Antigravity stops being an editor you sit in front of and starts being a junior team that keeps working after you leave.

## The Orchestrator piece, a week earlier

The remote agent upgrade lands on top of a quieter change Google described in a [November 30 interview with Mohan](https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/). Antigravity now runs three Gemini 4 models with distinct jobs: Neon is the everyday workhorse across broad codebases, Carbon handles the heaviest reasoning and verification, and Hydrogen is the fast executor with four adjustable thinking levels.

Most tools put a static router in front of your prompt, guess the difficulty on turn one, and lock the whole session into one model. Antigravity's Orchestrator instead switches between Carbon and Hydrogen inside a single task. Carbon maps the architecture and builds the plan, hands off to Hydrogen to write code and run tests, and steps back in if Hydrogen hits friction. Google says that on Terminal-Bench 4.0, Orchestrator reaches near-Carbon success rates while finishing tasks 19 percent faster and using 24 percent less quota. Those are Google's own benchmark numbers, so take them as a claim about Google's test, not a law of nature. Still, the design is the right one. Complexity shifts mid-task as new dependencies surface, and a router that cannot change its mind is a router that will be wrong by turn five.

The same interview says more than 100,000 Google employees now build with Antigravity every day across production repositories. That is the part I believe most. The five weeks of internal migration testing, the insistence on a visible Swarm UI, the verifier agents, all of it reads like features built by people who had to live with the tool on real codebases.

## The catch

None of this lands for everyone at once. The remote agent upgrade is rolling out gradually to personal Google AI Pro and Ultra accounts. Free accounts, Workspace accounts, and business accounts do not get it yet, and Google has not said when they will. CLI users need version 1.4.12 or newer, and start a remote session with `agy update` followed by `agy --remote-agent`.

There is also a limit the marketing skips. Remote sessions default to a permission preset that lets the agent run commands without asking first, and even with verifier agents in the loop, human review is still needed before anything merges. A swarm that writes code while you sleep is only useful if you trust the review step when you wake up, and the verifier is still an agent checking another agent's work.

Google also shipped a winter theme this week, with snow you can hide by hovering over the top-right corner. I mention it only because it is the most honest feature in the release: it does exactly what it says, and you can turn it off.

![Antigravity's home screen with the winter theme, showing the Gemini 4 Neon model selector](/assets/img/posts/antigravity-winter-theme.svg){: width="350" }
*The new home screen, winter theme included. The model selector now reads Gemini 4 Neon (Screenshot: 9to5Google)*

One habit is worth building before you lean on any of this. Metering is where AI coding tools quietly bite. GitHub just flipped Copilot code review billing so reviews your org never assigned a payer to now bill the organization, and the same discipline applies here: check your allowance before you dispatch a swarm. In Antigravity that means the Models page in settings, or typing `/usage` on the command line. Our piece on [Copilot code review billing](/posts/copilot-code-review-is-changing-who-pays/) walks through how fast metered AI work adds up when nobody is watching the meter.

## Who should care

If you pay for Pro or Ultra, I would try one remote agent on a contained refactor this week, something with a test suite you trust, and see what comes back. If you are on the free plan, enjoy the quota reset and do not expect the new toys yet. If you run a team, scheduled automations are the feature to watch, because a nightly dependency sweep or a weekly test pass that runs itself is the first version of this idea that saves real hours instead of just demos well.

As for the 5 million, I will believe it when Google puts it in an earnings call with a definition attached. Until then it is a milestone post, not a measurement. The remote agents are the measurement. They are in the product, they work while your laptop is closed, and that is a change you can test yourself this afternoon.

## Frequently asked questions

**What is the Antigravity quota reset?**
Google reset every user's Gemini usage allowance in Antigravity on December 5, 2026, to mark 5 million weekly users. It refills your allowance. Google announced no new cap with it, and it does not touch Claude or GPT allowances.

**What are Antigravity remote agents?**
Agents that run in a cloud sandbox instead of on your computer. After the December update they can run /swarm teams, use a terminal, work with Git, and run scheduled tasks, even when your laptop is closed.

**Who gets the remote agent upgrade?**
It is rolling out gradually to personal Google AI Pro and Ultra accounts. Free, Workspace, and business accounts do not get it yet, and CLI users need version 1.4.12 or newer.

**Is 5 million weekly users an official number?**
It comes from a post by Varun Mohan, who leads Antigravity, on X on December 5. Google has not published it on its blog or an earnings call, and has not said how it counts an active user.
