---
title: "Copilot Code Review Is Changing Who Pays"
date: 2026-11-30 15:10:00 +0700
categories: [Dev Tools]
tags: [github, github-copilot, copilot, code-review, ai-credits, billing]
description: "From December 30, Copilot code reviews your org never picked a payer for will bill to the organization instead of the developer. Here is what one review costs and the two-minute fix."
author: priya
image:
  path: /assets/img/posts/copilot-code-review-pr-comment.svg
  alt: "A Copilot code review comment on a pull request, flagging a typo with a High severity label and a suggested fix (Screenshot: GitHub Docs)"
og_image: /assets/og/copilot-code-review-is-changing-who-pays.png
faq:
  - q: "Who pays for Copilot code review after December 30, 2026?"
    a: "Organizations and enterprises on Copilot Business or Copilot Enterprise that never saved a billing choice will have licensed members' code reviews billed to the organization that owns the repository. Organizations that already chose Member or Organization keep that choice."
  - q: "How much does one Copilot code review cost?"
    a: "GitHub estimates about $0.25 per review at Lite, $1.50 at Balanced, the default effort level, and $10 at Max, paid in AI credits. GitHub Actions minutes for the agent that gathers context are billed on top for private repositories."
  - q: "How do I keep reviews billing to individual members?"
    a: "Select Member in your organization or enterprise Copilot policy settings, under Code review, before December 30, 2026. Saving the choice explicitly is what stops the default from flipping."
  - q: "Can I cap what Copilot code review spends?"
    a: "Yes. Set a budget for AI credits paid usage and set a Maximum review effort ceiling. Lowering the default effort level alone is not enough, because a developer can still pick Max manually on a pull request."
---

If nobody in your org ever picked who pays for Copilot code review, GitHub is about to pick for you. From December 30, 2026, those reviews stop drawing on the developer's own Copilot allowance and start billing the organization that owns the repository. GitHub announced the switch in its [changelog on November 25](https://github.blog/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization/), and the only way to keep things as they are is to save a choice before the deadline.

I think most teams will miss this entirely, because nothing about the feature changes. The reviews look the same, the comments read the same, and the only thing that moves is whose budget takes the hit. That is exactly the kind of change that shows up as a surprise line on a January invoice.

## What flips on December 30

Today, when an organization has never saved a billing choice, a code review by a member with a paid Copilot license draws on that member's own Copilot entitlement. If their allowance runs out, the review fails. From December 30, the same unset orgs will have those reviews billed to the organization instead.

Three details matter here. First, the flip only touches orgs and enterprises on Copilot Business or Copilot Enterprise that never saved a choice. If your org already picked Member or Organization, nothing changes for you. Second, GitHub carves out accounts that cannot be billed directly: no AI Credits paid usage enabled, a billing lock in place, or no billable customer on file. Those get set to Member, not Organization. Third, the setting for members without a Copilot license does not change at all.

Until the deadline, an unset setting shows up as Default (Member) in the Copilot policy settings, with a notice about the coming switch. GitHub is blunt about the consequence in the changelog: organization billing requires AI Credits paid usage, and it can increase your organization's spending. That is the sentence to read twice.

## What one review actually costs

A code review has two metered parts, and this is the bit I see people get wrong. The model costs AI credits, and the agent that gathers context from your repository costs GitHub Actions minutes on private repos. The credits and the minutes are separate line items on the same bill, and neither covers the other.

GitHub publishes estimates for the AI credits part of a single review, and the spread between effort levels is the whole story:

| Effort level | Typical range | Average per review |
|---|---|---|
| Lite | $0.05 to $1 | $0.25 |
| Balanced (default) | $0.25 to $5 | $1.50 |
| Max (preview) | $1.50 to $25 | $10 |

One AI credit is $0.01, so a Balanced review runs about 150 credits and a Max review about 1,000. Balanced is the default, which sounds safe until you do the seat math. A Copilot Business seat adds 1,900 credits a month to the org's shared pool, worth $19. At GitHub's average, that covers roughly 12 Balanced reviews, or not quite two Max reviews. An Enterprise seat adds 3,900 credits, worth $39. A developer on Copilot Pro gets 1,500 credits a month, so ten Balanced reviews at the average price would eat their whole $15 allowance.

![The review effort menu on a pull request, with Adaptive, Lite, Balanced, and Max](/assets/img/posts/copilot-code-review-thinking.svg){: width="350" }
*The effort menu on a pull request: Lite, Balanced, and Max are the whole cost story (Screenshot: GitHub Changelog)*

The estimates exclude Actions minutes, and the real cost rises with pull request size and custom instructions. A big pull request with long repo instructions costs more than a typo fix, and reviewing every push on a busy pull request multiplies the bill. There is also an Adaptive option in public preview that picks the effort level per pull request, sending small changes to Lite and the risky ones to Max. It is the sensible default for teams that do not want to think about this per pull request, but it does not cap anything by itself.

## Why GitHub is doing this

GitHub does not say so in the changelog, but the logic is not hard to see. Member billing has an awkward failure mode: a review dies because one developer's personal allowance ran dry, even though the org has credits sitting in the shared pool. Organization billing removes that failure and puts the spend where the admin can see it. I read this as GitHub nudging admins toward the setup it thinks scales, central billing with central controls, and using the default flip to get there without asking everyone individually.

That is a reasonable design choice, and it is also a bill nobody voted on. The June 1 switch from premium requests to AI credits already turned code review from a feature your subscription included into a metered service that draws from the same pool as chat, the cloud agent, and everything else. This December change is the second half of that move: not a new price, but a new payer. If your org turned on automatic reviews on every pull request back when the cost was invisible, December 30 is when the invisibility ends.

## What to do before December 30

This takes about two minutes, and it is worth doing this week rather than during the holiday lull. In your organization or enterprise settings, go to Copilot, then Code review, and find the control labeled "Choose how members with a Copilot license are billed." The full steps are in GitHub's [Configuring code review by GitHub Copilot](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-code-review) docs.

Pick Member if you want reviews to keep drawing on each developer's own allowance, with the understanding that a review can still fail when that allowance runs out. Pick Organization if you would rather reviews never stall for a single person's quota, and accept that the org foots the bill. Either choice beats leaving it unset, because an explicit choice is the only thing that stops the default from flipping under you.

Then set the guardrails, because the billing choice alone does not cap spend. Set a budget for AI Credits paid usage, which is the only hard stop, and set a Maximum review effort ceiling. The ceiling matters more than the default: lowering the default effort level to Lite will not stop a developer from picking Max manually on a pull request, and one Max review costs roughly forty Lite reviews. The ceiling is what makes the budget real.

![The Copilot code review settings page with default and maximum review effort levels](/assets/img/posts/copilot-code-review-team.svg){: width="350" }
*The Copilot code review settings, where the default and maximum effort levels live (Screenshot: GitHub Changelog)*

If you run a small org, do the seat math first. Ten developers on Business is 19,000 pooled credits a month, which sounds generous until automatic review on every push starts burning 150 credits a review across a busy repo. That is still cheap compared to a human reviewer's hour, and I would not turn the feature off over it. But cheap and unbudgeted are different things, and December 30 is the day the difference starts showing up on your bill.

GitHub has been changing how teams work inside their repos all month. The new [issue statuses and boards](https://loopandstack.tech/posts/github-issues-just-grew-up-real-statuses-and-boards-inside-your-repo/) landed a week before this announcement, and the pattern is the same: the tooling gets better, and the admin work moves quietly to the background. Check the setting now, while it is still a two-minute job and not a January invoice mystery.

## Frequently asked questions

**Who pays for Copilot code review after December 30, 2026?**

Organizations and enterprises on Copilot Business or Copilot Enterprise that never saved a billing choice will have licensed members' code reviews billed to the organization that owns the repository. Organizations that already chose Member or Organization keep that choice.

**How much does one Copilot code review cost?**

GitHub estimates about $0.25 per review at Lite, $1.50 at Balanced, the default effort level, and $10 at Max, paid in AI credits. GitHub Actions minutes for the agent that gathers context are billed on top for private repositories.

**How do I keep reviews billing to individual members?**

Select Member in your organization or enterprise Copilot policy settings, under Code review, before December 30, 2026. Saving the choice explicitly is what stops the default from flipping.

**Can I cap what Copilot code review spends?**

Yes. Set a budget for AI credits paid usage and set a Maximum review effort ceiling. Lowering the default effort level alone is not enough, because a developer can still pick Max manually on a pull request.
