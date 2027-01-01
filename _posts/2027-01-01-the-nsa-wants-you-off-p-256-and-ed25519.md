---
title: "The NSA Wants You Off P-256 and Ed25519"
date: 2027-01-01 20:09:00 +0700
categories: [Security Tools]
tags:
  - nsa
  - nist
  - post-quantum
  - p-256
  - ed25519
  - encryption
description: "Five US agencies told companies to move off P-256 and Ed25519, and NIST moved the cutoff from 2035 to the end of 2027. Deprecated is not broken. Here is what to do first."
author: tomas
image:
  path: /assets/img/posts/nsa-p256-ed25519-lead.svg
  alt: "NSA headquarters at Fort Meade, Maryland, photographed from the air at night (Photo: Trevor Paglen / Wikimedia Commons, CC0)"
og_image: /assets/og/the-nsa-wants-you-off-p-256-and-ed25519.png
faq:
  - q: "Is P-256 or Ed25519 broken?"
    a: "Nobody has shown that publicly. The five agencies say mathematical discoveries by US frontier AI labs pose a risk to some traditional public-key cryptography, and that their assessment has not changed since December 2, when they saw no immediate and widespread threat. They have published no method, no attack cost, and no estimate of how much weaker either curve is."
  - q: "What do deprecated and disallowed mean here?"
    a: "Deprecated means the algorithm may still be used, but NIST says to migrate off it now and assess the risk of staying. After December 31, 2027, curves under 384 bits are disallowed on their own for new signatures and new key establishment. Verifying old signatures and recomputing keys for data that is already protected stay allowed as legacy use."
  - q: "Do I need to replace my SSH key or my passkeys today?"
    a: "No. Keep using both. Your SSH session key exchange is probably already a post-quantum hybrid, and passkeys on P-256 remain far safer than passwords. The work that matters now is on the vendor and operator side: signing keys, certificate chains, and an inventory of where these curves sit. If a service offers you a replacement key type, take it then."
  - q: "What replaces P-256 and Ed25519?"
    a: "NIST names ML-KEM-768 for key establishment and ML-DSA-65 for signatures as the defaults, with SLH-DSA as another standardized signature option. Hybrid key exchange that pairs ML-KEM with a classical curve can stay in place past 2027. P-384, P-521, and RSA are only a stopgap: they are deprecated after 2028 and disallowed after 2032."
---

Five US agencies just gave the two most common key types on the internet a retirement date, and I have mixed feelings about how they did it. The migration itself is overdue. The way the deadline arrived, eight years early and with the evidence still locked in a drawer, is going to make a lot of engineers' January miserable.

On December 30, the [joint statement from ODNI, ONCD, the NSA, CISA, and NIST](https://www.nist.gov/news-events/news/usg-follow-joint-statement-post-quantum-cryptography) named the cryptography to move off first. P-256 and Ed25519 are on that list by name. The same day, [NIST rewrote its transition schedule](https://www.nist.gov/news-events/news/accelerating-cryptographic-algorithm-transition-timelines): elliptic curves smaller than 384 bits, P-256 and Ed25519 included, are deprecated now and disallowed after December 31, 2027.

Read that again if you run anything with a signing key. You have a year.

## Deprecated is not broken, and that distinction is doing real work

Nobody has published a break of P-256 or Ed25519. The agencies attribute the urgency to "mathematical discoveries by US frontier SI labs" (SI is the administration's term for AI) plus progress toward a cryptanalytically relevant quantum computer. Their assessment, they say, has not changed since December 2, when three of the same agencies said the findings did not present an immediate and widespread threat.

What changed is specificity. In December we got a warning with no algorithm names. Now we have names, an order of work, and dates. What we still do not have is a single number. No bits of security lost, no attack cost, no compute estimate. The one figure floating around, reported by the New York Times from a December 2 meeting, has Anthropic researchers putting an attack on elliptic curves at hundreds of millions to billions of dollars. That is a secondhand number about an unpublished method, so I would not budget around it. I would note what it implies if it is roughly right: at that price, certificate authority keys and other high-value signing keys are the targets worth paying for, and your personal SSH key is not.

Officials briefing reporters on December 30 added a little shape. The first three groups on the list face what one official called a fairly low-resource attack. The fourth group, ours, needs considerably more. They also said the government still trusts P-384 and P-521. That is the whole public record. It is thin, and I think the agencies know it, because the statement leans hard on prioritization advice instead of evidence.

![Timeline comparing the October plan with the December schedule](/assets/img/posts/nsa-p256-ed25519-timeline.svg)
*NIST's October report gave these curves until after 2035. The December schedule ends new use after 2027. (Chart: loop and stack, based on NIST's published dates)*

## Eight years disappeared between October and December

The speed of the schedule change is the part I keep coming back to. NIST's transition report came out on October 27. It planned to deprecate quantum-vulnerable public-key algorithms after 2030 and disallow them after 2035. Nine weeks later, the small curves are deprecated already and disallowed after 2027. RSA and the bigger curves, P-384 and up, moved too: deprecated after 2028, disallowed after 2032.

Two practical consequences fall out of that. First, NIST can move these dates again. It just proved it, twice in one quarter if you count the December 3 notice that a faster schedule was coming. A migration plan that lands exactly on December 31, 2027 is a plan with no slack, and I would not sign one.

Second, the stopgap got shorter. Swapping a P-256 signing key for a P-384 key in mid-2027 buys you an algorithm that is deprecated eighteen months later and disallowed after 2032. Sometimes that is still the right call, because the software checking your signatures may not speak ML-DSA yet. Just write the second replacement date down on the day you install the stopgap. Future you will not remember.

The new dates also supersede the guidance in SP 800-131A and IR 8547, but the revised documents themselves were not published yet when NIST posted the schedule. If your contracts or audit checklists cite those documents, anyone who opens them finds the old dates. Cite the transition pages, with the date you read them, until the documents catch up. Bureaucratic, yes. Cheaper than an audit finding.

## The list has four groups, and three of them go first

P-256 and Ed25519 are actually the least urgent item on the statement. The agencies split the work into four groups:

![The four algorithm groups the joint statement prioritizes](/assets/img/posts/nsa-p256-ed25519-groups.svg)
*Three groups are marked for immediate mitigation. The curves most of us use every day are fourth. (Chart: loop and stack, based on the December 30 joint statement)*

DSA, the deprecated Diffie-Hellman groups 22, 23, and 24 in IKE, and pairing-based cryptography are, in the agencies' words, the most vulnerable, and should be mitigated immediately. Mitigated is doing some lifting there: configure or update to approved cryptography, add compensating controls that remove the exposure, or layer protection on top until the real fix lands. Finite-field Diffie-Hellman with FIPS 186-type parameters, which covers IKE groups 23 and 24, is already disallowed outright in the new schedule. If you run IPsec VPNs and have not looked at your IKE group settings in years, that is your January, before any of the curve work.

The fourth group is prime-field elliptic curve cryptography other than P-384 and P-521, with ECDH P-256, ECDSA P-256, and Ed25519 named as examples. That wording sweeps wider than the two names in my headline. X25519 is not named, and NIST has never approved it on its own, but it sits on the same underlying curve as Ed25519. I would inventory it alongside the named two and treat it the same way outside a hybrid. Bitcoin's secp256k1 is not named either, and it fits the description just as plainly. The agencies did not mention RSA at all, which is its own quiet signal about where the discoveries bite.

Prioritization advice in the statement is sensible, for once. Same algorithm, same exposure: fix the higher-value system first. Weigh how long the data must stay confidential, which keys underpin trust and authentication, what faces the internet, and how long each change takes. That last one is the killer. Key exchange is a negotiation between two systems. Signatures have to be understood everywhere they are checked, including hardware you cannot patch.

## Where your keys actually sit

Most readers do not run a CA. You still use these curves constantly.

![Where P-256 and Ed25519 keys live, and their replacements](/assets/img/posts/nsa-p256-ed25519-where.svg)
*The replacements are standardized. The rollout is the hard part. (Chart: loop and stack)*

P-256 is the passkey curve. Apple and Google create passkeys with ES256, which is ECDSA over P-256, and every login produces a fresh signature on your device. That detail matters for the 2027 date: keeping old passkeys registered while accepting their signatures in 2028 still means relying on new P-256 signatures daily. Neither Apple nor Google had published a date for post-quantum passkeys as of mid-December. So the honest advice for users is boring. Keep your passkeys. They remain vastly better than passwords, and the replacement is your platform vendor's job, not yours. The pressure belongs on the vendors, and a federal deadline is a decent lever.

Ed25519 is your SSH key, your software signing key, and the signature scheme in several blockchains. Here the split between key exchange and signatures saves us. OpenSSH has negotiated hybrid post-quantum key exchange by default since version 10.0, and [your Git traffic over SSH is probably already covered](/posts/give-git-and-ssh-post-quantum-protection-today/). The host key and your login key are the classical remainder. OpenSSH 10.6 enabled a hybrid signature type, ssh-mldsa44-ed25519, but both ends need to support it, and major git hosts do not accept it yet. Keep your Ed25519 key. Replace it when the services you use can take the new type, not before.

Websites have an earlier, sharper date hiding inside this story. Chrome, Edge, Firefox, and Apple stop trusting public certificate chains that contain a P-256 CA key on March 15, 2027, a rule [I covered when Chrome announced it](/posts/chrome-will-stop-trusting-some-https-certificates-in-march/). That one targets the authorities above your certificate, not your own key, and it breaks sites with a full-page warning. If you run a site, March is your deadline, not December. Check the whole chain, because an RSA leaf under a P-256 intermediate still fails.

## What I would actually do with this

If you operate systems, the order writes itself. Inventory first, and record exact curve and group names, because "Diffie-Hellman, 2048 bits" no longer tells you the status of anything. Kill the three immediate groups or isolate them. Turn on hybrid key exchange wherever it is a setting rather than a project; X25519MLKEM768 and its relatives can stay past 2027, since NIST allows a disallowed algorithm as one part of an approved hybrid. Then work the signing keys, highest value first, because signatures are slow to replace and the keys that vouch for everything else are the ones worth an attacker's money.

If you are a user, do almost nothing, and do it calmly. Update your software, keep your passkeys and your SSH key, and let the vendors earn their salaries. Anyone telling you to delete keys this week is selling something.

My verdict on the agencies is split, and I am comfortable with that. Moving the deadline was probably right; the October schedule already assumed a quantum timeline I did not believe. But asking an entire industry to re-platform its trust infrastructure in a year, on evidence it cannot inspect, spends credibility the agencies may need later. Publish the order of magnitude. Even a range would let people choose between underreacting and panicking, and right now we are all just guessing with better stationery.

## Frequently asked questions

**Is P-256 or Ed25519 broken?**

Nobody has shown that publicly. The five agencies say mathematical discoveries by US frontier AI labs pose a risk to some traditional public-key cryptography, and that their assessment has not changed since December 2, when they saw no immediate and widespread threat. They have published no method, no attack cost, and no estimate of how much weaker either curve is.

**What do deprecated and disallowed mean here?**

Deprecated means the algorithm may still be used, but NIST says to migrate off it now and assess the risk of staying. After December 31, 2027, curves under 384 bits are disallowed on their own for new signatures and new key establishment. Verifying old signatures and recomputing keys for data that is already protected stay allowed as legacy use.

**Do I need to replace my SSH key or my passkeys today?**

No. Keep using both. Your SSH session key exchange is probably already a post-quantum hybrid, and passkeys on P-256 remain far safer than passwords. The work that matters now is on the vendor and operator side: signing keys, certificate chains, and an inventory of where these curves sit. If a service offers you a replacement key type, take it then.

**What replaces P-256 and Ed25519?**

NIST names ML-KEM-768 for key establishment and ML-DSA-65 for signatures as the defaults, with SLH-DSA as another standardized signature option. Hybrid key exchange that pairs ML-KEM with a classical curve can stay in place past 2027. P-384, P-521, and RSA are only a stopgap: they are deprecated after 2028 and disallowed after 2032.
