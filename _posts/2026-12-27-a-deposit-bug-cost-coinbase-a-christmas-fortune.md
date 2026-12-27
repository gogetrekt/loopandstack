---
title: "A Deposit Bug Cost Coinbase a Christmas Fortune"
date: 2026-12-27 15:34:00 +0700
categories: [Security Tools]
tags:
  - coinbase
  - cryptocurrency
  - exploit
  - usdc
description: "Coinbase says a deposit bug cost it a small amount of corporate cash on Christmas Day. On-chain trackers counted $80 to $86 million leaving. Both can be true, and that gap is the story."
author: tomas
image:
  path: /assets/img/posts/coinbase-deposit-bug-lead.svg
  alt: "The Coinbase app home screen, showing a balance, Buy, Send and Receive buttons, and a price list (Screenshot: Coinbase)"
og_image: /assets/og/a-deposit-bug-cost-coinbase-a-christmas-fortune.png
faq:
  - q: "Did the Coinbase deposit bug steal customer funds?"
    a: "Coinbase says no. The company states the money taken was its own corporate cash, that nobody accessed its systems or customer accounts, and that customer funds and operations were not affected."
  - q: "How much did Coinbase lose?"
    a: "Coinbase has not said. On-chain trackers counted roughly $80 to $86 million in withdrawals on Christmas Day, mostly USDC plus some cbBTC, but Coinbase has not confirmed that those withdrawals equal its loss."
  - q: "How did the deposit bug work?"
    a: "Coinbase has not disclosed the mechanism. It calls the flaw a deposit processing bug and says it was patched the same day. Anything more specific than that is speculation right now."
  - q: "Do Coinbase users need to do anything?"
    a: "Coinbase has asked customers to do nothing, and its statements say accounts were not accessed. The practical risk is phishing that uses the headlines as bait, so treat any urgent message about the incident as suspect and check the app directly."
---

On Christmas morning, somebody found a way to make Coinbase pay out money it should not have. The company confirmed the exploit the same day, said the bug was patched, and called what was taken "a small amount of our corporate cash."

Then the on-chain trackers published their counts: somewhere between $80 million and $86 million withdrawn over a few hours, mostly in USDC, across 40 or more wallets. I have covered enough exchange incidents to know that "small amount" and "$86 million" are doing very different work in those two sentences. Both can be honest. Neither is the full picture, and Coinbase is in no hurry to fill in the middle.

## What Coinbase actually said

The company's whole account fits in two posts on X. Coinbase Support wrote at 12:10 UTC on December 25 that there was "no access to Coinbase systems or accounts," that a small amount of corporate cash was taken through a bug in the platform, and that the incident does not impact corporate operations or any customer funds. About an hour later, chief security officer Jeff Lunglhofer named the failure: "Earlier this morning we detected a deposit processing bug that was exploited to take a small amount of our corporate cash. We've patched the bug. We're now pursuing the individuals responsible, and working to recover the funds."

That is still the complete official record. No blog post, no technical write-up, no figure, no explanation of which deposit path failed or how long the flaw existed. [Reuters](https://www.reuters.com/legal/government/coinbase-says-hackers-exploited-bug-steal-corporate-cash-2026-12-26/) asked about the amount and got no answer; Cointelegraph was pointed back to the same two posts. For a publicly traded company that usually loves a transparency post, the silence on specifics is itself information.

![Timeline of the Christmas Day Coinbase exploit, from an August test withdrawal to the reported Bybit freeze](/assets/img/posts/coinbase-deposit-bug-timeline.svg)
*Tracker reports and Coinbase statements. The August test withdrawal was traced by Delta Team; the freeze was reported by security firm Salus.*

## What the blockchain shows

The public ledger, [as The Hacker News and others tracked it](https://thehackernews.com/2026/12/hackers-exploit-coinbase-deposit.html), tells a louder story. Lookonchain flagged the withdrawals first, at 10:24 UTC on Christmas Day, roughly two hours before Coinbase spoke: over $86 million across 40 wallets, including more than 80 million USDC and 115.5 cbBTC worth about $5.76 million. An analyst posting as MLM Onchain counted about $80 million leaving over a few hours. The Block later put it at 43 wallets withdrawing about $81.4 million in USDC and about $5 million in cbBTC across Ethereum, Base, Arbitrum, and Optimism.

The proceeds were swapped quickly, mostly into ether and DAI. Lookonchain's revised tally had about $85.6 million converted into 42,454 ETH and 18.68 million DAI. One investigator cited by The Block described a repeatable pattern: fresh credits of roughly $380,000 to $400,000 appearing in an account, then 99 percent withdrawn, then the remainder minutes later. And this was probably rehearsed. Delta Team traced 35 of the wallets and found 32 had received small Coinbase withdrawals in the months before, starting with a 2.176 USDC withdrawal on August 13.

Recovery so far amounts to crumbs. Salus said it worked with Bybit to freeze about 604,095 USDC that attacker-linked addresses sent to six Bybit deposit addresses in 17 transactions. That is under 1 percent of the tracked total, and neither Bybit nor Coinbase has publicly confirmed the freeze.

![Bar chart of tracker estimates for the Christmas Day withdrawals, from about $80 million to about $86 million](/assets/img/posts/coinbase-deposit-bug-estimates.svg)
*Estimates from MLM Onchain and PeckShield, Lookonchain, and The Block. Coinbase has confirmed none of these figures as its loss.*

## The gap is the story

Here is where I want to be careful, because most coverage has not been. Coinbase has never confirmed that the tracked withdrawals are its loss. The two numbers could match almost exactly, or the real loss could be smaller, with some of those withdrawals being legitimate movements that trackers swept into the pile. We do not know, and anyone who tells you the loss is $86 million is laundering a tracker estimate into a fact.

What we can do is test the phrase "small amount" against Coinbase's own filings. The company held $8.6 billion in cash and cash equivalents on September 30, 2026, kept separate from $4.46 billion in customer custodial funds. Against that pile, even $86 million is about 1 percent. Small, if the denominator is the balance sheet.

Change the denominator and the word collapses. Coinbase earned $61.7 million in operating income in the third quarter of 2026, on $1.22 billion of revenue. Its adjusted net income was $77.7 million. A loss at the tracker estimate would exceed an entire quarter of operating profit. The $718.7 million headline net income looks healthier until you notice $715 million of it was gains on crypto held for investment, which is the market being kind, not the business earning.

![Bar chart comparing the $86 million tracker estimate with Coinbase quarterly operating income of $61.7 million and adjusted net income of $77.7 million](/assets/img/posts/coinbase-deposit-bug-scale.svg)
*Coinbase Q3 2026 figures from its quarterly filing. The tracker estimate is not a confirmed loss.*

So "small" is a balance-sheet claim, and a fair one. It is not a claim that the money was trivial, and Coinbase chose the framing that made it sound that way. I do not blame a security team for calming customers on Christmas Day. I do think readers should notice which denominator a company reaches for when it will not give you the numerator.

## Why a deposit bug is worse than it sounds

It is tempting to file this under "nobody broke in, so how bad can it be." I would argue the opposite. A deposit processing bug is a logic flaw in the one system whose entire job is deciding what money is real. An exchange credits your account when it believes a deposit arrived and settled. If that belief can be manufactured, the attacker does not need your password, an employee's laptop, or a private key. They need the platform to lie to itself, then they withdraw against the lie before anyone reconciles the books.

That is also why the "no access to systems or accounts" line, while probably true, is narrower than it sounds. The attacker may never have touched a system they were not supposed to. They used the front door exactly as designed, against a check that failed. Coinbase has not said which check, which asset was credited, or whether the flaw was in confirmation counting, internal ledger crediting, or something else entirely, so I will not pretend to know. The class of bug is the point: crediting logic is where exchanges keep their crown jewels, and it failed on the quietest morning of the year, which was surely not a coincidence.

One more thing worth separating: this is not the AU10TIX incident. Coinbase separately notified some customers starting December 18 that AU10TIX, a vendor it used for identity verification, had a security incident exposing ID records. Two bad weeks, two different failures, no established connection between them. Conflating them makes both harder to judge.

## What you should do, which is mostly nothing

Coinbase says customer funds were not affected and has asked users to do nothing. Based on everything public, I believe the first part: the money traced on-chain came out as corporate-scale USDC and cbBTC, and no customer has produced evidence of a drained account. Moving your coins in a panic over this specific incident buys you nothing.

The real risk to you is the second wave. Headlines like these are phishing bait. Expect texts and emails about "verifying" your account after the hack, fake support accounts offering to secure your funds, and lookalike recovery services. Coinbase will not ask for your password or seed phrase to fix a bug in its own deposit pipeline. If a message creates urgency, close it and open the app yourself.

What I want next is boring and overdue: a postmortem with the actual mechanism, the real figure, and how a flaw that could be rehearsed since August survived until Christmas. Coinbase built its brand on being the regulated, transparent exchange. Transparency that stops at "small amount" is just marketing with better lawyers. The trackers have shown their work. It is Coinbase's turn.

## Frequently asked questions

**Did the Coinbase deposit bug steal customer funds?**

Coinbase says no. The company states the money taken was its own corporate cash, that nobody accessed its systems or customer accounts, and that customer funds and operations were not affected.

**How much did Coinbase lose?**

Coinbase has not said. On-chain trackers counted roughly $80 to $86 million in withdrawals on Christmas Day, mostly USDC plus some cbBTC, but Coinbase has not confirmed that those withdrawals equal its loss.

**How did the deposit bug work?**

Coinbase has not disclosed the mechanism. It calls the flaw a deposit processing bug and says it was patched the same day. Anything more specific than that is speculation right now.

**Do Coinbase users need to do anything?**

Coinbase has asked customers to do nothing, and its statements say accounts were not accessed. The practical risk is phishing that uses the headlines as bait, so treat any urgent message about the incident as suspect and check the app directly.
