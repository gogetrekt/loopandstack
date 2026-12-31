---
title: "A 26-Year-Old glibc Bug Hands Out Root"
date: 2026-12-31 15:47:00 +0700
categories: [Linux, Security Tools]
tags:
  - glibc
  - linux
  - cve-2026-136270
  - privilege-escalation
  - debian
  - ubuntu
description: "CVE-2026-136270 lets a local user become root through su on most glibc distros. The fix shipped December 8, so today is verification day, not panic day."
author: jonas
image:
  path: /assets/img/posts/glibc-output-charset-lead.svg
  alt: "Terminal showing su printing a UTF-7 encoded German error that runs past its end into attacker bytes (Wakefield's transcript, redrawn)"
og_image: /assets/og/a-26-year-old-glibc-bug-hands-out-root.png
faq:
  - q: "Can this glibc bug be exploited remotely?"
    a: "No. CVE-2026-136270 is a local privilege escalation. An attacker first needs a local account or some other way to run code on the machine, then uses a setuid program such as su to become root. With su, root arrives before any password prompt."
  - q: "Which glibc versions are affected?"
    a: "The glibc advisory lists versions 2.2 through 2.44. Distributions backport the fix into older version numbers, so compare your installed package against your vendor's fixed version instead of trusting the upstream number."
  - q: "How do I fix CVE-2026-136270?"
    a: "Install your distribution's glibc security update, which major vendors shipped on December 8 and 9, 2026, then reboot so running processes stop using the old library. Red Hat says no workaround meets its criteria, so the update is the fix."
  - q: "Are Alpine and Docker containers affected?"
    a: "Alpine and other musl-based systems are not affected, and most container images strip translations, which blocks Wakefield's technique. The official postgres and postgis Docker images are exceptions because they install translations, so rebuild those on an updated base image."
---

Set two environment variables, run `su` with a typo, get root. No password, no kernel exploit, no fancy heap grooming. That is CVE-2026-136270, and it works on default installs of most glibc-based Linux distributions.

Before you panic: the fix shipped on December 8. [Wakefield](https://glibchit.com/), the security firm that found the bug, published the full write-up on December 29, three weeks after distributions started shipping patched glibc packages. So today is not patch day. It is verification day. I would spend it checking whether your machines actually took the update, because that is where this one will bite.

## A missing name on a list

glibc is the core library nearly every Linux program links against, including the part that translates error messages. Two environment variables steer that translation. `LANGUAGE` picks the language. `OUTPUT_CHARSET` picks the character encoding the translated message gets printed in.

Setuid programs like `su`, `sudo`, `passwd`, and `umount` run with root's powers even when you start them, so glibc strips environment variables that could steer a privileged process before they start. `LD_PRELOAD`, `MALLOC_TRACE`, the usual suspects. In glibc 2.44 that strip list has 34 entries.

`OUTPUT_CHARSET` was never one of them. It arrived in August 1999, read with a plain `getenv()` and no setuid check, even though maintainer Ulrich Drepper had added exactly that kind of check for `LANGUAGE` a year earlier. When the strip list was created in September 2000, the variable was left off again. Two chances to catch it, both missed, and then nobody looked for 26 years. The [glibc advisory](https://www.openwall.com/lists/oss-security/2026/12/08/8) lists versions 2.2 through 2.44 as affected and scores it 7.8 on CVSS.

## How a German error message becomes a format string

Here is the chain, and I will admit I read it twice because each step sounds too small to matter.

Wakefield's test sets `LANGUAGE=de` and `OUTPUT_CHARSET=UTF-7`, then runs `su -Z`, an invalid option. `su` prints its error through gettext, in German: "Ungültige Option". Then glibc converts that message to UTF-7, a mail-era encoding Bruno Haible added in September 2000.

UTF-7 does not pass a null byte through. It encodes the message's terminating zero as Base64, which comes out as three printable characters: `+AA`. The string is no longer terminated, so when it gets printed, printing continues into whatever bytes sit next in memory.

![Diagram of the attack chain from environment variables to a format string write in a root process](/assets/img/posts/glibc-output-charset-chain.svg)
*The whole chain. Every link is boring on its own, which is how it survived this long.*

What sits next in memory is the clever part. Two changes from 2020, in glibc 2.32 and 2.33, rewrote how charset names are parsed. The parser now copies the `OUTPUT_CHARSET` value onto the heap and frees it, and the translated message can land in that same spot. So the run-on string reads into bytes the caller supplied as part of the charset name.

Then `getopt` hands that translated string to `fprintf` as the format string. Attacker bytes in a format string means `%n` writes, inside a process running as root, before `su` ever asks for a password. Wakefield says its agents had a root shell on Debian 12 about two hours into the investigation. That agent claim is the company's own and nobody has independently verified it, but the bug itself is confirmed by the glibc team and every major vendor tracker.

This also explains the "26-year-old" headline, with a caveat I think matters. The hole dates to 1999 and the first affected release, glibc 2.2, shipped in November 2000. But the technique needs those 2020 parser changes, which is why CentOS 7 and Amazon Linux 2 are not exploitable this way, while RHEL 8 and Debian 11 are, because they carry the changes as backports. Old code, modern trigger.

## How hard is it to land?

Not hard. A failed attempt just crashes the program, and the attacker runs it again. Wakefield measured roughly 1 success in 2 tries against `su` on Debian 12 and `sudo` on Ubuntu 22.04 desktop. The slowest case it tested, `umount` on RHEL 9 on a real VM, took about 1 in 1,500 tries, around half an hour. Half an hour of crashing `umount` is not much of a defense.

![Chart of attempts needed to get root on tested distributions, from 1 in 2 on Debian 12 to 1 in 1,500 on RHEL 9](/assets/img/posts/glibc-output-charset-tries.svg)
*Wakefield's measured odds. Bars are log-scaled, because 1 in 2 and 1 in 1,500 do not share a linear chart politely.*

Three conditions have to hold: the system uses glibc, its glibc carries the two 2020 changes, and translations for at least one language are installed. Desktop installs qualify. So do many servers. On RHEL and its rebuilds, `su` and `umount` carry their own translations inside the signed util-linux package, so even a lean install can be exposed.

The exceptions are real but narrow. Alpine and other musl systems are not affected. Ubuntu server and cloud images are safe unless someone installed a language pack. Most container images strip translations, with one exception worth checking tonight: the official `postgres` and `postgis` Docker images install them, so a database user, or anyone who can run `COPY ... TO PROGRAM` from SQL, can become root inside the container.

## The fix, and the version number trap

Wakefield reported the bug on November 11 with a patch for every supported glibc branch. The fix is small and sits where the bug started: `OUTPUT_CHARSET` joins the strip list in `unsecvars.h`, and gettext reads it through `__libc_secure_getenv`, so it is ignored in secure mode even if a program sets it again mid-run. The UTF-7 converter itself is untouched. Upstream it landed as commit `360590d3` for glibc 2.45, released with the distributions on December 8.

![Timeline from the 1998 LANGUAGE check to the December 2026 fix and disclosure](/assets/img/posts/glibc-output-charset-timeline.svg)
*The dates that matter. Note the three quiet weeks between fix and write-up.*

Do not judge your system by the upstream version number. Vendors backport, so a glibc numbered below 2.45 can already be safe. Compare your installed package against these fixed versions instead:

| Distribution | Fixed glibc package |
| --- | --- |
| Debian 12 | 2.36-9+deb12u15 |
| Debian 13 | 2.41-12+deb13u6 |
| Ubuntu 22.04 | 2.35-0ubuntu3.19 |
| Ubuntu 24.04 | 2.39-0ubuntu8.13 |
| Ubuntu 26.04 | 2.43-2ubuntu2.8 |
| Ubuntu 26.10 | 2.44-1ubuntu2.2 |
| RHEL 8 | 2.28-251.el8_10.55 |
| RHEL 9 | 2.34-290.el9_9.2 |
| RHEL 10 | 2.39-147.el10_3.2 |
| Amazon Linux 2023 | ALAS2023-2026-3597 |

On Debian or Ubuntu, `apt changelog libc6` and a search for 136270 tells you whether the backport is in. Then reboot. Running processes keep the old library loaded in memory, and a patched package on disk does nothing for them.

Two gaps deserve a look. Ubuntu's tracker listed 20.04, 18.04, and 16.04 as vulnerable with no fixed version when last updated on December 16, and Wakefield got root on Ubuntu 20.04 desktop in about 1 in 5 tries. If you still run 20.04, confirm your support coverage with Canonical rather than assuming. And the December 8 announcement carried three other glibc advisories, including a 7.0 directory traversal in `catopen` through `LANG`. Installing this patch does not automatically clear those, so check whether your vendor's update covers all four.

My take is unfashionable: the coordinated disclosure worked. Report on November 11, fix in distributions on December 8, details on December 29. The failure mode now is not the bug, it is the machine in the corner that has not rebooted since October. Go find that machine.

## Frequently asked questions

**Can this glibc bug be exploited remotely?**

No. CVE-2026-136270 is a local privilege escalation. An attacker first needs a local account or some other way to run code on the machine, then uses a setuid program such as su to become root. With su, root arrives before any password prompt.

**Which glibc versions are affected?**

The glibc advisory lists versions 2.2 through 2.44. Distributions backport the fix into older version numbers, so compare your installed package against your vendor's fixed version instead of trusting the upstream number.

**How do I fix CVE-2026-136270?**

Install your distribution's glibc security update, which major vendors shipped on December 8 and 9, 2026, then reboot so running processes stop using the old library. Red Hat says no workaround meets its criteria, so the update is the fix.

**Are Alpine and Docker containers affected?**

Alpine and other musl-based systems are not affected, and most container images strip translations, which blocks Wakefield's technique. The official postgres and postgis Docker images are exceptions because they install translations, so rebuild those on an updated base image.
