---
title: "Claude Sent Your Chat Titles to Sift for Years"
date: 2027-01-02 15:26:00 +0700
categories: [AI Tools]
tags:
  - claude
  - anthropic
  - sift
  - privacy
  - fraud-detection
description: "Anthropic says Claude sent chat, project, and artifact titles to fraud vendor Sift from June 2024 to December 2026, plus some mobile location data. Here is what to do."
author: daniel
image:
  path: /assets/img/posts/claude-sift-titles-lead.svg
  alt: "A redrawn Claude chat list, its titles sent to fraud vendor Sift since June 2024. Titles other than the B12 one are illustrative (Chart: loop and stack)"
og_image: /assets/og/claude-sent-your-chat-titles-to-sift-for-years.png
faq:
  - q: "What did Claude send to Sift?"
    a: "Chat, project, and artifact titles, page addresses that could contain a pre-filled prompt, and in limited cases mobile location data from people who had given the Claude app location access. Anthropic says full conversations were not shared, and Sift has assured it the title data is not used to train Sift's models."
  - q: "Which Claude users were affected?"
    a: "Claude on the web and Claude Desktop on all plans, from June 2024 to December 2026. Claude Code on the web sent titles from January to May 2026, Claude Code in Claude Desktop from January to December 2026, and Claude Duet from September to December 2026. The API, Amazon Bedrock, Google Vertex AI, Microsoft Foundry, Claude Code in the terminal, Claude Desktop in third-party mode, and Claude for Government were not affected."
  - q: "What should I do now?"
    a: "Update the Claude iOS or Android app to version 1.260709 or later, refresh any open Claude or Claude Duet tabs, and restart Claude Desktop. Anthropic says it is fixing the issue for all users and Sift is deleting the data, but it has not said the fix is finished or when deletion will be complete."
  - q: "Is a chat title really sensitive?"
    a: "It can be. Claude generates most titles as short summaries, but Anthropic admits titles can quote a prompt word for word and users can edit them directly. A title naming a client, a diagnosis, a layoff, or an unannounced project carries the sensitive part even without the conversation behind it."
---

A chat title looks like metadata. It is not. It is the one line Claude writes to summarise the most private thing you just asked it, and for two and a half years Anthropic was handing that line to an outside company.

Anthropic [said so itself on January 1](https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider): "We recently discovered that we unintentionally sent chat, project, and artifact titles to Sift, a vendor we use to detect fake accounts and fraud. In some limited cases we also shared mobile location data. Sift doesn't need all this data, and we shouldn't have sent it."

I cover AI tools, and I have read a lot of these notices. That last sentence is unusually honest. It is also the whole story in miniature. Nobody needed your chat titles to catch fake accounts. They went anyway, because a generic vendor script was running on pages whose titles happen to be your business.

## How wide this went

Claude on the web and Claude Desktop sent titles on all plans from June 2024 to December 2026. That "all plans" matters. This was not a free-tier experiment like the [hidden device test Anthropic switched off last week](/posts/claude-desktops-hidden-test-is-off-update-anyway/), which skipped Team and Enterprise. If your company paid for Claude and your staff named chats after clients, those names were in scope.

The newer surfaces joined later. Claude Code on the web sent titles from January to May 2026, Claude Code inside Claude Desktop from January to December 2026, and Claude Duet on the web and in Desktop from September to December 2026. Mobile location is its own window: where someone had granted the Claude app location access, Sift may have collected device location on app releases from September 2025 to July 2026.

![Timeline of Claude surfaces that sent titles to Sift](/assets/img/posts/claude-sift-titles-windows.svg)
*Web and Desktop go back to June 2024. The coding and Duet surfaces joined during 2026. (Chart: loop and stack, based on Anthropic's notice)*

What did not go is just as specific. Anthropic says titles were not shared from the Claude API, Amazon Bedrock, Google Vertex AI, Microsoft Foundry, Claude Code in the terminal, Claude Desktop in third-party mode, or Claude for Government. Full conversations were not shared either. If you only ever talked to Claude through an API key, this one missed you.

## Titles are content wearing a metadata costume

Here is where I think the comforting framing falls apart. "Only titles" sounds like "only the envelope." But Claude generates a title by summarising your prompt, and Anthropic admits those titles "can also quote prompts word-for-word, and be edited by users directly." Project and artifact titles are worse, because people name those deliberately: the client, the acquisition, the lawsuit, the thing nobody outside the room is supposed to know exists yet.

Page addresses went too. Open Claude from a link with a pre-filled prompt and the prompt sits inside the address, which Anthropic says may have been included. On Claude Console, the developer site, addresses could carry search text, usage filters, or the start of a prompt from a shared Playground link. So in some cases Sift did not just get the summary of what you asked. It got the opening words.

![What Claude sent to Sift and what it did not](/assets/img/posts/claude-sift-titles-what.svg)
*The line Anthropic draws: titles, some page addresses, and limited location went out. Full conversations and API traffic did not. (Chart: loop and stack, based on Anthropic's notice)*

Anthropic says Sift has assured it the title data is not used to train Sift's models, and that Sift is working to promptly delete it. I would like to believe both. But note what we actually have: an assurance relayed by Anthropic, no public statement from Sift that I could find, and no deletion deadline. "Promptly" is doing a lot of work in that sentence.

## How a fraud script ends up reading your chat names

This was not a hacker and it was not, as far as anyone has shown, a deliberate decision to harvest titles. It was something dumber, which in some ways is harder to forgive.

On December 31, researcher David Bellamy published raw cache files from Claude Desktop on his Mac. One records a request on September 11, 2026 to `s-cdn.anthropic.com`, answered with a 1x1 pixel GIF. The data travelled in the request address itself: his chat's title in plain text, "B12 and pins and needles relief," plus the chat URL, account and session identifiers, and roughly 75 browser and hardware fields. Independent checks counted 79 query parameters in that one request. The certificate in the file belonged to Sift Science, and the Anthropic-looking hostname resolves to Sift's infrastructure, a setup privacy people call CNAME cloaking. To anything watching your network, it looked like Anthropic traffic.

![How the Sift script copied Claude chat titles](/assets/img/posts/claude-sift-titles-mechanism.svg)
*The mechanism, from Bellamy's cache file and the script itself: the chat name is the page title, and the script copies page titles by default. (Diagram: loop and stack)*

The mechanism is almost boring once you see it. Claude puts the chat name in the browser page title. Sift's standard script copies `document.title` into its fraud beacon, trimmed to about 100 characters, because on a normal website the page title is "Checkout" or "Pricing." Drop that script onto a page where the title is a private conversation summary and it faithfully reports that instead. The script even has controls to redact sensitive URL parameters, which tells you the vendor knew some page data needs holding back. Nobody at Anthropic appears to have asked what the script collects by default, for two and a half years.

It was spotted before, too. A privacy audit of the Mac app in October noted a request carrying the page address and title, though it assumed the data went to Anthropic first. The cloaked hostname is why. That is the part I keep circling: routing a vendor through your own domain may be common practice for ad-blocker survival, but it also hides the vendor from exactly the people who would have caught this.

## The apology, and what is still missing

Engineering head Rahul Patil apologised on January 1, covering this and the Umber Finch device test together. "We disclosed two privacy incidents in the past week, you probably read about them somewhere else before you heard from us directly, and we were too slow in our communication with you," he wrote. Anthropic promises published privacy principles users can hold it to, an audit of every vendor relationship with findings reported, a review of its own data collection, and more staff and infrastructure on the problem.

Fine. Hold them to the list. But the notice still does not say how many people were affected, whether anyone will be told directly, when Anthropic actually found the problem ("recently" is all we get), or when Sift finishes deleting. Engadget noted the same gap: no user count, no word on direct notification. A help-center page you have to already suspect exists is not notification.

## What to do this week

Update the Claude app on iOS or Android to version 1.260709 or later. On the web, refresh any open Claude or Claude Duet tabs. Restart Claude Desktop so it loads fixed code. Anthropic says it is fixing the issue for all users, present tense, so treat the fix as rolling out rather than done.

Then do the unglamorous part. Skim your chat, project, and artifact titles from the last two years with fresh eyes. Anything naming a client, a person, or a secret project is a title you should assume reached a third party, and if you use Claude at work, that list belongs in front of your privacy team, not just in your sidebar. Renaming now does not claw back what was sent, but it stops a sensitive name sitting in a page title going forward. And if Claude has location access on your phone and you cannot remember why, turn it off. You almost certainly do not need your chatbot to know where you are standing.

I am not going to tell you to quit Claude over this. The API and terminal paths were clean, the conversations themselves stayed put, and Anthropic's admission is blunter than most. But "the safety company" is a reputation you maintain in the boring places: vendor scripts, default settings, page titles. Anthropic just showed us it was not watching the boring places. Watch whether the principles it promised actually arrive, and whether the vendor audit reports anything. That follow-through, not the apology, is the product now.

## Frequently asked questions

**What did Claude send to Sift?**

Chat, project, and artifact titles, page addresses that could contain a pre-filled prompt, and in limited cases mobile location data from people who had given the Claude app location access. Anthropic says full conversations were not shared, and Sift has assured it the title data is not used to train Sift's models.

**Which Claude users were affected?**

Claude on the web and Claude Desktop on all plans, from June 2024 to December 2026. Claude Code on the web sent titles from January to May 2026, Claude Code in Claude Desktop from January to December 2026, and Claude Duet from September to December 2026. The API, Amazon Bedrock, Google Vertex AI, Microsoft Foundry, Claude Code in the terminal, Claude Desktop in third-party mode, and Claude for Government were not affected.

**What should I do now?**

Update the Claude iOS or Android app to version 1.260709 or later, refresh any open Claude or Claude Duet tabs, and restart Claude Desktop. Anthropic says it is fixing the issue for all users and Sift is deleting the data, but it has not said the fix is finished or when deletion will be complete.

**Is a chat title really sensitive?**

It can be. Claude generates most titles as short summaries, but Anthropic admits titles can quote a prompt word for word and users can edit them directly. A title naming a client, a diagnosis, a layoff, or an unannounced project carries the sensitive part even without the conversation behind it.
