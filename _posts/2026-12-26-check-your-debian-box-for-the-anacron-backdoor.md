---
title: "Check Your Debian Box for the Anacron Backdoor"
date: 2026-12-26 07:17:28 +0700
categories: [Security Tools]
tags:
  - debian
  - ubuntu
  - anacron
  - backdoor
  - linux-security
description: "A backdoor sat in Debian's anacron for a year, running one hidden 4 KB file as root. Stable is clean. Here is the one command that tells you where you stand."
author: tomas
image:
  path: /assets/img/posts/anacron-backdoor-lead.svg
  alt: "Terminal check for the anacron backdoor: versions 2.3-46 to 2.3-53 are affected, 2.3-53.1 and 2.3-50ubuntu1.1 are fixed (Illustration: loop and stack)"
og_image: /assets/og/check-your-debian-box-for-the-anacron-backdoor.png
faq:
  - q: "Is Debian stable affected by the anacron backdoor?"
    a: "No. Debian 12 ships anacron 2.3-36 and Debian 13 ships 2.3-43, both older than the first backdoored version, 2.3-46. Ubuntu 26.04 LTS and older releases are also clean. The affected systems are Debian testing and unstable, Kali rolling, Raspbian testing, and Ubuntu 26.10."
  - q: "How do I check if my machine has the backdoored anacron?"
    a: "Run dpkg-query -W anacron. If it prints nothing, anacron is not installed. A version below 2.3-46 is clean, 2.3-46 through 2.3-53 (including Ubuntu's 2.3-50ubuntu1) is affected, and 2.3-53.1 or Ubuntu's 2.3-50ubuntu1.1 is fixed."
  - q: "Could someone exploit this over the network?"
    a: "Not directly. The trigger is a specific 4 KB file placed in /tmp on the machine itself, so an attacker first needs a local account or another way to write that file. There is no confirmed evidence the backdoor was ever used, and the payload it was built for has never been seen."
  - q: "What should I do if I have an affected version?"
    a: "Update the package with sudo apt update and sudo apt install --only-upgrade anacron, then confirm the version. Debian and Kali users should land on 2.3-53.1 or later, Ubuntu 26.10 users on 2.3-50ubuntu1.1 or later. If no fixed package is available for your system yet, removing anacron until one appears is the safe stopgap."
---

Run one command before you read the rest of this: `dpkg-query -W anacron`. If the version it prints sits between 2.3-46 and 2.3-53, your machine has been carrying a deliberate backdoor, planted in December 2025, that runs one specific hidden file as root. If it prints 2.3-43 or lower, or nothing at all, you are clean and can read this as a horror story instead of a chore.

I will be honest about my first reaction when Google's disclosure landed on Christmas Eve: anacron? The little scheduler that runs your daily jobs after the laptop wakes up? That is exactly the point, and it is why this one bothers me more than the flashier supply chain attacks. Nobody audits anacron. It is small, ancient, runs as root, and sits on desktops by default. As a place to hide, it is close to perfect.

## What Google found

Charlie Schaezlein, writing for Google Security on the [oss-security mailing list](https://www.openwall.com/lists/oss-security/2026/12/24/12), said the team found the backdoor during an audit of Debian packages and told Debian's security team privately on 23 December, a day before publishing. It is now tracked as CVE-2026-159651, scored 7.0, which sounds modest until you remember the score is held down by the local trigger. The code itself is not a bug. It is embedded malicious code, and the CVE record classifies it that way.

The disguise was a feature. In November 2025, a Debian bug asked for anacron to check whether scheduled scripts had changed, hash checks and clearer error messages. In December, a commit arrived that added exactly that. Buried in the new code, inside what looks like sample error text in `readtab.c`, sits a base64 string. It is not sample text. It decodes to a SHA-256 hash, the fingerprint of one specific 4 KB file that nobody outside the author has ever seen.

![How the anacron backdoor trigger works, from a 4 KB file in /tmp to root execution](/assets/img/posts/anacron-backdoor-trigger.svg)
*The trigger chain, per Google's disclosure. (Illustration: loop and stack)*

When anacron runs, the planted code looks for a file in `/tmp` named `anacron-` plus seven characters, exactly 4 KB. If the contents match that hidden hash, the file becomes a hidden job, kept out of anacron's log messages by changes to the logging code, and then executed as root, dressed up as the mailer command anacron uses to send job output. Google verified the path locally by swapping in their own hash and a harmless payload. The real payload is unknown. Google's guess, and mine, is a stager: 4 KB is plenty to fetch and run the real thing.

## Who actually has this

The reassuring half first, because it covers most readers. Debian stable never got the poisoned versions. Debian 12 ships anacron 2.3-36, Debian 13 ships 2.3-43, and the backdoor starts at 2.3-46. Ubuntu 26.04 LTS and everything older is likewise clean. If you run a boring stable system, and I mean that as a compliment, this story is not about you.

The exposed half is the rolling-release crowd, which is to say developers, testers, and security people, the exact users who assume they would notice something like this. Debian testing and unstable carried versions up to 2.3-53. Kali rolling had 2.3-53. Raspbian testing ships an affected 2.3-53. And Ubuntu 26.10 installed 2.3-50ubuntu1 by default on the desktop, so plenty of people got this without choosing anything. The 27.04 development builds had it too.

One trap when checking: every version here starts with 2.3, because upstream anacron has been 2.3 since 2000. The number that matters is the Debian revision after the dash. A scanner or a quick glance that only reads "2.3" tells you nothing.

![Terminal check showing clean, affected, and fixed anacron versions](/assets/img/posts/anacron-backdoor-check.svg)
*The whole check is one command. The revision after the dash is what counts. (Illustration: loop and stack)*

## The fix, and the awkward part

Debian moved fast once told. On 24 December the security team reverted the whole feature, hash checks and all, and released 2.3-53.1 for testing and unstable. Ubuntu followed on 25 December with 2.3-50ubuntu1.1 for 26.10 and 2.3-53.1ubuntu1 for the 27.04 development series, and Kali picked up 2.3-53.1 the same day. Updating is the standard `sudo apt update` followed by `sudo apt install --only-upgrade anacron`, then run the version check again and confirm where you landed. If your mirror or derivative has not caught up and no fixed package is on offer, removing anacron until one appears costs you some missed daily and weekly jobs on machines that sleep. That is a fair trade for a few days.

The awkward part is the year in between. The commit landed on 16 December 2025 and 2.3-46 entered unstable two days later. It then rode through eight Debian revisions, into testing, into Kali, into an Ubuntu release, without anyone reading it closely enough to ask why a syntax-checking patch needed base64, its own SHA-256 implementation, changes to logging, and changes to how temporary files are created. People on the oss-security thread asked exactly that, in blunter language than mine. Part of the answer is structural: upstream anacron on SourceForge has been dormant for years, so Debian is effectively the upstream now, and feature patches land in the packaging. A small, trusted, root-running package with a sleepy upstream and a plausible feature request. We have seen this film before, with XZ Utils in 2024, and the sequel used a smaller stage.

![Timeline of the anacron backdoor, from the November 2025 bug report to the December 2026 fixes](/assets/img/posts/anacron-backdoor-timeline.svg)
*From feature request to fix, with a year of quiet in the middle. (Illustration: loop and stack)*

## Should you worry you were hit?

Probably not, and I do not say that to be soothing. This is not a remote exploit. An attacker needs to already write a specific file into `/tmp` on your machine, which means a local account or a prior compromise, and then the file has to match a hash only the author knows. That shape points at a targeted operation against specific machines, not mass infection, and so far there is no confirmed evidence of use anywhere. The payload has never been seen in the wild.

If you want to look anyway, there are two things worth checking before you update, ideally before a reboot wipes `/tmp`. The planted string itself can be searched in the binary: `grep -c -aF 'AAAAAAABKCDX8ts7Ik86X-Q2VTTTxku' /usr/sbin/anacron` prints 1 on a backdoored build and 0 on a clean one. And Apiiro's Shmulik Cohen, testing on the same thread, found that a triggered payload file does not stay 4 KB: anacron appends mail headers to it, including a `Message-ID:` line carrying the base64 hash, growing it to roughly 4,300 bytes. Searching `/tmp/anacron-*` for that Message-ID line is a real indicator if it hits. A miss proves little, since whoever planted the file could delete it, and `/tmp` is usually cleared on reboot anyway.

My take, for what it is worth: update today if you are in the affected range, spend ten minutes on the checks above if the machine matters, and then spend the worry where it belongs. The lesson is not that anacron is dangerous. It is that the most trusted code on a Linux box is the boring code nobody has read in years, and at least one person out there is patient enough to hide in it for a year, waiting for a single 4 KB file. Google found this one by auditing packages nobody else was auditing. I would like to know who is auditing the rest.

## Frequently asked questions

**Is Debian stable affected by the anacron backdoor?**

No. Debian 12 ships anacron 2.3-36 and Debian 13 ships 2.3-43, both older than the first backdoored version, 2.3-46. Ubuntu 26.04 LTS and older releases are also clean. The affected systems are Debian testing and unstable, Kali rolling, Raspbian testing, and Ubuntu 26.10.

**How do I check if my machine has the backdoored anacron?**

Run dpkg-query -W anacron. If it prints nothing, anacron is not installed. A version below 2.3-46 is clean, 2.3-46 through 2.3-53 (including Ubuntu's 2.3-50ubuntu1) is affected, and 2.3-53.1 or Ubuntu's 2.3-50ubuntu1.1 is fixed.

**Could someone exploit this over the network?**

Not directly. The trigger is a specific 4 KB file placed in /tmp on the machine itself, so an attacker first needs a local account or another way to write that file. There is no confirmed evidence the backdoor was ever used, and the payload it was built for has never been seen.

**What should I do if I have an affected version?**

Update the package with sudo apt update and sudo apt install --only-upgrade anacron, then confirm the version. Debian and Kali users should land on 2.3-53.1 or later, Ubuntu 26.10 users on 2.3-50ubuntu1.1 or later. If no fixed package is available for your system yet, removing anacron until one appears is the safe stopgap.
