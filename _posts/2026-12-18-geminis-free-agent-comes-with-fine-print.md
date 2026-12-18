---
title: "Gemini's Free Agent Comes With Fine Print"
date: 2026-12-18 13:45:00 +0700
categories: [AI Tools, Software]
tags: [gemini, google, ai-agent, gemini-live, google-pay]
description: "Google's Gemini agent is free, proactive, and genuinely useful. It also stops at four countries, three required switches, and a US-only checkout. Here is the fine print."
author: daniel
image:
  path: /assets/img/posts/gemini-agent-lead.svg
  alt: "The Gemini agent working through errands in one thread, starting with a call to a pharmacy. Frame from Google's launch demo"
og_image: /assets/og/geminis-free-agent-comes-with-fine-print.png
faq:
  - q: "Is the Gemini agent really free?"
    a: "Yes, the Agent tab itself costs nothing. Free does not mean unlimited, though. The agent shares Google's compute-based usage limits with Tasks in Gemini, including a ceiling of 15 tasks running at once. Google says your limit refreshes every 5 hours until you hit a weekly cap, but it publishes no free number in tasks or prompts. Paid Google AI plans raise the limits and get more frequent proactive updates."
  - q: "Which countries get the Gemini Agent tab?"
    a: "Four, for now: the US, Canada, Australia, and South Korea, on Android, iOS, web, macOS, and Windows. Google's release notes list English in the US, Canada, and Australia, French in Canada, and Korean in South Korea. More countries are promised early next year, but Google has not named them. Indonesia does not have the Agent tab yet, though Tasks in Gemini and the upgraded Gemini Live do work there."
  - q: "What do I need to turn on before the agent works?"
    a: "You must be 18 or over and signed in with a personal Google Account. Work, school, and supervised accounts are excluded for now. Gemini History must be on, Tasks in Gemini must be on, and Google Workspace must be connected through Personal Intelligence. Skip the Workspace connection and setup stays unfinished, which leaves the agent without the Gmail and Calendar access its morning brief depends on."
  - q: "Can the Gemini agent buy things and call businesses for me?"
    a: "Checkout with Google Pay is US only, and purchases still need your voice or one-tap confirmation. Calling businesses is messier: Google's launch post lists the US, Canada, Australia, and New Zealand, its FAQ lists the US, Canada, and Australia, and its release notes name only the US. South Korea gets the Agent tab but appears in no calling list. Until Google's pages agree, treat the US as certain and everywhere else as check-first."
---

Google's new Gemini agent is the most convincing version of the assistant pitch I have seen from any of the big labs. One ongoing conversation that remembers where you left off. Errands running in the background while you keep chatting. A morning brief that surfaces the one email that actually matters, then offers to draft the reply and fix your calendar. All of it free.

Here is the part the headline skips. Free buys you a demo with a map attached. The Agent tab works in four countries. Three separate switches have to be on before it does anything useful. The money features stop at the US border. And on the question of where Gemini is allowed to phone a business on your behalf, Google's own pages currently give three different answers.

I do not say that to bury the thing. I say it because the gap between "free agent for everyone" and what you can actually switch on today is exactly where readers get burned. So let me audit the fine print properly.

## What the agent actually is

The [new Gemini agent](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/), announced December 14, lives in a dedicated Agent tab inside the Gemini app. Instead of a fresh chat per topic, you get one continuous thread synced across your devices. Quick questions, ongoing plans, and background errands all sit in the same conversation. Ask when a museum opens, hand off the tickets, move on.

The proactive part is the real change. Each morning the agent pulls your Gmail and Calendar into a rundown of priorities, clashes, and key updates. During the day it watches for things worth interrupting you over: an unpaid invoice creeping toward a late fee, a double-booking, a flight delay. Google's help pages put a number on one piece of that watching. Commitment tracking covers up to 5 confirmed commitments at a time, like flights and deliveries, and stops once each one completes or cancels.

When you hand off work, Gemini runs it in the background and shows live progress in an Activity view. The animated Gemini icon morphs to show which app it is touching, Gmail, Calendar, Shopping. Background web work runs in hardware-isolated virtual machines on Google Cloud's Agent Compute Engine, which is a sensible design. Your agent browsing the web should not be browsing it from your browser session.

Approvals are where I want to be careful, because this is the part that decides whether an agent is a tool or a liability. Before Gemini sends an email, updates a calendar event, or interacts with a website for you, it asks. You pick Don't allow, Allow once, or Always allow. Purchases need a voice or one-tap confirmation. Signing in through Google Password Manager needs your confirmation each time. That is the right default shape.

One detail deserves a warning label. Choose Always allow and it applies to your ordinary task threads too, not just the agent chat. It is revocable in settings, and Google says so. But a permission granted in one context quietly covering another is the kind of thing people forget they agreed to. Check your browser and app permissions after your first week, not after your first surprise.

![The morning brief in Google's demo: one decision surfaced, follow-ups offered, nothing sent without a yes. Frame from Google's launch demo](/assets/img/posts/gemini-agent-morning-brief.svg){: width="350" }
*The morning brief in Google's demo: one decision surfaced, follow-ups offered, nothing sent without a yes. Frame from Google's launch demo.*

## The four-country problem

The Agent tab is live in the US, Canada, Australia, and South Korea, across Android, iOS, web, macOS, and Windows. Google's [release notes](https://gemini.google/gp/release-notes/) add the language fine print: English in the US, Canada, and Australia, French in Canada, Korean in South Korea. More countries come "early next year," unnamed. Rollout is gradual even inside the four, so the tab may not appear for you on day one.

Eligibility narrows it further. You need to be 18 or over on a personal Google Account. Work, school, and supervised accounts are out, at least for now. That excludes a large share of the people who would most want an agent that reads their work inbox, which is an irony Google will presumably fix later. For now the agent is a consumer product wearing a productivity costume.

Then come the three switches. History must be on. Tasks in Gemini must be on. And Google Workspace must be connected through Personal Intelligence, because the morning brief has nothing to brief you about without Gmail and Calendar. None of this is unreasonable on its own. Together they mean "free agent" really means "free agent, once you have opted into the full Google data stack." Readers who keep History off on principle should know the agent is not for them, at least not yet.

| Feature | Where it works |
|---|---|
| Agent tab | US, Canada, Australia, South Korea |
| Google Pay checkout | US only |
| Calling businesses | Disputed. Blog: US, CA, AU, NZ. FAQ: US, CA, AU. Release notes: US only |
| Upgraded Gemini Live | 70+ languages. Not EEA, UK, Switzerland, Nigeria |
| Tasks in Gemini | 190+ countries. Not EEA, UK, Switzerland, Nigeria |

Two rows in that table deserve a second look. New Zealand is named for business calling but has no Agent tab, which suggests calling there rides on Tasks rather than the new thread. Google does not explain the overlap. And South Korea gets the tab while appearing in no calling list at all. A Seoul user gets the proactive thread, the morning brief, the background research. The phone-an-errand trick, apparently not.

## Free is a compute budget, not a promise

The agent shares usage limits with Tasks in Gemini, and those limits are compute-based. Google weighs prompt complexity, the model and features involved, and chat length. The one hard number Google publishes is a concurrency ceiling: up to 15 tasks running at once. Read that correctly. Fifteen is how many errands can run in parallel, not a daily allowance. Fill all 15 slots and new work has nowhere to run until one finishes.

For the free tier itself, Google publishes no number at all. Its limits page says your allowance refreshes every 5 hours until you reach a weekly cap. How big the weekly cap is, in tasks or hours or prompts, Google does not say. I have seen secondary coverage invent daily quotas for this. There are none on the record. The honest sentence is the boring one: free is generous enough to demo, capped in ways Google will not quantify, and paid plans raise both the limits and how often proactive updates check in.

That vagueness is my main complaint about the launch, more than the country list. A four-country rollout is normal for a feature that phones businesses and touches payments. An unquantified free tier for a product whose entire pitch is "hand off your errands" is a pricing page with the price torn off. You find the ceiling by hitting it, mid-errand.

The model story has a smaller version of the same problem. The launch post never names the model behind the Agent tab. Google's [help page](https://support.google.com/gemini/answer/19051148) does: the thread automatically uses Gemini 4 Hydrogen and adjusts its reasoning depth to your request, with no model picker. That is fine design. Hiding the name in the announcement and putting it in the help docs is just odd. If Hydrogen is good enough to run the agent, it is good enough to say so on stage.

## Where Google disagrees with itself

Business calling is the feature I most want and the one I trust least right now, because Google cannot currently tell a straight story about where it works.

The launch post's footnote says calling capabilities are available in the US, Canada, Australia, and New Zealand. Google's agent FAQ says the agent can call local businesses in the US, Canada, and Australia. The December 14 release notes say only that in the US, Gemini can call local businesses and check out with Google Pay. Three Google pages, three lists, published the same week.

My read: the US is certain. Canada and Australia are probably arriving in stages, with the release notes describing what is switched on today and the footnote describing the intended map. New Zealand is a footnote in search of a product. If you are in Toronto or Sydney, expect the tab first and the phone calls when they show up. Check before you promise anyone that Gemini will ring the repair shop.

Google Pay is cleaner. Every Google source agrees checkout is US only. The agent can watch for price drops and stage a purchase, but the actual Google Pay checkout stops at the border, and Universal Commerce Protocol checkout on eligible products is still "soon," not live. Nothing gets bought without your confirmation either way. That part of the design I like. An agent that can spend money should be an agent that asks.

![Chart of the Gemini agent's fine print: four countries, 18+ personal accounts, three required switches, 15 concurrent tasks, US-only Google Pay, and disputed calling coverage](/assets/img/posts/gemini-agent-fine-print.svg)
*Google's own pages disagree on business calling: the launch post lists the US, Canada, Australia and New Zealand, the FAQ drops New Zealand, and the release notes name only the US.*

## The part that works almost everywhere

Here is the twist that keeps this from being a hatchet job. The Agent tab is the narrow launch. The other half of December 14 is broad.

The upgraded Gemini Live, powered by a new Gemini 4 Live model, rolled out free on Android and iOS in 70+ languages and dialects. It can take several errands in one breath, work in parallel across Gmail, Calendar, Drive, Docs, and Sheets, turn a camera view into a Doc or Sheet, and keep working after you hang up. Google's blog calls that global. Its release notes are more precise: everywhere Gemini Live is available except the EEA, UK, Switzerland, and Nigeria. Tasks in Gemini carry the same four exclusions across 190+ countries.

That matters for readers outside the four Agent countries, including Indonesia. You do not get the proactive thread yet. You do get free background tasks and a Live mode that finally does things instead of just talking about them. If you read my colleague's piece on [Siri learning to act inside apps](/posts/siri-ai-can-finally-act-inside-your-apps/) or our look at [ChatGPT driving a Mac](/posts/chatgpt-can-now-drive-your-mac/), you will recognize the pattern. Every assistant is converging on the same job description this month. Google's edge is that the apps, the identity, and the payment rail already live in one house.

Google is also iterating in public, fast. On December 17, three days after launch, it shipped an "Open agent on start" toggle under Preferences, so the app can open straight into your agent thread instead of the regular interface. VP Josh Woodward said users asked for it and Google delivered in under 24 hours. Optional, off by default, exactly how a default-experience change should ship. It is a small setting. It also tells you Google thinks the thread, not the chat box, is the future front door.

## My verdict

Use it, if you are in the four countries and comfortable with the three switches. The morning brief alone is worth the setup, and the approval model is the most grown-up I have seen in a consumer agent. Just go in with the map, not the headline. Free means an unquantified compute budget with a 15-task concurrency ceiling. Buying things means America. Phoning businesses means check your country against three Google pages and believe the most conservative one.

Everyone else: turn on the new Live and Tasks now, and wait for the tab early next year. The agent is coming to you. The fine print, unfortunately, will be coming with it.

## Frequently asked questions

**Is the Gemini agent really free?**

Yes, the Agent tab itself costs nothing. Free does not mean unlimited, though. The agent shares Google's compute-based usage limits with Tasks in Gemini, including a ceiling of 15 tasks running at once. Google says your limit refreshes every 5 hours until you hit a weekly cap, but it publishes no free number in tasks or prompts. Paid Google AI plans raise the limits and get more frequent proactive updates.

**Which countries get the Gemini Agent tab?**

Four, for now: the US, Canada, Australia, and South Korea, on Android, iOS, web, macOS, and Windows. Google's release notes list English in the US, Canada, and Australia, French in Canada, and Korean in South Korea. More countries are promised early next year, but Google has not named them. Indonesia does not have the Agent tab yet, though Tasks in Gemini and the upgraded Gemini Live do work there.

**What do I need to turn on before the agent works?**

You must be 18 or over and signed in with a personal Google Account. Work, school, and supervised accounts are excluded for now. Gemini History must be on, Tasks in Gemini must be on, and Google Workspace must be connected through Personal Intelligence. Skip the Workspace connection and setup stays unfinished, which leaves the agent without the Gmail and Calendar access its morning brief depends on.

**Can the Gemini agent buy things and call businesses for me?**

Checkout with Google Pay is US only, and purchases still need your voice or one-tap confirmation. Calling businesses is messier: Google's launch post lists the US, Canada, Australia, and New Zealand, its FAQ lists the US, Canada, and Australia, and its release notes name only the US. South Korea gets the Agent tab but appears in no calling list. Until Google's pages agree, treat the US as certain and everywhere else as check-first.
