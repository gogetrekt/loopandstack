---
title: "Siri AI Can Finally Act Inside Your Apps"
date: 2026-12-16 19:35:00 +0700
categories: [Mobile]
tags: [siri, apple-intelligence, ios-27, iphone, apple-watch]
description: "iOS 27.3 lets Siri AI act inside Apple's apps on up to 1,000 items at once. The prompts to try first, the daily limits Apple won't number, and why the Watch features slipped."
author: marcus
image:
  path: /assets/img/posts/siri-ai-lead.svg
  alt: "A redrawn illustration of Siri AI moving school emails into a Family folder in Mail, with app chips for Mail, Calendar, Messages, Files, Photos and Safari (Illustration: loop and stack)"
og_image: /assets/og/siri-ai-can-finally-act-inside-your-apps.png
faq:
  - q: "Which iPhones get the new Siri AI actions?"
    a: "iOS 27.3 is free for iPhone 11 and newer, but Siri AI actions need an iPhone 15 Pro, iPhone 15 Pro Max, or any iPhone 16 model or later, with device and Siri language set to a supported language. Siri AI is still labeled beta."
  - q: "Does Siri AI work in Indonesian, or in the EU?"
    a: "Not in Indonesian. Siri AI supports 10 languages after 27.3, and Indonesian is not one of them; Apple gave no date when asked in Jakarta on December 10. In Indonesia you can use Siri AI in a supported language such as English. In the EU, Siri AI is not available on iPhone at all, though it works on Mac and Vision Pro there."
  - q: "What is Siri AI's daily limit?"
    a: "Apple confirms daily limits on server-side Siri AI requests and sells up to 2x, 5x, 10x or 20x more through iCloud+ plans, but it has not published the base number. Beta code reporting put the standard limit at 20 tokens per device per day; Apple has not confirmed that figure, and one request can use several tokens."
  - q: "What happened to Siri Recap and Live Rewind on Apple Watch?"
    a: "Apple held both out of the public watchOS 27.3 release on December 14, 2026, saying it wants to refine them and address feedback. They stay in the developer and public betas with no new date. New Hampshire's Data Privacy Unit is reviewing the features, and 404 Media's testing found summaries capturing conversations the wearer was not part of."
---

Siri has spent years being the assistant you ask for a timer. With iOS 27.3, released free on December 14, it starts doing chores: moving email in bulk, rescheduling meetings, tidying your Downloads folder, building a playlist from a sentence. Apple lists more than 30 new actions inside its own apps, and the headline number is the one to remember. In a single request, Siri AI can find up to 1,000 emails, messages, photos and files and move, label or share them, [according to Apple's release notes](https://www.macrumors.com/2026/12/14/ios-27-3-release-notes/).

My verdict: this is the first Siri update I would tell a friend to actually use, with one condition. Start small. The same power that files 47 school emails in one breath can file 400 of the wrong ones, Siri AI is still labeled beta, and the update quietly adds a daily usage meter that Apple refuses to put a number on. The chores are real. So is the fine print.

## The change that matters: bulk chores, not chatter

Apple's own framing is easy to skim past. Siri AI "can help with complex tasks and queries across Apple apps," [the company says](https://www.apple.com/newsroom/2026/12/apple-expands-siri-ai-to-be-even-more-helpful-with-27-3-software-updates/), naming Calendar, Messages, Mail, Safari, Photos, Notes, Maps, Weather, Health and more. The mechanism underneath is custom app intents, which let Siri manipulate data inside those apps directly instead of just opening them and handing you the controls.

That distinction is the whole story. Asking Siri to open Mail is a shortcut. Asking it to flag every email from your kid's school, move a meeting, or organize Downloads by content and delete what you have not touched this year is delegation. One of those requests saves you a tap. The other saves you twenty minutes of tapping.

Two details deserve more attention than they are getting. In Safari, Siri can now read the entire content of a web page, including parts you have not scrolled to, so "pull the gluten-free items off this menu" or "turn this travel guide into a packing list in Notes" works without you reading the page first. And in Photos, you can search your library for videos by describing them. Both sound minor until you remember how much of phone life is scrolling through things you already own, looking for the one you want.

## Prompts worth trying first

Apple published a sampling of the new actions, and [9to5Mac collected the full list](https://9to5mac.com/2026/12/15/ios-27-3-gives-siri-ai-these-30-new-app-actions-as-revealed-by-apple/). These are the ones I would run first, in this order, because the order is a safety feature. Read-only requests first, reversible edits second, anything that deletes or sends last.

Start with questions that change nothing. "What's my heart rate?" and "How far have I walked today?" pull from Health, and Apple says recognized Health queries run through on-device processing and Private Cloud Compute, with your data not stored or made accessible to anyone, not even Apple. "How big is my Downloads folder in Files?" and "Find the coffee shop I visited last week in Brooklyn" test whether Siri understands your stuff before you let it rearrange your stuff.

Then try edits you can undo. "Move my 2 p.m. meeting to 3 p.m." "Add a FaceTime link to my meeting with Priya tomorrow." "Add 30 minutes of travel time to my dentist appointment." In Messages, "Edit my last message to Sam to say 7 p.m." and "Send Mom a message tomorrow at 8 a.m. saying happy birthday" cover the two things people actually fumble: the typo you notice a second too late, and the birthday you remember at midnight.

![Card listing six new Siri AI actions in Apple apps: Calendar can move a 2 p.m. meeting to 3 p.m., Mail can flag all emails from Katie's school, Messages can send Mom a message tomorrow at 8 a.m., Files can organize the Downloads folder by content, Photos can favorite all the photos from last week's hike, and Safari can create a tab group from hotel recommendations](/assets/img/posts/siri-ai-app-actions.svg)
*Six of the 30+ actions Apple lists for iOS 27.3. The examples are Apple's own; the full sampling runs to Preview, Notes, Maps, Weather, Journal and Music.*

Only then go bulk. "Flag all emails from Katie's school." "Move all the emails from Apple Store to my Receipts mailbox." "Favorite all the photos from last week's hike." "Hide the photos of my receipts." Watch what it selects before you confirm anything, and treat the first week as supervised. A beta assistant with a 1,000-item reach and a misunderstanding about which "Apple Store" emails you meant is a mess you get to clean up by hand, which rather defeats the purpose.

A few more are worth knowing because they solve specific annoyances. Notes can turn a bulleted list into a checklist and find "the note with the PDF about my lease" by its attachment. Preview can find text in a document and remove or add PDF pages. Music can make "a playlist for a serious coding jam session with no lyrics." Journal can start an entry about a trip. And when you are not sure what an app supports, Apple suggests opening the app and asking Siri, "What can you do?" It is the rare case of the help system being the product.

One limit to keep in view: every action on Apple's list lives inside Apple's apps. If your mail lives in the Gmail app and your photos in Google Photos, this update does not reach them. Siri AI got hands, but only in Apple's house.

## Before you ask: the setup and availability check

Install from Settings, then General, then Software Update. iOS 27.3 runs on iPhone 11 and newer, but Siri AI needs an iPhone 15 Pro, 15 Pro Max, or any iPhone 16 model or later. Your device language and Siri language both have to be set to a supported language. That pairing trips people up, so check both before concluding the feature is missing.

| Check | What 27.3 needs |
| --- | --- |
| Device | iPhone 15 Pro, 15 Pro Max, or iPhone 16 or later |
| Language | One of 10 supported languages, on device and Siri |
| Indonesian | Not supported; Apple has given no date |
| EU | No Siri AI on iPhone; Mac and Vision Pro only |
| Mainland China | Siri AI not available |

The language list after 27.3 is English, French, Japanese, Korean, Portuguese, Spanish, plus four additions: Chinese (Traditional), Norwegian, Turkish and Vietnamese. Indonesian is not on it, and when Apple's Greg Joswiak was asked in Jakarta on December 10, he gave no date or window. If you are in Indonesia with a compatible iPhone, Siri AI works today in English or another supported language. An Indonesian Siri AI remains a promise without a schedule, and I would not buy hardware on the strength of it.

Two smaller notes. Siri AI also comes to HomePod mini 2 in 27.3, using a connected iPhone for personal context. And even if Siri AI is unavailable where you live, install the update anyway: Apple's security notes list 137 fixes for iOS 27.3, which is reason enough on its own.

## The meter Apple will not number

Here is the part of the launch Apple would rather you read in a footnote. Server-side Apple Intelligence features, Siri AI included, now carry daily usage limits. Apple says the limits vary by feature, request complexity, system demand and policy, and that is roughly all it says. The base number of requests you get each day is not published anywhere in Apple's materials.

What we know about the shape of the meter comes from beta code reporting. Researcher pdfu found that iOS 27.3 beta 2 allocated 20 tokens per device per day for advanced Siri AI requests, down from 320 in 27.2, [Macworld reported](https://www.macworld.com/article/3302811/siri-ais-exact-usage-limits-in-ios-27-3-revealed-get-ready-to-start-paying.html). Each request to Apple's Private Cloud Compute servers burns a token, and a single Siri query can burn several, so "20" is not 20 questions. Apple has not confirmed the figure and beta numbers can change before release, so treat 20 as a well-sourced estimate of the free tier's size, not a spec. Either way, the direction is clear: heavy Siri AI use is now a rationed resource.

![Bar chart of Siri AI daily limits by iCloud+ plan relative to the standard device limit: Free and 50 GB plans get 1x standard, iCloud+ 200 GB up to 2x, 2 TB up to 5x, 6 TB up to 10x, and 12 TB up to 20x](/assets/img/posts/siri-ai-limits-chart.svg)
*Multipliers are Apple's, checked December 16, 2026. Apple does not publish the base number they multiply; beta reporting put it at 20 tokens per device per day, unconfirmed by Apple.*

The way out of the ration is iCloud+. The 200 GB plan, $2.99 a month in the US, raises the limit to up to 2x the standard; 2 TB gets up to 5x, 6 TB up to 10x, 12 TB up to 20x. Your device spends its own allowance first, then draws on a pool shared across your devices and Family Sharing members, first come, first served. Limits reset around local midnight and unused allowance does not roll over. Expanded access is not offered in the EU, UK, mainland China, Brazil or South Korea. Basic requests like timers and alarms keep working after the advanced limit runs out, so Siri does not go fully silent. It just goes back to being the old Siri until midnight.

I find the structure more annoying than the existence of a limit. Cloud inference costs Apple real money, and a cap is defensible. Selling multiples of a number you refuse to state is not. "Up to 20x" of an unpublished base is marketing arithmetic, and until Apple prints the base, nobody can tell whether the 200 GB tier is generous or a rounding error. If you already pay for iCloud+ storage, the extra Siri headroom is a free bonus. Paying for storage you do not need, to buy tokens you cannot count, is a worse deal.

## The Watch features that stayed in beta

The same update also shows where Apple drew a line, and I think it drew it in the right place. Two Apple Watch features announced in September with the Series 12 and Ultra 4 were due in watchOS 27.3. Live Rewind shows a transcript of the last 15 seconds of speech when you double-press the Digital Crown. Siri Recap goes further: it listens in the background and writes AI summaries of your conversations through the day. Both are opt-in for the wearer, audio is processed inside isolated Secure Exclaves on the watch and iPhone and deleted after processing, and Apple says none of it trains its models.

On December 14, Apple held both out of the public release. "We are delaying the public release of Siri Recap and Live Rewind while we continue to refine them and address feedback from customers and the broader community," the company said. They remain in the developer and public betas, with no new date.

![Timeline of the delayed Apple Watch listening features: announced in September 2026 with Watch Series 12 and Ultra 4, a 404 Media cafe test in early December captured strangers' conversations, New Hampshire's privacy unit began reviewing and contacted Apple on December 7, and watchOS 27.3 shipped without the features on December 14 with no new date](/assets/img/posts/siri-ai-watch-delay-timeline.svg)
*From headline feature to held release in one week of December. Dates from Apple statements and 404 Media reporting.*

The reason is not hard to find. [404 Media's Joseph Cox tested Siri Recap in a coffee shop](https://www.404media.co/apple-watch-siri-recap-live-rewind-delayed-privacy/) and got summaries of conversations he was not part of: strangers' holiday plans, what a group of friends had done while drunk, the city where someone's girlfriend's family lived. The people talking had no idea, because Siri Recap gives the room no visual or auditory signal at all. Live Rewind at least plays a short chime, though testers found it easy to miss in a busy cafe. On December 7, New Hampshire's Department of Justice Data Privacy Unit confirmed it was actively reviewing the features and had contacted Apple. New Hampshire requires the consent of all parties to intercept a conversation, and the people at the next table never consented to anything. As of December 16, no enforcement action has been announced, and "reviewing" is the accurate word.

Apple's privacy engineering protects the wearer well. It does nothing for the barista. A summary that captures a stranger's plans has taken the contents of their conversation whether or not a waveform survives, and that is the gap Apple now has to close, with a bystander signal, a narrower trigger, or a feature that only summarizes conversations the wearer is actually in. Delaying was the correct call. Shipping a note-taker that notes other people, then apologizing, would have been the other kind of launch.

## My take: update, then start small

iOS 27.3 is two updates wearing one version number. On the iPhone, Siri AI finally does work instead of describing work, and the bulk actions in Mail, Files, Photos and Calendar are the first Siri features I would build a habit around. On the Watch, Apple learned in public that an assistant which listens to everyone needs everyone's permission, or at least a design that pretends to ask.

So update, if your iPhone qualifies. Run the read-only prompts first, keep bulk requests supervised for a week, and check your iCloud+ tier before assuming the daily meter will bite. We saw the same pattern this week on the desktop, where [ChatGPT's Skydive learned to drive a Mac](/posts/chatgpt-can-now-drive-your-mac/) behind a price gate and a permission checklist. Assistants that act are here. The skill now is deciding, app by app and prompt by prompt, how much acting you actually want to delegate.

## Frequently asked questions

**Which iPhones get the new Siri AI actions?**

iOS 27.3 is free for iPhone 11 and newer, but Siri AI actions need an iPhone 15 Pro, iPhone 15 Pro Max, or any iPhone 16 model or later, with device and Siri language set to a supported language. Siri AI is still labeled beta.

**Does Siri AI work in Indonesian, or in the EU?**

Not in Indonesian. Siri AI supports 10 languages after 27.3, and Indonesian is not one of them; Apple gave no date when asked in Jakarta on December 10. In Indonesia you can use Siri AI in a supported language such as English. In the EU, Siri AI is not available on iPhone at all, though it works on Mac and Vision Pro there.

**What is Siri AI's daily limit?**

Apple confirms daily limits on server-side Siri AI requests and sells up to 2x, 5x, 10x or 20x more through iCloud+ plans, but it has not published the base number. Beta code reporting put the standard limit at 20 tokens per device per day; Apple has not confirmed that figure, and one request can use several tokens.

**What happened to Siri Recap and Live Rewind on Apple Watch?**

Apple held both out of the public watchOS 27.3 release on December 14, 2026, saying it wants to refine them and address feedback. They stay in the developer and public betas with no new date. New Hampshire's Data Privacy Unit is reviewing the features, and 404 Media's testing found summaries capturing conversations the wearer was not part of.
