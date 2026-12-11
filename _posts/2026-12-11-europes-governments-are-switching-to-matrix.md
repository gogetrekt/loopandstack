---
title: "Europe's Governments Are Switching to Matrix"
date: 2026-12-11 14:30:00 +0700
categories: [Networking]
tags: [matrix, element, tchap, digital-sovereignty, messaging, encryption, europe]
description: "Sweden just recommended Matrix for all 41 of its government agencies. France, Germany, and the European Commission are already running it. The point is the protocol, not the app."
author: elena
image:
  path: /assets/img/posts/europes-governments-switching-to-matrix-lead.svg
  alt: "The Element chat app, the Matrix client most European governments run on their own servers (Screenshot: Matrix.org)"
og_image: /assets/og/europes-governments-switching-to-matrix.png
faq:
  - q: "What is Matrix?"
    a: "Matrix is an open standard for decentralised messaging, looked after by the non-profit Matrix.org Foundation. Anyone can run a server, and servers talk to each other, so it works more like email than like WhatsApp: no single company owns the network."
  - q: "Can a French civil servant on Tchap message a German soldier on BwMessenger?"
    a: "Technically yes. Both apps speak Matrix, so federation between them is possible without either side switching software. In practice, cross-border federation between government deployments is still being switched on; the Malmö demo in October 2026 proved it works, but it was a proof of concept, not a production network yet."
  - q: "Is Matrix replacing Microsoft Teams in government?"
    a: "Not yet, and probably not outright. Governments are running Matrix alongside Teams for sensitive internal communication. Replacing Teams completely is expensive, slow, and unpopular with staff who are used to it, so expect the two to coexist for years."
  - q: "Is Matrix actually secure after the Tchap breach?"
    a: "The June 2026 Tchap breach came through a hijacked user account, not broken encryption. Private chats stayed encrypted; the attacker could only read public rooms, which were never encrypted in the first place. The lesson is about account security and what belongs in a public room, not about the protocol failing."
---

On 4 December, Sweden did something no European government had done quite this plainly before. The steering committee of eSam, the programme that coordinates digital work across 41 Swedish government agencies, recommended that every member use and promote Matrix as the open standard for chat between agencies. Not a specific app. Not a vendor. A protocol.

I have watched governments announce their own WhatsApp replacements for years, and most of them quietly died in a pilot. This one feels different, and the reason is in that sentence. Sweden picked a language its agencies can all speak, not a product they all have to buy.

## Protocol, not product

Federation is the whole idea, and it is simpler than it sounds. Separate servers, run by separate organisations, can talk to each other. It works like email: you can use Gmail and still message someone on Proton Mail. Matrix is that, for chat, voice, and video, with end-to-end encryption on private conversations.

Sweden did not rush this. Its agencies have used Matrix since 2022, led by the Social Insurance Agency, Försäkringskassan. In January 2026, eSam published a report arguing the public sector should agree on a protocol rather than a product. In May, Försäkringskassan and the Transport Administration, Trafikverket, went live with Matrix federation between them. One ran Element, the other Rocket.Chat. Different software, same conversation. That pilot is what turned into the December recommendation.

Peter Haglind, CIO at Försäkringskassan, put it the way a civil servant would: with Matrix as a common standard, authorities gain greater freedom to choose solutions based on their own needs. Translation: nobody has to rip out what they already bought.

The motive is not hard to see. Every one of these deployments runs on servers the government itself controls, in its own country, under its own law. No US company in the middle, no foreign court order reaching the data, no single vendor that can switch the service off. After a year in which Washington's politics made European capitals nervous about exactly that kind of dependence, "sovereignty" stopped being a conference word and started being a procurement requirement.

## France got there first

France has been running its Matrix messenger, Tchap, since 2018. It was built by DINUM, the interministerial digital directorate, together with the cybersecurity agency ANSSI. It now counts more than 825,000 registered users and over 300,000 monthly users across ministries and public bodies.

Paris stopped treating it as optional this year. A prime ministerial circular in July 2025 asked for Tchap to be rolled out widely across the public sector, and weeks later the government told civil servants to stop using foreign messaging apps for work. Tchap is the replacement. For a country that size, that is not a pilot anymore. It is infrastructure.

![Tchap running on phones, the French government's Matrix-based messenger for civil servants](/assets/img/posts/europes-governments-switching-to-matrix-tchap.svg){: width="350" }
*Tchap on phones (Image: Element)*

## Germany runs two of them

Germany's armed forces use BwMessenger, built by their IT provider BWI together with Element, the company founded by Matrix's creators. It has more than 100,000 active users, and the Bundeswehr has said plainly that commercial apps like Signal, WhatsApp, or Telegram are not suitable for military use. A civilian variant, BundesMessenger, followed in December 2023 for federal, state, and local authorities.

Then there is healthcare. TI-Messenger, also Matrix-based, connects more than 150,000 organisations in the German health sector, and Austria is adopting it too. And the state of Schleswig-Holstein is already well into moving its administration off Microsoft software and onto open source. Different projects, different buyers, same protocol underneath.

![BwMessenger on a tablet, the Bundeswehr's Matrix-based messenger](/assets/img/posts/europes-governments-switching-to-matrix-bwmessenger.svg){: width="350" }
*BwMessenger on a tablet (Image: BWI)*

The list keeps going. The European Commission took Matrix from a proof of concept in December 2025 to a self-hosted messenger on every Commission laptop, serving more than 40,000 staff. Luxembourg built Luxchat, which now has about 14,000 users across schools, national government, and municipalities. NATO has been scaling up NI2CE, a Matrix-based messenger, as an alternative to WhatsApp and Signal for operational communication. Element, the vendor, claims more than 35 governments now run Matrix-based systems and over 200 million people use Matrix-based communications worldwide. Those are Element's numbers, so take the roundness with a grain of salt, but the direction is not in doubt.

## Five governments, one chat room

The moment that made me take this seriously happened in Malmö in October. At The Matrix Conference 2026, civil servants from 15 nations took the stage, and five institutions ran a live federation demo: France's DINUM on Tchap, NATO's Allied Command Transformation, the European Commission, Sweden's Försäkringskassan, and Schleswig-Holstein. Each ran its own stack, one on France's in-house build, one on a different client entirely, and they messaged each other in one conversation.

![A session at The Matrix Conference in Malmö, October 2026](/assets/img/posts/europes-governments-switching-to-matrix-conference.svg){: width="350" }
*A session at The Matrix Conference in Malmö, October 2026 (Photo: The Matrix Conference)*

Element calls it the world's first cross-border government federation demo. Fair enough as a label, but keep it in proportion. As Computerworld noted, it was a proof of concept in demo environments, not a production network carrying real government traffic. The demo proves the plumbing works. It does not prove the politics and procurement will follow.

## The part nobody should skip

Sovereignty is not the same as invulnerability, and France learned that in June. Attackers hijacked a Tchap account, and ANSSI spotted the intrusion on 7 June. The attacker later claimed to have talked a legitimate user into handing over access. DINUM said 73,467 of Tchap's 825,000-plus registered users were affected, under 9 percent. The encryption was never broken. Private chats stayed private. What leaked was public rooms, which were never encrypted, plus names, email addresses, and avatars from them. DINUM notified the data protection authority, blocked the account, and reminded everyone that public rooms are not the place for sensitive information.

That is the honest shape of this story. Matrix moves the risk from a foreign company's servers to your own, and your own can still be breached through a careless account. The protocol does not fix human error. It just makes sure the failure is yours to fix, not someone else's to announce.

There is a second caveat. Matrix is not about to kill Teams. The cost and complexity of replacing it mean most organisations will run both, Matrix for the sensitive stuff, Teams for everything else. And adoption is genuinely hard: people like the apps they already use, and a government messenger that feels like homework will lose to muscle memory. NATO's own speakers at Malmö admitted as much.

Still, I think this wave is real, and the reason is boring in the best way. Governments are not betting on a startup or a single app. They are betting on an open standard that has been around since 2014, that no one company owns, and that lets each country walk away from its vendor without walking away from everyone else. That is a bet a procurement officer can defend. 2027 is when we find out whether recommendations turn into rollouts. My money is on yes, slowly, and then all at once in the places that matter.

## Frequently asked questions

**What is Matrix?**

Matrix is an open standard for decentralised messaging, looked after by the non-profit Matrix.org Foundation. Anyone can run a server, and servers talk to each other, so it works more like email than like WhatsApp: no single company owns the network.

**Can a French civil servant on Tchap message a German soldier on BwMessenger?**

Technically yes. Both apps speak Matrix, so federation between them is possible without either side switching software. In practice, cross-border federation between government deployments is still being switched on; the Malmö demo in October 2026 proved it works, but it was a proof of concept, not a production network yet.

**Is Matrix replacing Microsoft Teams in government?**

Not yet, and probably not outright. Governments are running Matrix alongside Teams for sensitive internal communication. Replacing Teams completely is expensive, slow, and unpopular with staff who are used to it, so expect the two to coexist for years.

**Is Matrix actually secure after the Tchap breach?**

The June 2026 Tchap breach came through a hijacked user account, not broken encryption. Private chats stayed encrypted; the attacker could only read public rooms, which were never encrypted in the first place. The lesson is about account security and what belongs in a public room, not about the protocol failing.
