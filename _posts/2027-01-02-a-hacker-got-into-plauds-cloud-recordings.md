---
title: "A Hacker Got Into Plaud's Cloud Recordings"
date: 2027-01-02 09:43:00 +0700
categories: [Security Tools]
tags:
  - plaud
  - data-breach
  - ai-recorder
  - privacy
  - cloud-storage
description: "Plaud confirmed an intruder accessed some customers' recordings, transcripts, and AI summaries in its AWS storage. It still cannot tell you which of your files were touched."
author: tomas
image:
  path: /assets/img/posts/plaud-cloud-breach-lead.svg
  alt: "Silver and black Plaud Note Pro recorders (Image: Plaud)"
og_image: /assets/og/a-hacker-got-into-plauds-cloud-recordings.png
faq:
  - q: "What did the Plaud intruder access?"
    a: "Plaud says certain recordings, transcriptions, and AI summaries belonging to a subset of its customers were accessed in a limited portion of its AWS cloud storage. It found the unauthorized activity on December 15, 2026, and confirmed on December 31 that customer files were affected. Plaud says it has no evidence so far that the data has been misused."
  - q: "How do I know if my Plaud workspace was affected?"
    a: "Plaud is emailing customers in stages from no-reply@plaud.ai, so check your inbox and spam folder, and check again over the next few days. No email yet does not mean you are clear. If you use a Team workspace, ask your workspace administrator, who Plaud says it notified directly. Plaud cannot yet show you which specific files were accessed, but says that information is coming to the Plaud app."
  - q: "Should I stop using my Plaud recorder?"
    a: "Plaud says its devices remain secure, the unauthorized access to its cloud storage has been remediated, and you can keep recording as usual. I would still turn on two-step verification, review what recordings you keep in the cloud, and delete the ones you no longer need. If you ever spoke a password or account number into a recording, change it."
  - q: "What is Plaud giving affected customers?"
    a: "Ninety days of membership at no cost. Starter users get Pro, Pro and Unlimited users get 90 more days of their current plan, and affected Team workspaces get 90 more days. Plaud calls it a gesture of goodwill. Its standard refund policy still applies."
---

A stolen password is annoying, but you can rotate it. A stolen conversation is different. You cannot un-say the thing you said in a meeting in November, and neither can the other people in the room, who never signed up for a Plaud account in the first place.

That is why I keep coming back to the ugliest sentence in [Plaud's incident notice](https://security.plaud.ai/notice). The company confirmed that an intruder accessed some customers' recordings, transcripts, and AI summaries. Then, a few paragraphs later, it admits it cannot yet tell those customers which of their files were touched. Plaud calls answering that question its top priority. Until it does, affected users cannot even work out what they need to worry about.

## What Plaud has actually confirmed

Plaud found "potential unauthorized activity in a limited portion of our AWS cloud storage" on December 15, 2026. It says it shut down the access, notified law enforcement, and hired independent cybersecurity experts, who have since confirmed the access was remediated.

Sixteen days later, on December 31, Plaud determined that files belonging to a subset of customer workspaces were affected. The data types are the whole product, basically: the audio recordings themselves, the transcriptions, and the AI summaries. What was taken varies by person, and Plaud says it has no evidence so far that any of it has been misused.

![Timeline of the Plaud breach disclosure](/assets/img/posts/plaud-cloud-breach-timeline.svg)
*Plaud found the intrusion on December 15 and confirmed customer files were accessed on December 31. (Chart: loop and stack, based on Plaud's notice)*

I want to be fair about the timeline. Sixteen days from detection to confirming which customers were hit is not outrageous for a storage investigation, and Plaud started emailing people the same day it reached that conclusion. The problem is what the notice leaves blank, which I will get to in a minute.

## Why this data is worse than a normal breach

Plaud sells little recorders, the credit-card-sized Note and Note Pro and the wearable NotePin, that capture meetings, calls, and interviews and turn them into searchable transcripts and summaries. The Note Pro costs $179, every device includes 300 transcription minutes a month, and the paid tiers run to 1,200 minutes on Pro or unlimited minutes on the top plan. The hardware is the easy part. The value, and the risk, sits in the archive building up in Plaud's cloud.

Think about what lives in that archive for the people who use these things seriously. A lawyer's client calls. A doctor's patient conversations. A journalist's source interviews. A manager's one-on-ones, including the parts where someone said the quiet thing out loud. A password database breach exposes a secret you can change. This exposes sentences, in your own voice, with names attached by the speaker labels.

And half the people exposed never chose Plaud at all. Everyone else in the room, everyone on the other end of the call, is in those files too. They get no email from no-reply@plaud.ai. They may not even know a recorder was running.

![Plaud web and app showing a synced meeting summary](/assets/img/posts/plaud-cloud-breach-app-v2.svg)
*The product is the archive: recordings sync to Plaud's cloud, where they become transcripts and summaries. (Image: Plaud)*

None of this should have been a surprise to Plaud, to its credit. The company advertises the full compliance shelf: AES-256 encryption at rest, TLS 1.2 or higher in transit, SOC 2 Type II, ISO 27001 and 27701. It also says it does not train AI models on customer data by default, which the notice repeats.

Here is the catch I wish more buyers understood. Encryption at rest protects a stolen disk. It does much less when someone gets into the storage through a path the system treats as legitimate, because the service itself has to be able to read your audio to transcribe it. Plaud does not advertise end-to-end encryption, and a cloud transcription service mostly cannot: the cloud is where the transcript gets made. So the real security question was never the cipher. It was who could reach the files, and that is exactly the part Plaud has not explained.

## The three questions Plaud will not answer

![What Plaud has not disclosed about the breach](/assets/img/posts/plaud-cloud-breach-unknowns.svg)
*Customer count, entry point, and whether files were copied are all still undisclosed. (Chart: loop and stack)*

Plaud says it has more than 3 million users worldwide. How many of them are in the affected subset? [The Verge asked](https://www.theverge.com/tech/1064085/plaud-data-breach-december-2026-ai-recorder), and spokesperson Stella Hall declined to give a number. Plaud also would not say how long the intruder had access before December 15, or what was done with the files. "Accessed" is the word in the notice. Whether files were copied out is unstated.

One line in the FAQ deserves a raised eyebrow. Plaud says it added security measures "to further defend against these increasingly common AI-driven attacks." That may just be boilerplate. Plaud has not said AI played any role in this intrusion, and I would not read it as a hint either way. But dropping that phrase into a notice that withholds the entry point is, at best, sloppy.

Then there is the goodwill gesture: 90 days of membership free for affected customers, Pro for Starter users and an extension for everyone else. I understand why companies do this. I also think offering three months of the service whose cloud just leaked your meetings is a tone problem Plaud should have caught. The refund policy, the notice adds, continues to apply as standard. Cold comfort if your client calls were in the subset.

## What I would do if I used Plaud

First, find out where you stand, and be patient about it. Plaud is emailing customers in stages from no-reply@plaud.ai, and it says plainly that no email yet does not tell you whether your workspace was affected. Check spam. Team workspace users should ask their admin, who Plaud says was notified directly. And expect phishing: Plaud says it will never ask for your password, a verification code, or full payment details, so type security.plaud.ai/notice yourself instead of clicking links in messages about the breach.

Second, turn on two-step verification in your account settings. It is free, every individual account can enable it, and depending on your app version you may get an authenticator app option. This would not have stopped a storage intrusion, but it closes the easiest second act, someone walking into your account with a reused password while you are distracted by the first incident.

Third, audit the archive like an attacker would. Scroll your recordings and ask what a stranger would learn. If you ever read a password, a card number, or an account detail aloud near the device, rotate it now rather than waiting for the file list. Tell the people you record regularly what happened; they are in this too, and hearing it from you beats hearing it from a headline. Then delete the recordings you no longer need. Every file you keep in a cloud archive is a file a future incident can reach, and "unlimited cloud storage" is a feature that cuts both ways.

When Plaud's promised file list lands in the app, check it against your memory of what those conversations contained. That list, not the 90 free days, is the thing that decides whether this was a scare or a real problem for you.

I am not telling anyone to throw their Note Pro in a drawer. Plaud says the devices themselves remain secure and the cloud access is remediated, and I have no evidence to contradict that. But this breach is a clean demonstration of the trade every AI recorder makes on your behalf: the convenience is real, and so is the archive. Record like the transcript could someday be read by someone you did not invite. Because now we know it can.

## Frequently asked questions

**What did the Plaud intruder access?**

Plaud says certain recordings, transcriptions, and AI summaries belonging to a subset of its customers were accessed in a limited portion of its AWS cloud storage. It found the unauthorized activity on December 15, 2026, and confirmed on December 31 that customer files were affected. Plaud says it has no evidence so far that the data has been misused.

**How do I know if my Plaud workspace was affected?**

Plaud is emailing customers in stages from no-reply@plaud.ai, so check your inbox and spam folder, and check again over the next few days. No email yet does not mean you are clear. If you use a Team workspace, ask your workspace administrator, who Plaud says it notified directly. Plaud cannot yet show you which specific files were accessed, but says that information is coming to the Plaud app.

**Should I stop using my Plaud recorder?**

Plaud says its devices remain secure, the unauthorized access to its cloud storage has been remediated, and you can keep recording as usual. I would still turn on two-step verification, review what recordings you keep in the cloud, and delete the ones you no longer need. If you ever spoke a password or account number into a recording, change it.

**What is Plaud giving affected customers?**

Ninety days of membership at no cost. Starter users get Pro, Pro and Unlimited users get 90 more days of their current plan, and affected Team workspaces get 90 more days. Plaud calls it a gesture of goodwill. Its standard refund policy still applies.
