---
title: "Chrome Will Stop Trusting Some HTTPS Certificates in March"
date: 2026-12-06 09:12:00 +0700
categories: [Security Tools]
tags: [chrome, https, tls, p-256, certificates, post-quantum]
description: "Chrome will stop trusting certificate authority keys that use ECDSA P-256 on March 15, 2027. Your own certificate can be perfectly valid and your site can still break. Here is what changes and what to check."
author: tomas
image:
  path: /assets/img/posts/chrome-p256-lead.svg
  alt: "A laptop showing Google in Chrome, with the padlock visible in the address bar (Photo: Firmbee.com / Unsplash)"
og_image: /assets/og/chrome-will-stop-trusting-some-https-certificates-in-march.png
mermaid: true
faq:
  - q: "Will my website break on March 15, 2027?"
    a: "Only if its certificate chain includes a certificate authority key using ECDSA P-256. Your own certificate key does not matter for this rule. Check the chain in Chrome's certificate viewer or with OpenSSL, and if any CA above your certificate uses P-256, get a replacement from a CA that does not before March 15, 2027."
  - q: "Is P-256 broken?"
    a: "Nobody has confirmed that publicly. Google has not said P-256 is broken, and neither has the NSA. Cryptographer Filippo Valsorda reads the NSA's December 2 advisory as implying 256-bit elliptic curves are likely broken or much weaker than thought, and Bruce Schneier wrote that a reliable source told him ECC P-256 had been broken, with the caveat that he does not know the technical details. Those are informed readings, not confirmations."
  - q: "Does this affect my own certificate's key?"
    a: "No, not under this rule. A site certificate with a P-256 key keeps working as long as no CA certificate in its chain uses P-256. Google still encourages operators to move their own server keys off P-256 and to enable hybrid X25519MLKEM768 key agreement, and Chrome warns the rule could later extend to subscriber certificates."
  - q: "What should I do before March 15, 2027?"
    a: "Check every certificate chain you are responsible for, including the ones your host or CDN manages. If a chain includes a P-256 CA key, ask your CA or hosting provider for a replacement on a clean chain. Watch December 15, 2026: a 90-day certificate issued from a P-256 CA on or after that date will still be valid on March 15 and will stop working in Chrome before it expires."
---

On March 15, 2027, Chrome will stop trusting a whole class of keys that vouch for websites, and the interesting part is not the date. It is what Google refused to say about why.

Google's Chrome Security Team [announced the change on December 3](https://blog.google/security/keeping-https-connections-safe-in-chrome/): as of March 15, 2027, Chrome intends to stop trusting certification authority keys that use ECDSA P-256, also called secp256r1. After that date, Chrome will show a full-page warning to anyone visiting a site whose certificate chain includes one of those keys. The Chrome Root Program, the team that decides which authorities Chrome trusts, [put the details in a notice to certificate authorities the same day](https://groups.google.com/a/ccadb.org/g/public/c/E4M_IG6VT_o): enforcement starts at 00:00 UTC on March 15, 2027, in Chrome 164 and later. Chrome 164 is scheduled to reach stable on March 2, 2027, so the browser carrying the rule will already be on most machines when the switch flips.

If you run a website, the deadline is real and the fix is a replacement certificate. If you only browse, there is nothing to do except understand what that warning will mean when you see it in March.

## Your certificate can be fine and your site can still break

This is the part that catches people, because the rule does not look at your certificate. It looks at the chain above it.

When Chrome loads your site over HTTPS, it follows signatures from your certificate up through an intermediate authority to a root it trusts. Chrome's rule targets the keys of the authorities along that chain, not your key. A root or intermediate with a P-256 key breaks the chain even if your own certificate uses RSA and does not expire until 2028. The date your certificate was issued does not save it either. The notice is explicit: the change applies to all certificates regardless of when they were issued or when they expire, and a certificate issued before the date will stop working on that date.

```mermaid
flowchart TD
    A["Root CA key<br/>ECDSA P-256"] --> B["Intermediate CA key<br/>ECDSA P-256"]
    B --> C["Your site certificate<br/>RSA key, valid until 2028"]
    C --> D["Chrome 164<br/>full-page warning"]
```

The fix is equally specific. A replacement certificate must come from a CA whose chain contains no P-256 CA key, ideally one that follows the NSA's CNSA 1.0 algorithm suite. Chrome recommends P-384 or RSA with at least 3,072-bit keys. Your own P-256 leaf key is outside the rule for now: it keeps working as long as the authorities above it are clean, though Google strongly encourages moving your own server keys off P-256 too, and enabling hybrid X25519MLKEM768 key agreement so traffic stays safe from harvest-now-decrypt-later attacks.

## How big is this, really

Bigger than a single bad CA, smaller than the end of the web. As of December 2, about 330 subordinate CA certificates trusted by Chrome for TLS used a P-256 key, as did 3 roots in the Chrome Root Store. They belong to 8 CA owners and account for about a quarter of unexpired TLS certificates trusted by Chrome. Independent researcher Ryan Hurst, who founded Google Trust Services, counted the three P-256 roots as Amazon Root CA 3, GlobalSign ECC Root CA - R4, and e-Szigno Root CA 2017.

That sounds like a quarter of the web breaking in March. It is not. More than 99 percent of those certificates were already due to expire before March 15, 2027, so a 90-day certificate renews itself out of the problem, as long as the CA has switched its default chain by then.

![Rows of server racks in CERN's data centre](/assets/img/posts/chrome-p256-datacenter.svg){: width="350" }
*CERN's data centre in Geneva. Certificate authorities are infrastructure, and this change rebuilds part of it. (Photo: Hugovanmeijeren / Wikimedia Commons)*

The sites at real risk are the ones with long-lived certificates, certificates installed by hand, devices that pin an intermediate or ship a chain file, and renewal clients told to prefer a particular chain. Those are exactly the setups where nobody is watching the calendar.

There is also a trap date before March. A 90-day certificate issued from a P-256 CA on or after December 15, 2026 will still be valid on March 15, 2027, and will stop working in Chrome before it expires.

Google is not exempt from its own rule, which I think is the detail that tells you how seriously to take the deadline. Google Trust Services said the same day that its current ECDSA issuing intermediates use P-256 keys. It will temporarily stop issuing ECDSA certificates until new P-384 intermediates are ready, and it has made its RSA chain the default for automated issuance in the meantime. BleepingComputer found Google, Cloudflare, OpenAI, ChatGPT, xAI, Grok, Anthropic's API, and the FBI all chaining through P-256 CAs today. If Google has to rebuild its own issuing chain in 100 days, your host probably has work to do too.

Chrome has done this kind of thing before. In May 2025 it distrusted new certificates from Chunghwa Telecom and NetLock after a pattern of compliance failures, enforced from Chrome 139. The difference this time is the target: that was two named authorities, this is a key type, in every CA that uses it.

## The question Google did not answer

Google's post gives no technical reason for singling out P-256. It cites "increased urgency" in moving to post-quantum cryptography and nothing else. It does not mention AI, and its only reference to the NSA is a link to the CNSA 1.0 standard.

The timing is hard to ignore. One day earlier, on December 2, the NSA urged owners of national security systems to immediately accelerate their move to post-quantum cryptography, citing recent discoveries that AI companies had privately disclosed to the US government. A joint statement from the White House Office of the National Cyber Director, the NSA, and CISA the same day said those advances do not present an immediate and widespread threat to current cryptography. The UK's National Cyber Security Centre confirmed a discovery affecting cryptographic algorithms currently in use, and said it was separate from [Anthropic's lattice research, which I wrote about earlier this week](/posts/no-anthropic-didnt-break-rsa/). The Financial Times reported that the flaws were found by OpenAI and Anthropic and do not affect RSA, but none of that is confirmed by the companies or the agencies.

Cryptographer Filippo Valsorda read the NSA advisory the day it came out and drew the blunt conclusion: 256-bit elliptic curves, P-256 and Curve25519 included, are likely broken or significantly weaker than we thought. His reasoning is public and worth reading in full, but it is his deduction from the NSA's wording, and the NSA has not named any algorithm. On December 4, Bruce Schneier wrote that a reliable source had told him ECC P-256 had been broken, while cautioning that cryptographers define "broken" differently and that he does not know the technical details. Mozilla published its own plan hours before Google's post, and it went further than Google in plain language: it said there has been a substantial advance in classical cryptanalysis of at least one widely deployed public-key cryptosystem, and that its working assumption is that at least one such cryptosystem could now be within reach of well-resourced state actors. Mozilla named no cryptosystem either, and it announced no distrust and no date.

So here is where I land. Nobody has published an attack on P-256. Nobody official has said P-256 is broken. But three separate institutions changed their cryptography plans in the same 48 hours, and the one that gave a date picked P-256 specifically. Treat the March deadline as real and the "broken" claims as unconfirmed, and do not wait for a confirmation that may arrive as a working exploit rather than a press release.

## What to do if you run a website

The work is small for most sites and entirely the CA's job for many of them, but check rather than assume. Automated renewals only save you if your CA has already changed its default chain.

1. Check the chain. In Chrome, open your site, click the Tune icon next to the address bar, then Connection is secure, then Certificate is valid. Look at every certificate in the chain, not just your own. From a terminal, `openssl s_client -connect example.com:443 -showcerts` shows the chain, and P-256 appears as `prime256v1`. Note that servers usually do not send the root, so check that separately.
2. Ask your CA or hosting provider whether your chain includes a P-256 CA key, and what the replacement chain is. Chrome says affected operators should expect to hear from their CA, but if you manage certificates yourself, nobody is coming to tell you.
3. Replace any certificate that will still be valid on March 15, 2027 under a P-256 CA, and do it before December 15 if your certificates renew every 90 days. Test the replacement in a staging environment first, especially if anything pins an intermediate or ships a chain file.
4. While you are there, move your own server key off P-256 and enable hybrid X25519MLKEM768 key agreement. Chrome recommends both, and they protect the traffic itself rather than just the certificate chain.

One warning from the notice deserves attention: Chrome says this plan reflects what it knows today, and it may move the date earlier or restrict more algorithms and key sizes, including site certificates, with less notice than usual. P-384 and larger RSA keys are an interim step, not the destination. The destination is Merkle Tree Certificates, the post-quantum format Chrome expects to support very early in 2027. Cloudflare has moved its target for being fully post-quantum from 2029 to 2027, and says 73 percent of browser connections to its network are already post-quantum encrypted.

## What if you just browse

Nothing changes for you until March, and then only if a site you visit has not fixed its chain. If Chrome shows you a full-page certificate warning in March, it does not mean the site was hacked or your connection was intercepted. It means the site's certificate chains to an authority key Chrome no longer trusts. Do not click through it. The site's operator needs to replace the certificate, and the warning is doing its job by telling you first.

| When | What happens |
|---|---|
| December 3, 2026 | Google announces the P-256 CA distrust; CAs told to stop issuing from P-256 CAs now |
| December 15, 2026 | 90-day certificates issued from a P-256 CA from this date stay valid past March 15 and will break early |
| Early 2027 | Merkle Tree Certificates expected to become available; Let's Encrypt targets early February |
| March 2, 2027 | Chrome 164 reaches stable, carrying the enforcement |
| March 15, 2027, 00:00 UTC | Chrome stops trusting P-256 CA keys; affected sites show a full-page warning |

Chrome has been moving toward post-quantum cryptography for over a decade, and until this week the timeline always sounded like a distant problem for a future quantum computer. This announcement is the first time the browser has put a date on the calendar and a warning page behind it. The mystery is what forced the pace. The deadline is not a mystery at all.

## Frequently asked questions

**Will my website break on March 15, 2027?**
Only if its certificate chain includes a certificate authority key using ECDSA P-256. Your own certificate key does not matter for this rule. Check the chain in Chrome's certificate viewer or with OpenSSL, and if any CA above your certificate uses P-256, get a replacement from a CA that does not before March 15, 2027.

**Is P-256 broken?**
Nobody has confirmed that publicly. Google has not said P-256 is broken, and neither has the NSA. Cryptographer Filippo Valsorda reads the NSA's December 2 advisory as implying 256-bit elliptic curves are likely broken or much weaker than thought, and Bruce Schneier wrote that a reliable source told him ECC P-256 had been broken, with the caveat that he does not know the technical details. Those are informed readings, not confirmations.

**Does this affect my own certificate's key?**
No, not under this rule. A site certificate with a P-256 key keeps working as long as no CA certificate in its chain uses P-256. Google still encourages operators to move their own server keys off P-256 and to enable hybrid X25519MLKEM768 key agreement, and Chrome warns the rule could later extend to subscriber certificates.

**What should I do before March 15, 2027?**
Check every certificate chain you are responsible for, including the ones your host or CDN manages. If a chain includes a P-256 CA key, ask your CA or hosting provider for a replacement on a clean chain. Watch December 15, 2026: a 90-day certificate issued from a P-256 CA on or after that date will still be valid on March 15 and will stop working in Chrome before it expires.
