---
title: "Dropbear SSH Leaks ECDSA Keys by Timing"
date: 2026-12-16 14:12:00 +0700
categories: [Security Tools]
tags: [dropbear, ssh, ecdsa, cve-2026-146431, openwrt, libtomcrypt]
description: "CVE-2026-146431 lets an attacker rebuild a Dropbear ECDSA private key from signing timing, in as few as 1,300 connections on a 32-bit router. Here is how to find every Dropbear you run, check the key type that actually decides your risk, and patch both packages that carry the fix."
author: tomas
image:
  path: /assets/img/posts/dropbear-ssh-lead.svg
  alt: "A redrawn terminal running ssh-keyscan against a router, showing an SSH-2.0-dropbear_2025.89 banner and the ecdsa-sha2-nistp256 host key line highlighted (loop and stack)"
og_image: /assets/og/dropbear-ssh-leaks-ecdsa-keys-by-timing.png
faq:
  - q: "Am I affected by CVE-2026-146431?"
    a: "Only if three things line up: your Dropbear is older than 2026.95 (or links an unpatched system libtomcrypt), it signs with an ECDSA key, and an attacker can reach the SSH port. Versions from 2013.62 up to before 2026.95 are in scope. Ed25519 and RSA keys are not affected at all, which is why checking your key type matters more than checking your version."
  - q: "Does upgrading Dropbear to 2026.95 fix it?"
    a: "Only when the build uses Dropbear's bundled libtomcrypt. Most of the fix lives in libtomcrypt, and Debian and Ubuntu packages link the system copy, so those builds stay vulnerable until the library is patched too. Debian 12 bookworm needs both dropbear 2022.83-1+deb12u4 and libtomcrypt 1.18.2-6+deb12u1. If you compile from source, force the bundled copy with ./configure --enable-bundled-libtom."
  - q: "How many connections does the attack need?"
    a: "For a P-256 key, the reporter's estimates in the fix commit put it at roughly 1,300 to 2,000 timed signatures on 32-bit hardware and 1.3 to 2 million on 64-bit. P-384 needs far more: about 26 to 31 million on 32-bit and 335 to 420 million on 64-bit. The 32-bit router case is the realistic one."
  - q: "What should I do right now if I cannot patch today?"
    a: "Remove the ECDSA host key and serve Ed25519 or RSA only. That closes the hole on any version, patched or not, because the leak only exists in ECDSA signing. Then restrict port 22 to your management network, rate-limit new connections, and rotate the ECDSA key once the patch is in, since a key that was served unpatched on a reachable 32-bit box should be treated as exposed."
---

If you run a router, a NAS, an OpenWrt box, or anything with Dropbear SSH on it, this week is your week to do an inventory. CVE-2026-146431, disclosed on December 9 alongside Dropbear 2026.95, is a timing side channel that lets an unauthenticated attacker rebuild your ECDSA private key just by opening SSH connections and measuring how fast the signatures come back. On 32-bit hardware, which describes a lot of routers, the estimate is roughly 1,300 to 2,000 connections for a P-256 key. That is not a nation-state budget. That is an afternoon script.

My verdict up front: do not treat this as a routine version bump. The fix mostly lives in libtomcrypt, not in Dropbear itself, so on Debian-family systems upgrading Dropbear alone can leave you exactly as exposed as before. The order that actually protects you is: check which key types you serve, pull ECDSA out of service if you cannot patch today, patch both packages, then rotate the key. I will walk through each step.

## The leak, in plain words

Every ECDSA signature uses a fresh random number called a nonce, and the signing code multiplies that nonce by a curve point. In libtomcrypt, that multiplication happens in a function called `ltc_ecc_mulmod`, in a file with the grimly appropriate name `ltc_ecc_mulmod_timing.c`. The function was written to keep timing uniform, but it started its loop from the number of limbs the nonce actually occupied instead of the fixed limb count of the curve modulus. When the nonce's top limb happened to be all zeros, a whole chunk of work got skipped and the signature returned early, by about 200 microseconds on a modern CPU according to the fix commit (some writeups measured closer to 176). Two hundred microseconds sounds like nothing. It is plenty measurable over a network, and each early signature leaks a few bits about its nonce. Collect enough of them and a lattice attack rebuilds the private key. No credentials needed, no login attempts, just handshakes.

![Diagram of the timing leak: a normal ECDSA nonce takes five limbs of work and the signature returns at the usual time, while a nonce with a zero top limb skips one limb, returns about 200 microseconds early, and leaks bits that rebuild the private key over many signatures](/assets/img/posts/dropbear-timing-leak-diagram.svg)
*The whole bug in one picture: when the nonce's top limb is zero, the old code skipped it and answered early (Diagram: loop and stack).*

The fix, in Dropbear 2026.95 and libtomcrypt commit e019291, is a one-line change of starting point, from the nonce's limb count to the modulus's, plus a second Dropbear commit that randomises the signing arithmetic as defence in depth. The bug was reported by Lukas Gerlach, affects Dropbear 2013.62 up to before 2026.95, and carries a CVSS 3.1 score of 8.7. As of December 14, there was no confirmed in-the-wild exploitation and no CISA KEV listing. I would not take much comfort from that; the signature counts below explain why.

## Who is actually exposed

Three conditions have to line up. Your Dropbear predates 2026.95, or links an unpatched system libtomcrypt. It signs with an ECDSA key, host key or `dbclient` user key, both count. And the attacker can reach the port. Miss any one of the three and the CVE cannot touch you. Ed25519 and RSA signing do not use this code path at all.

That middle condition is the one people will get wrong, because everyone checks versions and almost nobody checks key types. Here is why the hardware matters so much:

![Bar chart on a log scale showing estimated timed signatures needed to recover an ECDSA key by curve and platform: P-256 needs about 2,000 on 32-bit and 2 million on 64-bit, P-384 about 31 million on 32-bit and 420 million on 64-bit, P-521 about 6 million on 32-bit and 3e13 on 64-bit](/assets/img/posts/dropbear-signatures-chart.svg)
*Signature counts are the reporter's estimates from the fix commit, assuming ideal timing measurement; bars show the upper end of each range. Ed25519 and RSA are unaffected (Chart: loop and stack).*

Read that chart the way an attacker would. A 64-bit server with a P-384 key is a hard target. A 32-bit router serving P-256 is not, and routers are exactly where Dropbear lives. One more wrinkle I find darkly funny: Dropbear 2026.95, the release that fixes this, also switched `dropbearkey`'s default key type from Ed25519 to ECDSA P-384. P-384 is the harder curve here, so the default is defensible, but generating fresh ECDSA keys by default in the same release that patches an ECDSA timing leak is a choice I would have timed differently.

## Find every Dropbear you run

Start from the network side, because that is the attacker's view. A banner grab tells you what is listening:

```bash
nc -v 192.168.1.1 22
# SSH-2.0-dropbear_2025.89
```

Then ask the host which key types it actually serves. This is the check that decides your risk:

```bash
ssh-keyscan -t ecdsa,ed25519,rsa 192.168.1.1
```

If an `ecdsa-sha2-nistp256` (or 384, or 521) line comes back, that host is signing ECDSA handshakes for anyone who connects. No ECDSA line means this CVE has nothing to grab, whatever the version says. On the host itself, `dropbear -V` gives the version and `ls /etc/dropbear/` shows which host keys exist; a `dropbear_ecdsa_host_key` file is the one you are looking for.

Two traps here. First, the banner version does not settle anything on its own: backports keep old version strings, so a fully patched Debian bookworm still announces 2022.83, and some vendors strip or fake banners entirely. Second, Dropbear hides in places people forget: router firmware, NAS boxes, containers, and `dropbear-initramfs` images that stay stale until you rebuild the initramfs after patching. If you use Dropbear for remote disk unlock, that last one is aimed at you.

## Patch both packages, not one

Here is the part that will burn people. Dropbear's own changelog says it plainly: "The majority of the fix is in libtomcrypt. Builds with non-bundled libtomcrypt require a patched/updated libtomcrypt system library." Debian's Dropbear advisory DLA-4986-1 repeats the warning. Dropbear's build prefers system libraries when they exist, and Debian and Ubuntu packages link the system libtomcrypt, so the library package is the one that decides whether you are fixed. Upstream libtomcrypt has not tagged a release since 1.18.2, which means every distro is hand-backporting the fix onto an eight-year-old codebase. Expect uneven timing.

| Platform | Dropbear | libtomcrypt | Status on Dec 16 |
| --- | --- | --- | --- |
| Debian 12 bookworm | 2022.83-1+deb12u4 | 1.18.2-6+deb12u1 | Fixed, both required (DLA-4986-1, DLA-4985-1) |
| Debian 13 trixie | 2025.89-1~deb13u1 | 1.18.2+dfsg-7 | Still vulnerable |
| Debian forky | 2026.94-1 | 1.18.2+dfsg-8 | Still vulnerable |
| Debian sid | 2026.95-1 | 1.18.2+dfsg-8.1 | Fixed |
| Ubuntu 16.04 to 26.10 | varies | varies | All "Needs evaluation" as of Dec 11 |
| OpenWrt main | 2026.95 | bundled | Merged Dec 10; check your branch |
| Alpine 3.25 / edge | 2026.94 / 2026.95 | bundled | 3.25 vulnerable, edge fixed |

Status moves daily, so check the [Debian security tracker entry](https://security-tracker.debian.org/tracker/CVE-2026-146431) on the day you patch rather than trusting this table next week. If you build from source, force the patched bundled copy and take the distro question off the table:

```bash
./configure --enable-bundled-libtom
```

After upgrading, restart the Dropbear service so the running process picks up the new library, and rebuild any initramfs that embeds Dropbear. A patched package next to a still-running old process is a comforting fiction I have seen in too many post-incident reports.

## If you cannot patch today

You have a clean mitigation that works on every version: stop serving ECDSA. Delete or move the ECDSA host key, restart Dropbear, and let it answer with Ed25519 and RSA only. The leak exists only in ECDSA signing, so a host that never signs ECDSA is not leaking anything. This is the single most effective thing you can do in the next ten minutes, and for trixie and Ubuntu users waiting on packages, it is the right holding move.

Layer the boring network controls on top: restrict port 22 to your management network or VPN, and rate-limit new connections so a few thousand handshakes take days instead of minutes. Neither closes the hole, both raise the attacker's cost. And when the patch lands, rotate the ECDSA key rather than re-enabling the old one. If that key was served unpatched on a reachable 32-bit box, assume the signatures an attacker needed were collectable, because they were. Generate a fresh key, update your known_hosts expectations, and treat the old fingerprint as retired.

That is the whole playbook: inventory, key-type check, ECDSA out of service until patched, both packages updated, key rotated. Dropbear earned its place in embedded systems by being small and dependable, and one skipped limb does not change that. But this is the kind of bug that punishes the gap between "we upgraded the package" and "we verified the fix", and that gap is where I would spend my attention this week.

## Frequently asked questions

**Am I affected by CVE-2026-146431?**

Only if three things line up: your Dropbear is older than 2026.95 (or links an unpatched system libtomcrypt), it signs with an ECDSA key, and an attacker can reach the SSH port. Versions from 2013.62 up to before 2026.95 are in scope. Ed25519 and RSA keys are not affected at all, which is why checking your key type matters more than checking your version.

**Does upgrading Dropbear to 2026.95 fix it?**

Only when the build uses Dropbear's bundled libtomcrypt. Most of the fix lives in libtomcrypt, and Debian and Ubuntu packages link the system copy, so those builds stay vulnerable until the library is patched too. Debian 12 bookworm needs both dropbear 2022.83-1+deb12u4 and libtomcrypt 1.18.2-6+deb12u1. If you compile from source, force the bundled copy with ./configure --enable-bundled-libtom.

**How many connections does the attack need?**

For a P-256 key, the reporter's estimates in the fix commit put it at roughly 1,300 to 2,000 timed signatures on 32-bit hardware and 1.3 to 2 million on 64-bit. P-384 needs far more: about 26 to 31 million on 32-bit and 335 to 420 million on 64-bit. The 32-bit router case is the realistic one.

**What should I do right now if I cannot patch today?**

Remove the ECDSA host key and serve Ed25519 or RSA only. That closes the hole on any version, patched or not, because the leak only exists in ECDSA signing. Then restrict port 22 to your management network, rate-limit new connections, and rotate the ECDSA key once the patch is in, since a key that was served unpatched on a reachable 32-bit box should be treated as exposed.
