---
title: "Google's Coding Agents Now Work With Your Laptop Off"
date: 2026-12-22 13:47:57 +0700
categories: [Dev Tools]
tags:
  - google-antigravity
  - remote-agents
  - gemini
  - ai-coding
  - jules
description: "Antigravity Remote Agents opened to Free, Plus, and Pro trial users on December 20. The cloud sessions are real, but a weekly quota and a Turbo default decide how far free gets you."
author: priya
image:
  path: /assets/img/posts/antigravity-remote-agents-free-lead.svg
  alt: "The Antigravity runtime switcher showing This Computer and Remote, which runs in a cloud environment (Screenshot: Google Antigravity documentation)"
og_image: /assets/og/googles-coding-agents-now-work-with-your-laptop-off.png
faq:
  - q: "Are Antigravity Remote Agents free now?"
    a: "Yes. On December 20, 2026, Google opened Remote Agents to Free, Google AI Plus, and Pro trial users, after they had been limited to paid Pro and Ultra. Google's documentation now lists them on every personal plan: Free, Plus, Pro, and Ultra. Work accounts are separate, and Gemini Enterprise does not get them."
  - q: "What do free users actually get?"
    a: "A cloud session that keeps working with your laptop shut, the Gemini Helium and Gemini Hydrogen models, and a quota that refreshes weekly. Google does not publish the quota size, and there is no credit top-up on Free or Plus. Scheduled cloud automations still need Pro or Ultra."
  - q: "Is Google AI Plus worth it for Antigravity?"
    a: "Not for Remote Agents. Plus costs $4.99 a month and, inside Antigravity, it sits on the same weekly quota rhythm and the same Helium and Hydrogen models as the free plan. The step that changes your limits is Pro at $19.99 a month, with quota refreshing every five hours."
  - q: "What happens to Jules?"
    a: "Google shuts Jules down on December 31, 2026. It has been read-only since November 11. Your code, branches, and pull requests live in GitHub and stay there, but settings, environment variables, scheduled tasks, and session history live only in Jules, so export them before the deadline."
---

Close your laptop in the middle of a coding task and, until this weekend, Google's cloud agent was a paid perk. Not anymore. On December 20, Varun Mohan, who leads Antigravity at Google DeepMind, announced that Remote Agents had rolled out to all Free, Plus, and Pro trial users. Before that, they were paid Pro and Ultra only.

I like this move, with one big asterisk I will get to. The sessions run in an isolated, Google-managed cloud environment, so the work continues when you close the browser, put the laptop to sleep, or switch to your phone. That is the part of Antigravity I argued [was becoming the real product](/posts/google-antigravity-hit-5-million-users/) two weeks ago, and now it costs nothing to try. What decides whether free is enough is not the feature list. It is the quota clock, and one permission default most people will never look at.

![How Antigravity Remote Agents work: laptop off, agent in Google's cloud, control from your phone, with the free weekly quota and Turbo warning](/assets/img/posts/antigravity-remote-agents-flow.svg)
*The whole pitch in one picture. The two boxes at the bottom are where free users need to pay attention.*

## Starting one takes about a minute

You do not need to install anything. Open antigravity.google.com in any desktop or mobile browser, sign in with a personal Google account, and either type a prompt for a quick session or create a project. A project is where this gets useful: attach GitHub repositories through OAuth, Google Drive files, or uploads, and the agent clones and mounts them in the cloud workspace.

![The Create Project dialog in Antigravity with the Remote tab selected](/assets/img/posts/antigravity-remote-create-project.svg)
*Creating a remote project. Add Resource attaches a GitHub repo, Drive files, or uploads (Screenshot: Google Antigravity documentation).*

The same session is reachable from the Antigravity app (version 2.28.3 or later for personal accounts), the CLI, and the new Antigravity mobile app on Android and iOS. In the app you flip the runtime selector in the message box from This Computer to Remote, which is exactly the switch in the lead image above.

A few limits worth knowing before you attach your whole life to it. Uploads cap at 8 MiB per file, 50 files and 100 MiB per project, and 2 GiB across your account. All private repositories in one project must belong to the same GitHub user or organization, so multi-client work means separate projects. And each new conversation starts in a fresh environment, which is why Google pushes setup scripts: an `.agents/environment.json` file in your repo can declare the install command and any dev servers to start, or you run `/env-setup` and let the agent work it out and save it.

Inside the session you get the grown-up tools, not a chat window with ambitions. There is a Review pane for diffs, staging, commits, and pushes, an interactive terminal in the cloud environment, live previews of web apps the agent starts, and a built-in browser the agent uses to click through your app and check its own work. Your repo's `AGENTS.md` or `GEMINI.md` rules and any `.agents/skills` load automatically, so the cloud agent follows the same house rules as your local one.

## The quota is the product now

Here is the table Google does not put on one page. I compiled it from the [Remote Agents documentation](https://antigravity.google/docs/remote-agents/) and Google's plan pages, checked today.

| Plan | Price (US) | Quota refresh | Models | Scheduled automations |
| --- | --- | --- | --- | --- |
| Free | $0 | Weekly | Gemini Helium, Hydrogen | No |
| Google AI Plus | $4.99/month | Weekly | Gemini Helium, Hydrogen | No |
| Google AI Pro | $19.99/month | Every 5 hours, weekly ceiling | Adds Neon, Carbon, Orchestrator, Claude models on paid plans | Yes |
| Google AI Ultra | $99.99 or $199.99/month | Every 5 hours, highest ceiling | Everything, full partner access | Yes |

Read the first two rows again. Plus buys you nothing inside Antigravity. Same weekly rhythm, same two models, same missing automations. If you pay for Plus for storage or the Gemini app, fine. Paying for it to code is lighting $4.99 on fire, and I say that as someone who generally likes Google's bundle pricing.

The weekly clock is the real constraint. A Pro user's quota refills every five hours until a weekly ceiling, so a burned morning costs an afternoon. A free user who lets a `/swarm` team chew through the week on Monday is done until the reset, with no credit top-up to bail out. Google does not publish quota sizes for any tier, and usage tracks the amount of work the agent does, not the number of prompts, so nobody can tell you exactly how many tasks free covers. Google says Gemini Helium uses up to 30 percent less quota per task than Hydrogen, which makes Helium the sensible default for routine work and Hydrogen the one you spend on purpose.

My read: free is a genuine trial of the cloud workflow and enough for weekend projects and the occasional delegated fix. It is not a daily driver, and Google has priced the gap honestly. The jump that matters is Pro, because five-hour refills change how you plan your day, not just how much you get.

## Change one setting before you walk away

Remote Agents have their own permission settings, separate from your local machine, and the default is **Always proceed (Turbo)**. In Google's words, it runs commands inside the isolated cloud environment without asking for approval. The sandbox limits the blast radius, which is the defense. The problem is everything you attached to the sandbox: your repo, your Drive files, and any credentials you stored.

![Antigravity Permissions settings showing This computer on Request Review and Remote on Turbo](/assets/img/posts/antigravity-remote-permissions-turbo.svg)
*The default split: your machine asks, the cloud does not (Screenshot: Google Antigravity documentation).*

There is a **Request Review** preset that asks before sensitive operations, and you can set it globally under Settings, then Permissions, or per conversation. The middle-ground Auto preset is not available for remote sessions yet, so for now it is ask or do not ask. My advice is boring and firm: set Request Review as your global remote default, and only flip a specific throwaway project to Turbo. An agent that can push to your repo while you are asleep deserves at least a knock on the door.

Credentials deserve the same care. Antigravity offers network secrets, which never enter the environment and get injected by a proxy only on requests to hosts you allow, and plain environment variables, which any code in the session can read. Use network secrets for API keys whenever you can. It is the single best security decision in the whole feature, and it is buried in a settings page.

![Environment settings in Antigravity showing network secrets and environment variables](/assets/img/posts/antigravity-remote-environment-settings.svg)
*Network secrets stay outside the sandbox. Environment variables do not. Choose accordingly (Screenshot: Google Antigravity documentation).*

Work accounts, briefly: Remote Agents there need an admin to switch on Hosted remote agents, which ships off, and GitHub attachment plus OAuth plugins are not available on Gemini Team or Workspace pay-as-you-go accounts. Gemini Enterprise does not get the feature at all. If your company account shows nothing, that is probably why.

## Jules users, your deadline is December 31

The timing here is not subtle. Jules, Google's standalone async coding agent, shuts down on December 31 and has been read-only since November 11. Opening Remote Agents to free users eleven days before the funeral gives Jules users somewhere to land without a subscription, which is either generous or tidy funnel management. Probably both.

If you still have anything in Jules, export it now. Code and pull requests live in GitHub and survive. Settings, environment variables, scheduled tasks, connected repos, and session history do not. That export includes real secret values, so keep it somewhere private and never commit it.

Where I land: start a free remote project this week, set Request Review before your first long run, and spend your weekly quota on one real task instead of five toy prompts. You will know within one reset cycle whether the cloud workflow fits how you work. If it does, Pro is the upgrade. Plus is a toll booth on a road that is already open.

## Frequently asked questions

**Are Antigravity Remote Agents free now?**

Yes. On December 20, 2026, Google opened Remote Agents to Free, Google AI Plus, and Pro trial users, after they had been limited to paid Pro and Ultra. Google's documentation now lists them on every personal plan: Free, Plus, Pro, and Ultra. Work accounts are separate, and Gemini Enterprise does not get them.

**What do free users actually get?**

A cloud session that keeps working with your laptop shut, the Gemini Helium and Gemini Hydrogen models, and a quota that refreshes weekly. Google does not publish the quota size, and there is no credit top-up on Free or Plus. Scheduled cloud automations still need Pro or Ultra.

**Is Google AI Plus worth it for Antigravity?**

Not for Remote Agents. Plus costs $4.99 a month and, inside Antigravity, it sits on the same weekly quota rhythm and the same Helium and Hydrogen models as the free plan. The step that changes your limits is Pro at $19.99 a month, with quota refreshing every five hours.

**What happens to Jules?**

Google shuts Jules down on December 31, 2026. It has been read-only since November 11. Your code, branches, and pull requests live in GitHub and stay there, but settings, environment variables, scheduled tasks, and session history live only in Jules, so export them before the deadline.
