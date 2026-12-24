---
title: "Hackers Broke Into the W3C Through Its Validator"
date: 2026-12-24 14:38:18 +0700
categories: [Security Tools]
tags:
  - w3c
  - html-validator
  - nu-html-checker
  - remote-code-execution
  - data-breach
description: "A critical flaw in the Nu HTML Checker let an attacker run commands on W3C servers, then spend 32 hours inside. Password hashes were copied and every account reset."
author: tomas
image:
  path: /assets/img/posts/w3c-validator-breach-lead.svg
  alt: "The W3C logo beside a notice that the HTML validator is offline and redirects to a status page titled System intrusion (Illustration: loop and stack, W3C logo)"
og_image: /assets/og/hackers-broke-into-the-w3c-through-its-validator.png
faq:
  - q: "How did the attacker get into the W3C?"
    a: "Through a critical flaw in the Nu HTML Checker, the open source software behind the W3C HTML validator. The checker service accepted schema URLs from anyone, and a crafted Schematron schema could call Java methods through the bundled Saxon processor, including the one that runs system commands. No login was needed. The flaw is tracked as GHSA-h42g-x9f9-rgvr with a CVSS score of 9.8 and, so far, no CVE number."
  - q: "What did the attacker take from the W3C?"
    a: "W3C treats everything the attacker could read as exposed. That includes the directory of hashed account passwords, internal databases with member and participant records, a number of staff and board mailboxes, internal documents and support tickets, and source code and server credentials. W3C has not said how many accounts or mailboxes were involved."
  - q: "Do I need to change my W3C password?"
    a: "Yes. W3C reset every account password as a precaution, so your old one no longer works. Set a new one through the account recovery page, and change the password anywhere else you reused the old one, because the copied hashes can be attacked offline."
  - q: "I run the Nu HTML Checker myself. Am I exposed?"
    a: "If you run it as a web service on a version before 26.12.22, treat the server as possibly compromised and upgrade now. The command-line checker on its own is not affected. Version 26.12.22 only accepts built-in schemas, drops Schematron support, and no longer bundles Saxon."
---

If you have ever pasted a URL into the W3C HTML validator to find out why your page was broken, you used the exact service that just got the W3C breached. I checked validator.w3.org while writing this. It no longer shows a form. It redirects to a status page titled "System intrusion," which is about as blunt as incident communication gets.

The short version: an attacker found a way to run commands on the validator's servers on 19 December, then spent roughly 32 hours moving through W3C's internal systems with keys and passwords found along the way. [W3C's own incident report](https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/) is unusually candid about how far that went, and it is worth reading in full. My take, up front: the bug is bad, but the bug is not the whole story. A public checker that any stranger can poke should never have been one stolen SSH key away from board mailboxes.

## A schema parameter that ran commands

The validator runs on the Nu HTML Checker, open source software also known as vnu. To check a document, the checker tests it against a schema, a rulebook for what valid markup looks like. The problem, spelled out in the [GitHub security advisory GHSA-h42g-x9f9-rgvr](https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr), is that the web service let the person sending the request name the schema. The `schema` and `preset` parameters took arbitrary URLs, including `data:` URLs that carry the schema inline. The server fetched whatever it was told to fetch and compiled it. No account, no login, no user interaction.

That alone would be risky. What made it critical is the kind of schema you could supply. A Schematron schema gets compiled into an XSLT stylesheet and executed by Saxon 9.1, which the checker bundled. That Saxon build has reflexive Java extension functions switched on, so an XPath expression inside the schema could call any Java method it liked, `java.lang.Runtime.exec()` included. In plain terms, a validation request could run operating system commands as the user the checker runs as. A second call, `unparsed-text()`, could read local files, because Saxon resolved it without the URI resolver the checker installs.

The advisory rates this CVSS 9.8, about as high as the scale goes. There is still no CVE number, which matters more than it sounds: plenty of scanners key off CVE feeds, so a team searching only for CVEs could miss this entirely. The GHSA identifier is the one to track.

![Diagram of the attack chain: a supplied schema is compiled by Saxon, XPath calls Java to run commands, found keys open internal systems](/assets/img/posts/w3c-validator-attack-chain.svg)
*The whole chain starts with one unauthenticated request. Diagram: loop and stack.*

## 32 hours, and a token nobody created

W3C says the attacker used the flaw on 19 December to run commands on the validator hosts. From there they moved to other internal systems using SSH keys and system passwords they found, including credentials that the configuration and backup systems rely on. That gave them read access to many servers, the configuration management system, and the source code repositories.

Nobody caught this at the validator. The intrusion surfaced on 20 December when an alert fired about an access token W3C had not created. Staff shut down the affected services, revoked the stolen keys and tokens, locked the accounts that had been taken over, and blocked the attacker's addresses. W3C says it has seen no attacker activity since 20 December at 16:40 UTC.

![Timeline from 19 December commands on validator hosts to the 22 December fixed release](/assets/img/posts/w3c-validator-timeline.svg)
*Four days from first commands to a published fix. Diagram: loop and stack.*

I want to be fair here, because W3C has been more transparent than most organizations manage in the first week. But 32 hours is a long time, and the detection came from a token alert, not from watching the public service that was actually compromised. W3C seems to agree with that reading. Its own list of next steps includes alerting that catches unusual activity "within minutes, not hours," which tells you how it rates the current setup.

## What was exposed

W3C's position is that everything the attacker could read counts as exposed. That list is not short:

- **Account passwords, hashed.** The attacker copied the directory that stores W3C account credentials. The passwords are not plain text, but hashes can be cracked offline at leisure, which is why every W3C account password has been reset.
- **Internal databases**, including member and participant records.
- **Email.** A number of staff and board mailboxes were copied or read.
- **Internal documents and support tickets**, including some Member-only and Board documents.
- **Source code, configuration, and server-to-server credentials** from internal repositories.

The attacker searched the stolen mail for payment, banking, and cryptocurrency terms, which W3C reads as a financial motive. Some of those messages cover invoices and bank transfers, as business mail does. W3C says it has no evidence the information has been misused, no evidence the attacker sent mail from W3C systems, and it has verified that specifications and published documents were not changed. That last point matters. The standards themselves are clean, even if the building they are written in was not.

What we still do not know: how many accounts, mailboxes, or records are involved, which hash algorithm protected the passwords, or who did this. W3C has promised a fuller report once the investigation finishes. Until then, anyone quoting you a number of affected users is guessing.

## The fix deletes a feature, and that is the right call

Version 26.12.22 of the Nu HTML Checker, released 22 December, closes the hole in the most decisive way available. The service now only uses schemas it preloads at startup, from its presets file and built-in checkers, and answers "Only built-in schemas are supported" to anything else. Schematron support was removed from the bundled jing library altogether, so even the command-line `--schema` option no longer accepts Schematron schemas. Saxon is no longer bundled or declared as a dependency. The vulnerable path does not get patched so much as demolished.

I like this fix. A narrower patch, say filtering schema URLs, would have left a powerful XML toolchain sitting behind a public form, waiting for the next clever input. Removing the engine removes the class of bug.

Exposure depends on how you run the checker, and this is where self-hosters need to pay attention:

![Exposure by deployment: web service, Docker and npm builds allow command execution, the Maven artifact allows file reads, the CLI alone is not affected](/assets/img/posts/w3c-validator-exposure.svg)
*Same software, very different risk, depending on the package. Diagram: loop and stack.*

If you run `vnu.jar`, `vnu.war`, the `vnu-jar` npm package, or the Docker image as a service that untrusted clients can reach, a pre-26.12.22 version allowed full command execution. The Maven artifact ships with Saxon-HE, which refuses the Java calls, so there the attacker could read files but not run commands. The plain command-line checker is not affected by itself, because its `--schema` option takes schemas from the person running it. Wrap that CLI in a service that passes through untrusted schema URLs, though, and you have rebuilt the vulnerability yourself.

The advisory's advice for public instances is blunt: treat the server as possibly compromised, check access logs for `schema` or `preset` values that are not from the presets file, and rotate every credential the checker's user could read. Note the trap in that advice. The checker form posts both parameters as multipart form fields, and most access logs do not record POST bodies. A clean log proves very little. If you cannot upgrade immediately, the workaround is a reverse proxy that rejects any request whose `schema` or `preset` value is not exactly one of the preset values, covering POST bodies as well as query strings. Honestly, upgrading is less work than getting that proxy rule right.

## What you should do

If you have a W3C account, your password has already been reset. Set a new one through the account recovery page, and change it anywhere else you reused the old password. That second step is the one people skip, and it is the one that matters, because the hashes are out there being attacked offline right now. Also be suspicious of payment requests that appear to come from W3C asking you to change bank details, and of phishing that quotes real W3C conversations. The stolen mail makes both much more convincing than the usual fare.

Meanwhile, the validator and its five sibling services, the CSS Validator, Internationalization Checker, Feed Validator, RDF Validator, and Link Checker, are all offline. W3C says the HTML validator stays down until the flaw is fixed and the service runs in a more isolated environment. The fix exists. The isolation is the part that takes time, and it is also the part that actually answers the real failure here. W3C said it plainly: "The attack spread because a single compromised public service could reach too much of our internal network, and because some long-standing credentials gave broad access."

That sentence could be pasted into half the breach reports I have covered this year. The validator was a utility, the kind of boring public tool nobody thinks about until it is gone. Boring public tools still sit on real networks with real keys nearby. The W3C, of all organizations, now gets to be the example everyone else cites.

## Frequently asked questions

**How did the attacker get into the W3C?**

Through a critical flaw in the Nu HTML Checker, the open source software behind the W3C HTML validator. The checker service accepted schema URLs from anyone, and a crafted Schematron schema could call Java methods through the bundled Saxon processor, including the one that runs system commands. No login was needed. The flaw is tracked as GHSA-h42g-x9f9-rgvr with a CVSS score of 9.8 and, so far, no CVE number.

**What did the attacker take from the W3C?**

W3C treats everything the attacker could read as exposed. That includes the directory of hashed account passwords, internal databases with member and participant records, a number of staff and board mailboxes, internal documents and support tickets, and source code and server credentials. W3C has not said how many accounts or mailboxes were involved.

**Do I need to change my W3C password?**

Yes. W3C reset every account password as a precaution, so your old one no longer works. Set a new one through the account recovery page, and change the password anywhere else you reused the old one, because the copied hashes can be attacked offline.

**I run the Nu HTML Checker myself. Am I exposed?**

If you run it as a web service on a version before 26.12.22, treat the server as possibly compromised and upgrade now. The command-line checker on its own is not affected. Version 26.12.22 only accepts built-in schemas, drops Schematron support, and no longer bundles Saxon.
