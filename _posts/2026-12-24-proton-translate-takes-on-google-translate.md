---
title: "Proton Translate Takes On Google Translate"
date: 2026-12-24 20:08:05 +0700
categories: [Software]
tags:
  - proton-translate
  - google-translate
  - translation
  - privacy
  - lumo
description: "Proton Translate is free in 75 languages with no account and no server logs. I like the pitch, with one honest catch about what private means here."
author: daniel
image:
  path: /assets/img/posts/proton-translate-documents-lead.svg
  alt: "Proton Translate's document upload screen, listing PDF, DOCX, PPTX, TXT, Markdown, subtitles and CSV (Image: Proton)"
og_image: /assets/og/proton-translate-takes-on-google-translate.png
faq:
  - q: "Is Proton Translate free?"
    a: "Yes. You can translate up to 2,000 characters at a time on the web without an account. A free Proton account raises that to 5,000 characters, and any paid Proton plan raises it to 10,000. Rate limits apply on top of those caps."
  - q: "Is Proton Translate really private?"
    a: "Mostly, with a caveat worth understanding. Your browser encrypts what you submit, Proton keeps no server-side logs and does not train AI models on your content, and the work runs on its own infrastructure in Switzerland and Europe. But Proton's servers still have to decrypt your text briefly to translate it, so the protection rests on Proton's no-logs policy and Swiss law rather than on encryption that keeps the provider blind."
  - q: "How many languages does Proton Translate support?"
    a: "75 languages, across text, images, documents and dictation. That is far fewer than Google Translate, which covers around 249 languages and varieties, so check your language pair before you rely on it."
  - q: "Is there a Proton Translate app?"
    a: "Not yet. It is web only at launch, at translate.proton.me. Proton says it may build dedicated mobile apps if there is enough interest."
---

I have pasted things into Google Translate that I probably should not have. A contract clause. A landlord's message with my address in it. Once, half a medical letter, because I wanted the gist before I called anyone. That is the exact habit [Proton Translate](https://proton.me/blog/proton-translate), launched on 21 December, is built to break, and on first read I think it mostly succeeds. My verdict up front: for anything sensitive, this is now the translator I would open first. For everything else, Google still wins on breadth, and it is not close.

The basics are generous. Proton Translate covers 75 languages across text, images, documents and dictation, runs on the web at translate.proton.me, and needs no account for up to 2,000 characters at a time. Sign in with a free Proton account and the cap rises to 5,000 characters; any paid Proton plan gets 10,000. Rate limits sit on top of those numbers, so treat them as per-translation ceilings rather than a promise of unlimited bulk work.

## Documents are where it earns its keep

Plenty of translators handle a pasted paragraph. Fewer handle the file you actually received. Proton Translate takes photos, PDFs, Word documents and PowerPoint decks, and the upload screen also lists TXT, Markdown, subtitles and CSV. It shows the original and the translation side by side in the original layout, and for longer documents it spots recurring terms and translates them consistently throughout, which is the kind of detail that matters when a contract uses one defined term forty times.

![Proton Translate Careful mode toggle, described as taking a bit longer but making fewer mistakes](/assets/img/posts/proton-translate-careful-mode.svg)
*Careful mode trades speed for accuracy on complex passages. (Image: Proton)*

There is also a Careful mode. Turn it on and Lumo, Proton's AI assistant that powers the service, takes more time over the text before answering. Proton says that helps on complex passages. I cannot verify the quality claim from a launch post, but the tradeoff itself is honest, and it is the right knob to offer when the alternative is a fast, confident mistranslation of a termination clause.

The style controls are the other feature I keep coming back to. You can pick natural or literal translation, set the formality level, choose gender preferences where the target language needs them, and add a line of context about who you are writing to. Proton's own example is asking a landlord about the heating for the third time, politely but firmer. Anyone who has sent a message that came out sounding like a legal threat, or a love letter, in a language they barely speak will recognise the value.

![Proton Translate style panel with natural or literal type, formality levels, gender preferences and a context field](/assets/img/posts/proton-translate-style-controls.svg)
*Formality, gender preferences and a context note, all things Google Translate mostly guesses at. (Image: Proton)*

## Private, yes. Blind, no.

Here is the part to read slowly, because Proton's marketing leans hard on the word private and the reality is good without being magic.

Your browser encrypts what you submit before it leaves your device. The result comes back encrypted and your browser decrypts it. For documents, your browser also rebuilds the translated text into the original layout, and Proton says contents are kept in memory during the session rather than written to disk. It keeps no server-side logs of your requests, does not collect or store your data to train AI models, and runs everything on Lumo infrastructure in Switzerland and Europe under Swiss privacy law.

The catch, which [TechCrunch flagged on launch day](https://techcrunch.com/2026/12/21/proton-takes-on-google-translate-with-a-privacy-focused-translation-service/), is that Proton's server still has to decrypt your text for a moment in order to translate it. That is unavoidable for a server-side AI translator, and it means this is not the zero-access model Proton uses for stored email, where the company holds ciphertext it cannot read. Your protection here is a no-logs, no-training promise from a company with a decent track record, backed by Swiss law. That is a real improvement over handing a lease to an advertising company. It is still trust, not math, and Proton's own description of the flow makes that clear if you read past the headline.

For most of us that trade is fine. If your threat model includes Proton itself being compelled or compromised at the exact moment you translate, no cloud translator passes, and you want an offline tool instead.

## The quality claim, and what Google still does better

Proton says it ran a blind test against Google Translate across 13 language pairs and 187 head-to-head comparisons, with participants scoring each output from 1 to 5 without knowing the source. Proton's translations were preferred 52.7% of the time, Google's 19.9%, with 27.4% ties. Preferred more than twice as often sounds great, and it may even be true. It is also Proton's own test, on language pairs Proton chose, with no independent replication yet. I would file it under promising rather than proven, and I would test your own language pair with a paragraph you already understand before trusting it with one you do not.

![Proton's blind test chart: 52.7 percent of comparisons favored Proton Translate, 27.4 percent tied, 19.9 percent favored Google Translate](/assets/img/posts/proton-translate-blind-test.svg)
*Proton's own blind test, 187 comparisons across 13 language pairs. Encouraging, self-reported. (Image: Proton)*

Breadth is where Google walks away with it. Google Translate covers around 249 languages and varieties; Proton covers 75 and has not published the full list in its launch post, so check the language menu for yours. Google also has mature mobile apps, camera translation, conversation mode and offline packs. Proton Translate is web only for now, with mobile apps a maybe if enough people ask. If you are standing in a train station abroad pointing your phone at a sign, Proton is simply not in that fight yet.

## The API is the quiet threat

The consumer tool got the headlines, but developers may be where this bites. The Proton Translate API costs five credits per million characters, drawn from the same balance as the Lumo API, and Proton puts that at $5 of credit per million characters. Google Cloud Translation's basic model charges $20 per million after the first 500,000 free each month. Just as important, Proton made its API compatible with both the Google Translate v2 and DeepL interfaces, so an existing integration mostly changes its endpoint and key. Cheaper, private by policy, and a small migration is a combination that gets support tickets translated in Proton's favour. One friction point: API access rides on plans that include the Lumo API, so the $5 headline is not quite a standalone signup.

## Who should switch

If you translate leases, contracts, bank letters, medical results, work documents or anything you would rather not feed an ad platform, use Proton Translate. It is free, the document handling is genuinely thoughtful, and the privacy model, caveat included, is the strongest on offer from a big-name translator. If you need a rare language, offline use, camera translation or an app on your phone, stay with Google and do not feel guilty about it.

I will keep both bookmarked. Google for the sign in the station, Proton for the letter I would not want read back to me. That split feels about right for where the two services actually are.

## Frequently asked questions

**Is Proton Translate free?**

Yes. You can translate up to 2,000 characters at a time on the web without an account. A free Proton account raises that to 5,000 characters, and any paid Proton plan raises it to 10,000. Rate limits apply on top of those caps.

**Is Proton Translate really private?**

Mostly, with a caveat worth understanding. Your browser encrypts what you submit, Proton keeps no server-side logs and does not train AI models on your content, and the work runs on its own infrastructure in Switzerland and Europe. But Proton's servers still have to decrypt your text briefly to translate it, so the protection rests on Proton's no-logs policy and Swiss law rather than on encryption that keeps the provider blind.

**How many languages does Proton Translate support?**

75 languages, across text, images, documents and dictation. That is far fewer than Google Translate, which covers around 249 languages and varieties, so check your language pair before you rely on it.

**Is there a Proton Translate app?**

Not yet. It is web only at launch, at translate.proton.me. Proton says it may build dedicated mobile apps if there is enough interest.
