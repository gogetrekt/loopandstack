---
title: "WhatsApp Logs 198 Fields About One Chat"
date: 2027-01-01 15:11:00 +0700
categories: [Mobile, Security Tools]
tags:
  - whatsapp
  - metadata
  - privacy
  - macos
  - end-to-end-encryption
description: "A teardown of WhatsApp for Mac found a 198-field analytics record for a single chat. The encryption holds, the main record is off by default, and the counting around your messages is still worth understanding."
author: marcus
image:
  path: /assets/img/posts/whatsapp-198-fields-lead.svg
  alt: "A WhatsApp chat beside a tally panel: 198 fields in one analytics record, profile views, expired unread messages, and a note that the main record is off by default (Chart: loop and stack, based on Symbolic Software's teardown)"
og_image: /assets/og/whatsapp-logs-198-fields-about-one-chat.png
faq:
  - q: "Does this mean WhatsApp can read my messages?"
    a: "No. Symbolic Software says it found no break in WhatsApp's end-to-end encryption. The 198 fields count activity around a chat, such as messages sent and received, profile views, and disappearing messages that expired unread. The record does not need message text."
  - q: "Is the 198-field record turned on for me?"
    a: "Nobody has shown that. The record is gated behind a flag called whatsapp_user_interaction_logging_enabled, and Symbolic Software's own catalog says that flag defaults to off. The teardown does not say who can change it or whether it has been enabled for any account."
  - q: "Was this tested on phones too?"
    a: "No. The teardown covers WhatsApp for Mac version 27.1.19 only. It does not establish what the iPhone or Android apps log."
  - q: "Can I turn this logging off?"
    a: "There is no documented switch for it. One related setting does help: turning off read receipts makes the code Symbolic traced skip its calculation of how long messages sat unread. For genuinely sensitive conversations, a messenger that collects less metadata is the stronger answer."
---

WhatsApp still cannot read your messages, as far as anyone has shown. It can, in code at least, keep a remarkably detailed tally of what you do around them.

That is my read of the [teardown Symbolic Software published on December 30](https://symbolic.software/blog/2026-12-30-whatsapp/). The Paris cryptography consultancy reverse engineered WhatsApp for Mac version 27.1.19 and found one analytics record with 198 fields devoted to a single conversation. I think the finding matters. I also think the scariest version of the headline skips two facts the researchers' own catalog contains: the main record is switched off by default, and nobody has shown it being uploaded for a real user.

Both things can be true. The counting is real code. The mass collection is unproven.

## Two chats, same count, different relationship

Symbolic's cleanest demonstration uses two fictional chats. Both received 12 messages and sent 5. If all WhatsApp knew was volume, they would look identical.

In the second chat, you added the person to your contacts after the conversation began, opened their profile three times, opened two View Once items, and let two disappearing messages expire unread. The record can hold all of that. It also has room for reactions, replies, pinned or archived state, and, in a one-to-one chat, which of you turned on Advanced Chat Privacy.

![Chat A and Chat B with identical message counts, separated by profile views, View Once opens, expired unread messages, and a contact added mid-chat](/assets/img/posts/whatsapp-198-fields-chat-a-b.svg)
*The test inputs were fictional. The fields they filled are in the shipped Mac app. (Chart: loop and stack)*

That last one gets me. Advanced Chat Privacy exists to stop people in a chat exporting it or auto-saving its media. The app can still note who switched it on, in the same record as your profile visits. Privacy features that generate their own telemetry are a special kind of awkward.

The disappearing-message coverage is not a rounding error either. Symbolic counted 40 counters across five timers, two message types, and four outcomes. Send someone ten messages on a seven-day timer, they read two, and after the rest vanish the record can still show eight expired unread. The messages are gone. The count of your indifference survives.

## The small moments are the point

The 198-field record is the headline, but the surrounding logs are where I started feeling genuinely uneasy, because they capture hesitation.

The Mac app has separate events for starting to type a reply and clearing the compose box, `text_message_typing_start` and `text_message_cleared`. Neither includes the words. Symbolic could not verify whether either event reaches WhatsApp's servers, and clearing a box does not prove you abandoned the reply. Still, "typed something, thought better of it" is a human moment I did not expect an analytics schema to have a slot for.

Voice notes get measured too. While you record, the app can log your average speech volume and the background noise separately, count pauses, and count how often you replay or seek through the draft. A separate record shows what fraction of a received voice note you played, capped at 100 percent even if you listen twice. Trying to screenshot a View Once photo can produce a record with the chat ID, media type, and whether the attempt was blocked, though Symbolic could not confirm which capture methods trigger it on a Mac.

Locked Chats is similar. Hide the folder behind a secret code and the daily report can still say you hid it, how many chats it holds, and how often you opened it. Not the code, not the names. Just the shape of the secret.

## One ID ties the logs together

Individual counters look harmless in isolation. The correlation risk comes from a shared identifier. Seven reporting routines can use the same monthly chat ID, `thread_id`, covering chat activity, calls, notifications, blocks and reports, Meta AI, business chats, and safety warnings.

![Seven WhatsApp reports, chat activity, calls, notifications, blocks and reports, Meta AI, business chats, and safety warnings, sharing one monthly thread_id](/assets/img/posts/whatsapp-198-fields-seven-reports.svg)
*Symbolic tested each report separately. Whether WhatsApp combines them server-side is unobserved. (Chart: loop and stack)*

So a chat with three declined calls and two missed ones could, in principle, be matched to a separate record showing you blocked that person. The counts cannot establish which came first. Symbolic tested each report separately with fictional identifiers and did not observe server-side combining, so treat that as capability, not observed practice.

The wider catalog is big: 920 WhatsApp Analytics records and 323 Swift logging calls in the Mac binary, with 185 inputs tested individually using fictional data. Four local tables on the Mac can also store first and last message times per contact, call totals, and per-person activity inside groups. Symbolic found no evidence those individual rows are uploaded, only a daily flag for whether the calculation finished.

## The off switch nobody put in the headline

Here is the part that changes the temperature. The 198-field record, `thread_interaction_data_core_consumer`, is gated behind `whatsapp_user_interaction_logging_enabled`, and the catalog notes say it defaults to off. Six other logs sit behind the same flag, including the calls, notifications, and block reports above.

![Evidence check: the record exists and worked with fictional inputs, but it is off by default, no upload was shown, and no encryption break was found](/assets/img/posts/whatsapp-198-fields-evidence.svg)
*Capability is proven. Collection from you, today, is not. (Chart: loop and stack)*

A default is not a promise. The catalog does not say who flips that flag, and other WhatsApp logging, like notification sampling at 1 in 10,000, can be overridden remotely according to Symbolic. But "the code can record 198 fields" and "Meta receives 198 fields about your chat" are different claims, and only the first one has evidence behind it. I found no public response from WhatsApp or Meta when I checked on January 1, which is a shame, because one sentence about that flag would settle most of this.

WhatsApp's privacy policy covers the general territory in broad language: it collects information about your activity, including how you interact with others and the time, frequency, and duration of your activities and interactions. Profile visits, cleared drafts, and background noise during a voice note are not mentioned. That gap between the policy's nouns and the schema's fields is, to me, the actual story.

## What I would actually do

Not delete WhatsApp. My family group is not moving, and yours probably is not either. But a few things are worth doing.

Turn off read receipts if the reading-speed part bothers you. With receipts on, WhatsApp can bucket how long messages sat unread before you opened them. The code Symbolic traced skips that calculation when receipts are off, which makes it the one setting in this whole teardown tied to measurably less logging.

Stop expecting the privacy extras to hide you from WhatsApp itself. Locked Chats and Advanced Chat Privacy protect you from people near your phone and people in the chat. The app can still log that you use them.

And for the conversations where the relationship itself is the sensitive part, a source, a lawyer, someone leaving a bad situation, use a messenger built to collect less metadata. Encryption protects what you said. This teardown is a reminder that how often, how fast, and how hesitantly you said it is a separate question, and WhatsApp's Mac app has 198 slots ready for the answer, even if the switch is off today.

## Frequently asked questions

**Does this mean WhatsApp can read my messages?**

No. Symbolic Software says it found no break in WhatsApp's end-to-end encryption. The 198 fields count activity around a chat, such as messages sent and received, profile views, and disappearing messages that expired unread. The record does not need message text.

**Is the 198-field record turned on for me?**

Nobody has shown that. The record is gated behind a flag called whatsapp_user_interaction_logging_enabled, and Symbolic Software's own catalog says that flag defaults to off. The teardown does not say who can change it or whether it has been enabled for any account.

**Was this tested on phones too?**

No. The teardown covers WhatsApp for Mac version 27.1.19 only. It does not establish what the iPhone or Android apps log.

**Can I turn this logging off?**

There is no documented switch for it. One related setting does help: turning off read receipts makes the code Symbolic traced skip its calculation of how long messages sat unread. For genuinely sensitive conversations, a messenger that collects less metadata is the stronger answer.
