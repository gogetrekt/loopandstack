---
title: "Opt Out of Google's AI Training in Two Minutes"
date: 2026-12-03 14:41:00 +0700
categories: [AI Tools]
tags: [gemini, google, ai-training, privacy, how-to]
description: "Google split Gemini's privacy controls in November, so the old advice turns off the wrong switch. The real opt-out is one checkbox in Gemini History, plus a second one for Search, and both take about two minutes."
author: daniel
image:
  path: /assets/img/posts/gemini-ai-training-lead.svg
  alt: "A hand holding a phone showing the Gemini welcome screen (Photo: PhoneArena)"
og_image: /assets/og/opt-out-of-googles-ai-training-in-two-minutes.png
faq:
  - q: "Does turning off Gemini training delete my chat history?"
    a: "No. The training checkbox and the History setting are separate since November 16, 2026. Untick 'Chat content including text & attachments' and your history stays while your future chats stop being used for training, unless you send feedback."
  - q: "Will my chats disappear from Google's servers once I opt out?"
    a: "Not right away. Chats reviewed by human reviewers are kept for up to three years, disconnected from your account, even if you delete them or turn the setting off later. With History off, future chats are still saved for around two months."
  - q: "Does this also stop Google Search from training on my searches?"
    a: "No. Search has its own training control under Search Services History, announced November 30, 2026 and rolling out over the coming months. Changing your Gemini settings does not change your Search settings."
  - q: "What if I don't see the new training checkbox?"
    a: "Google is rolling the new controls out gradually. If your Gemini History page still shows the old Keep Activity switch, check back; the new History and training checkboxes arrive with the rollout. If Keep Activity is off, both new settings arrive off."
---

Google changed the deal in November, and most of the guides telling you how to opt out of its AI training are now wrong. They were written for the old switch, the one that bundled your chat history and AI training together, so following them means deleting your history for no reason. The new setup is better, once you know where to look: one checkbox stops the training and leaves your history alone. It takes about two minutes, and I will point at the exact box.

Short version: open Gemini History, leave History on, and untick "Chat content including text & attachments." That is the whole trick for Gemini. Search needs a second checkbox, and it may not have reached your account yet.

## The one checkbox that matters

Until November 16, Gemini had a single switch called Keep Activity. On meant your chats were saved and could be used to train Google's models. Off meant no history and no training. Your choice, all or nothing. Google split it in two that day: History now controls how long chats are saved, and a separate checkbox controls whether their content trains models. This is the opt-out people had been asking for, and it arrived with almost no fanfare. Google's own announcement puts it plainly: the new settings let you keep your chat history while opting out of generative AI model training.

Here is the fast version, on the web:

1. Go to [myactivity.google.com/product/gemini](https://myactivity.google.com/product/gemini), or open gemini.google.com, click the settings gear, and pick Gemini History.
2. Leave History set to On.
3. Under "Help train generative AI models with," untick "Chat content including text & attachments."
4. Done. Your future chats will not be used to train generative AI models, unless you send feedback.

On your phone, the same page lives in the Gemini app under your profile picture, then Gemini History. One account, one setting, so doing it once covers the web and the app. The checkbox is on by default if you are over 18, which is why it is worth the two minutes.

![The Gemini History settings page, with History set to On and the chat content training checkbox ticked](/assets/img/posts/gemini-history-setting.svg){: width="350" }
*The new Gemini History page. Leave History on and untick the chat content box under "Help train generative AI models with." Screenshot: 9to5Google*

There is a second checkbox on the same page, "Audio and Gemini Live videos & screenshares." That one is off by default, so leave it alone unless you deliberately turned it on. And one warning before you go clicking: the training checkboxes need History on to work at all. If you turn History off instead, you still stop the training, but you also lose your saved chats, and Google keeps future chats for around two months anyway. The checkbox gets you the same opt-out without the cost.

## What the checkbox does not do

An opt-out that only covers the future is still an opt-out, but read the fine print before you feel finished.

A chat a human reviewer has already looked at stays with Google for up to three years, disconnected from your account, even if you delete it or flip the switch later. Google says so plainly in its [privacy notice](https://support.google.com/gemini/answer/13594961?hl=en). Deleting a chat removes it from your visible history. It does not reach back into a review queue, and it never reaches a model that already trained on it.

Sending feedback is an exception too. A thumbs up or down hands Google that chat for training and review. So the opt-out has a hole exactly where the most engaged users tap. If a chat is sensitive, skip the feedback buttons.

The setting also does not touch anonymized data. Google's notice says your settings don't control processing of your chats to create anonymized data to improve its services. Your words stop training the model. The statistical shadow of them can still feed product improvements.

Turning off training deletes nothing, either. With History on, chats auto-delete after 18 months by default, and you can shorten that to 3 months on the same page. Do that too if you want the cleanup to mean something.

## The second checkbox: Search

Gemini was only half the job. On November 30, Google announced the same split for Search: you can keep Search Services History on and opt out of having your future activity in Search services, including Google Search, Maps, and Shopping, used to train generative AI models. It lives on your Search Services History page, and it is rolling out globally over the coming months, which is Google's way of saying your account might not have it yet. If the checkbox is missing, check back instead of assuming you are covered.

This is the part people keep getting wrong, and I got it wrong too until I read the new pages: there is no master switch. Google's own notice says changing your Gemini settings doesn't change Search Services History, Web & App Activity, or [Timeline](/posts/your-android-phone-is-tracking-everywhere-you-go/). Each silo has its own toggle. Turning off Web & App Activity, the move every old guide recommends, doesn't touch Gemini's training setting, and Search now has its own page besides. Two checkboxes, two pages, two minutes each.

## Three things that won't do it

Deleting your chats one by one feels productive and mostly isn't. It clears your visible history, but anything a reviewer already read stays for up to three years, and deletion never reaches a model that already trained on it. Every opt-out here is future-only.

Private browsing doesn't help either. It keeps your browser from saving history on your own device. It doesn't stop Google logging activity on an account you're signed into. Using Gemini signed out keeps chats off your account, but you lose your history and features, and Google still processes the basics like your IP address.

And turning off personalization is a different setting entirely. Memory and Personal Intelligence decide whether Gemini remembers your preferences across chats. The training checkbox decides whether your chats teach the model. Switching one does nothing to the other.

## If you publish things, two more switches

If you upload videos to YouTube, the third-party training setting in YouTube Studio is off by default, so you don't need to do anything unless you turned it on. It covers outside companies only, not Google's own models. And if you run a website, the [Google-Extended token](https://developers.google.com/crawling/docs/google-extended) in robots.txt tells Google not to use your pages to train Gemini or ground its answers, without touching your Search rankings. Neither belongs in a two-minute Gemini cleanup, but both are worth knowing the next time someone tells you opting out is impossible.

That is the whole job: one checkbox in Gemini History, one in Search Services History when it reaches you, and a habit of skipping the feedback buttons on chats you would rather keep private. Google finally built the opt-out people asked for. It just didn't put it anywhere you'd find it by accident.

## Frequently asked questions

**Does turning off Gemini training delete my chat history?**

No. The training checkbox and the History setting are separate since November 16, 2026. Untick "Chat content including text & attachments" and your history stays while your future chats stop being used for training, unless you send feedback.

**Will my chats disappear from Google's servers once I opt out?**

Not right away. Chats reviewed by human reviewers are kept for up to three years, disconnected from your account, even if you delete them or turn the setting off later. With History off, future chats are still saved for around two months.

**Does this also stop Google Search from training on my searches?**

No. Search has its own training control under Search Services History, announced November 30, 2026 and rolling out over the coming months. Changing your Gemini settings does not change your Search settings.

**What if I don't see the new training checkbox?**

Google is rolling the new controls out gradually. If your Gemini History page still shows the old Keep Activity switch, check back; the new History and training checkboxes arrive with the rollout. If Keep Activity is off, both new settings arrive off.
