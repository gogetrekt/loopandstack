---
title: "GitHub Now Blocks Leaked Anthropic Tokens"
date: 2026-12-29 19:29:00 +0700
categories: [Dev Tools]
tags:
  - github
  - anthropic
  - claude
  - secret-scanning
  - push-protection
  - oauth
description: "GitHub now blocks Anthropic OAuth tokens at push time. Which three types, where the block actually applies, and what to do when your push gets stopped."
author: priya
image:
  path: /assets/img/posts/github-anthropic-tokens-lead.svg
  alt: "Illustration of a terminal where GitHub push protection blocks a push containing an Anthropic OAuth refresh token (Illustration: loop and stack)"
og_image: /assets/og/github-now-blocks-leaked-anthropic-tokens.png
faq:
  - q: "Which Anthropic secrets does GitHub block now?"
    a: "Three OAuth types added on December 26, 2026: anthropic_oauth_access_token, anthropic_oauth_refresh_token, and anthropic_oauth_client_secret. All three are in push protection by default, so a commit containing one is blocked where push protection is enabled."
  - q: "Is this free, or do I need a paid GitHub plan?"
    a: "It is free for public repositories. Organization-owned private and internal repositories need GitHub Secret Protection. Push protection for your own account is on by default for public repositories, while repository-level push protection is off by default and an admin has to enable it."
  - q: "GitHub blocked my push. Can I just bypass it?"
    a: "You can, by opening the URL in the error as the same user who pushed, picking a reason, and pushing again within three hours. For a real Anthropic token that is the wrong move. Revoke or rotate the credential first, then remove it from every commit it appears in."
  - q: "Does this clean up tokens I committed months ago?"
    a: "Not by itself. Secret scanning alerts on secrets found in a repository and scans the full Git history on all branches, but the December 26 changelog gives no completion date for rescanning old history with the new Anthropic patterns. An empty alert list today is not proof that nothing leaked."
---

Commit an Anthropic OAuth token to a GitHub repo now and, in the right setup, the push simply fails. I like this change a lot, and I also think the headline version of it oversells what you get. The block is real. Whether it protects your repo depends on a setting most people have never looked at.

[GitHub's December 26 changelog](https://blog.github.com/changelog/2026-12-26-secret-scanning-adds-anthropic-and-baseten-detectors/) added six new secret scanning detectors. Three are Anthropic's: `anthropic_oauth_access_token`, `anthropic_oauth_refresh_token`, and `anthropic_oauth_client_secret`. Those three, and only those three, also went straight into push protection by default. The other three, a Baseten API key, a LogicMonitor SCIM token, and a Stone Pagamentos transactional key, get alerts. A Baseten key found in a public repo is also reported to Baseten through GitHub's secret scanning partnership program so it can be revoked or rotated.

That split is the whole story, really. An alert tells you a secret already landed. Push protection stops the commit before it reaches the repository, which is the difference between rotating a credential in private and rotating one that scrapers may have already copied.

## The refresh token is why this matters

Not all three Anthropic types are equal, and the one that should worry you is not the one in most screenshots.

In Anthropic's Claude Platform OAuth documentation, an access token lasts at most one hour. Anyone holding it can use it until it expires, which is bad, but bounded. A refresh token lasts up to one year from the code exchange, and refreshing does not extend that year. It mints fresh access tokens the whole time. Each refresh replaces the refresh token you sent, apart from one repeat within 30 seconds to recover a lost response, and sending a replaced token again after that window ends the connection.

![Chart comparing Anthropic OAuth credential lifetimes](/assets/img/posts/github-anthropic-token-lifetimes.svg)
*One hour versus up to a year. That gap is why a leaked refresh token deserves a revoke, not a shrug. (Chart: loop and stack, lifetimes from Anthropic's Claude Platform OAuth docs)*

The client secret is the third type, and it has no expiry to save you. It works until you rotate it. Anthropic's own guidance for these credentials is blunt: store access tokens, refresh tokens, and their expiry times in a secret store that only the refreshing service can read. A `.env` file committed by an agent at 2 a.m. is not that.

This is also where I will admit a limit. GitHub's changelog does not announce a validity verdict for these three types, so a block tells you the string matched the pattern, not whether the credential still works. Treat it as live until you have revoked it. Guessing the other way is how a one-hour problem becomes a one-year problem.

## Where the block actually applies

Here is the part the announcement buries in a subordinate clause: "when push protection is enabled."

GitHub runs two different things under that name. Push protection for users belongs to your account, is enabled by default, and stops you pushing supported secrets to public repositories. Push protection for repositories belongs to the repo, is disabled by default, and has to be switched on by a repository administrator, organization owner, security manager, or enterprise owner. It can be enabled at the repository, organization, or enterprise level, and it is the version that generates alerts when someone bypasses a block.

![Diagram of GitHub push protection coverage by repository type](/assets/img/posts/github-anthropic-push-coverage.svg)
*Same feature name, opposite defaults. Check which one is actually covering your repo. (Diagram: loop and stack)*

Pricing follows visibility. The new detectors are free for public repositories. Organization-owned private and internal repositories need GitHub Secret Protection. So the public side project you push to from your own account is covered by default, while the private company monorepo, the one with the actual customer billing tokens in it, gets nothing until an admin enables the feature and the org pays for the licence. I understand why GitHub prices it that way. I still think the default is backwards where the risk is highest.

When the block does fire, it covers more than `git push` in a terminal. GitHub lists command line pushes, commits made in the GitHub UI, file uploads, REST API requests, and interactions with the GitHub MCP server for public repositories. That last one matters more every month, because agents commit code now, and agents are exactly the coworkers most likely to helpfully paste a token into a config file. We covered the flip side of that trust in [our piece on fake GitHub fixes installing malware](/posts/fake-fixes-on-github-are-installing-malware/): the platform is where developers and their agents both live, so it is where both the attacks and the guardrails have to be.

## Your push got blocked. Now what?

Do not reach for the bypass link first. That link exists, and GitHub makes it easy: open the URL from the error as the same user who pushed, choose "It's used in tests", "It's a false positive", or "I'll fix it later", click **Allow me to push this secret**, and push again within three hours. With repository-level protection, the first two reasons create a closed alert and the third creates an open one, plus an audit log entry and email to owners and admins who watch the repo. With only user-level protection, bypassing generates no alert at all unless the repository also has protection on.

For a real Anthropic credential, bypassing is just publishing it with extra steps. The order that actually works:

1. Revoke or rotate first. For a linked-billing connection, Anthropic's revocation flow ends the connection and its tokens; unlinking stops new requests billing that customer until they link again. For a client secret, rotate it. Deleting the line from your file does nothing to a credential that is still valid.
2. Remove the secret from every commit it appears in, not just the latest version of the file. If your latest commit introduced it, delete the secret and run `git commit --amend --all`, then push. If an earlier commit introduced it, find the earliest commit the error lists, start `git rebase -i <COMMIT-ID>~1`, change `pick` to `edit` on that commit, remove the secret, `git add .`, `git commit --amend`, then `git rebase --continue` and push.
3. Check where else that credential lived: CI variables, agent sandboxes, shared `.env` examples, the chat thread where someone pasted it for debugging. The commit is rarely the only copy.

One more uncomfortable bit. Secret scanning scans your entire Git history on all branches, and GitHub periodically rescans repositories when new secret types are added. But the December 26 changelog gives no date for finishing a rescan with these Anthropic patterns. So if you committed a refresh token in October and your Security tab is quiet today, that quiet proves nothing yet. If you know a token went into a repo, revoke it now and let the alert, whenever it arrives, be a formality.

My verdict: turn on repository-level push protection everywhere you administer, especially the private org repos where it is off by default and costs money. The Anthropic block is a genuinely good default. It just is not a default everywhere, and the repos it skips are the ones holding the tokens worth stealing.

## Frequently asked questions

**Which Anthropic secrets does GitHub block now?**

Three OAuth types added on December 26, 2026: anthropic_oauth_access_token, anthropic_oauth_refresh_token, and anthropic_oauth_client_secret. All three are in push protection by default, so a commit containing one is blocked where push protection is enabled.

**Is this free, or do I need a paid GitHub plan?**

It is free for public repositories. Organization-owned private and internal repositories need GitHub Secret Protection. Push protection for your own account is on by default for public repositories, while repository-level push protection is off by default and an admin has to enable it.

**GitHub blocked my push. Can I just bypass it?**

You can, by opening the URL in the error as the same user who pushed, picking a reason, and pushing again within three hours. For a real Anthropic token that is the wrong move. Revoke or rotate the credential first, then remove it from every commit it appears in.

**Does this clean up tokens I committed months ago?**

Not by itself. Secret scanning alerts on secrets found in a repository and scans the full Git history on all branches, but the December 26 changelog gives no completion date for rescanning old history with the new Anthropic patterns. An empty alert list today is not proof that nothing leaked.
