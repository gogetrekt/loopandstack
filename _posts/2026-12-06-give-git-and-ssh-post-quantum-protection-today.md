---
title: "Give Git and SSH Post-Quantum Protection Today"
date: 2026-12-06 14:09:00 +0700
categories: [Dev Tools]
tags: [git, ssh, openssh, post-quantum, ml-kem, github]
description: "Your Git traffic over SSH is probably already post-quantum. Your key is not. Here is how to check both, and what to fix before GitHub's December 9 brownout."
author: priya
image:
  path: /assets/img/posts/git-pq-ssh-lead.svg
  alt: "A person typing on a laptop showing green terminal code (Photo: Mati Mango / Pexels)"
og_image: /assets/og/give-git-and-ssh-post-quantum-protection-today.png
faq:
  - q: "Is my Git traffic to GitHub already post-quantum?"
    a: "Probably, if you use an SSH remote. GitHub switched on the hybrid mlkem768x25519-sha256 key exchange on October 14, 2026, and any OpenSSH client from version 10.0 onward negotiates it by default. Run ssh -v git@github.com and look for the kex: algorithm: line to confirm. HTTPS remotes do not get the same protection yet."
  - q: "Should I replace my Ed25519 key with a post-quantum one?"
    a: "Not for GitHub. OpenSSH 10.6 can generate a hybrid ssh-mldsa44-ed25519 key, but GitHub does not accept one yet, and neither does any other major git host as of early December 2026. Keep Ed25519 for GitHub. Use the new key type only on servers you run yourself where both ends speak OpenSSH 10.6."
  - q: "What happens on GitHub's December 9 brownout?"
    a: "GitHub temporarily switches off the ssh-rsa signature type and the diffie-hellman-group-exchange-sha256 key exchange, the same as it did on November 4. Anything still depending on those two algorithms fails to connect for the day. Both disappear permanently on January 13, 2027."
  - q: "Does the NSA advisory mean Ed25519 is broken?"
    a: "Nobody has confirmed that publicly. The NSA's December 2 advisory tells national security systems to flag EdDSA among other algorithms and move faster to post-quantum cryptography, while the joint statement the same day from the NSA, CISA, and the White House says the recent findings do not present an immediate and widespread threat. For a personal GitHub account, Ed25519 stays the right key for now."
---

Most of the post-quantum upgrade for your Git workflow already happened, and you did not have to do anything. If your SSH client is from the last year or so, your pushes to GitHub already travel under a key exchange built to survive a quantum computer. That is the good news, and it is real. The awkward part is the key that proves you are you. That one is still classical, and no git host I know of will accept a post-quantum replacement yet. So today is a check, not a migration. Two commands tell you where you stand, and the fixes are small.

This is the second half of a story I started yesterday, when [GitHub opened SHA-256 repositories in public preview](/posts/git-is-switching-to-sha-256/). Git is changing the hash that identifies your commits. This piece is about the other half of the connection: the encryption that carries those commits to the server.

## The tunnel changed while you were not looking

OpenSSH has been shipping post-quantum key exchange for years. Version 9.0, in April 2022, made a hybrid called `sntrup761x25519-sha512` the default. Version 9.9, in September 2024, added a second hybrid built on ML-KEM, the lattice scheme NIST standardized as FIPS 203 that August. Version 10.0, released April 9, 2025, made that one, `mlkem768x25519-sha256`, the default. The [OpenSSH release notes](https://www.openssh.org/txt/release-10.0) put it plainly: the algorithm is considered safe against attack by quantum computers and is guaranteed to be no less strong than the curve25519 exchange it replaced. The IETF published the construction as [RFC 10042](https://www.postquantumfield.com/blog/rfc-10042-post-quantum-ssh-ml-kem/) in August 2026, so it now has a stable reference number instead of living in a draft.

The server side caught up this autumn. GitHub switched on `mlkem768x25519-sha256` for github.com on October 14, 2026, as part of a [bigger SSH cleanup announced September 22](https://www.nandann.com/blog/github-ssh-2026-rsa-sha1-mlkem-migration). That matters because of the threat driving this whole migration: harvest now, decrypt later. Somebody recording your encrypted traffic today could decrypt it years from now, once the computer exists. The session key is the part an attacker would need, and that is exactly the part the new exchange protects.

## Find out what you actually negotiate

Defaults only help if nothing in your setup overrides them. An old `KexAlgorithms` line in a config file, a pinned corporate image, or a client from an older LTS release can all silently fall back to a classical exchange. Check, do not assume. I ran these on a machine still on OpenSSH 9.6, which is what Ubuntu 24.04 ships, and the output is instructive.

First, list what your client even knows:

```bash
ssh -Q kex
```

![Terminal output listing the key exchange algorithms supported by OpenSSH 9.6](/assets/img/posts/git-pq-ssh-kex.svg){: width="350" }
*Real output from OpenSSH 9.6: the NTRU hybrid sntrup761x25519-sha512 is there, ML-KEM is not.*

That list tells the whole story for this machine. It has the older post-quantum hybrid, so its sessions to a modern server are already post-quantum in the loose sense. What it does not have is `mlkem768x25519-sha256`, the NIST-standardized one. A quick `ssh -Q kex | grep mlkem` returning nothing is the same test in one line. If your output looks like mine, upgrade to 10.0 or later. Ubuntu 26.04 ships 10.2, Fedora 45 ships 10.6, Debian 13 ships 10.0. Older LTS releases are the gap to close.

Then check a real connection:

```bash
ssh -v git@github.com exit 2>&1 | grep 'kex: algorithm:'
```

You want to see `mlkem768x25519-sha256`. If you see `sntrup761x25519-sha512`, you are post-quantum through the older hybrid and fine for now. If you see `curve25519-sha256` or an `ecdh-sha2-nistp` name, something is forcing a classical exchange. The usual suspect is a `KexAlgorithms` line in `~/.ssh/config` or `/etc/ssh/ssh_config`. Delete it and take the compiled default, which the OpenSSH developers keep current. If you must pin something, put `KexAlgorithms ^mlkem768x25519-sha256` above any broad `Host *` block for `Host github.com`. The caret moves it to the front of the list without removing the other choices.

Since OpenSSH 10.1, the client tells you itself when a connection falls back, printing a warning that the connection is not using a post-quantum key exchange algorithm. Version 10.6 added the same option to the server side, on by default, so `sshd` logs clients that negotiate a classical exchange. If you run servers, that log is now the easiest way to find the stragglers.

## What is protected, and what is not

| Part of the connection | Post-quantum yet? |
| --- | --- |
| SSH session key exchange to GitHub | Yes, since October 14, with a 10.0 or later client |
| SSH session key exchange to your own servers | Yes, if both ends run OpenSSH 9.0 or later |
| Your SSH authentication key | No, still Ed25519, RSA, or ECDSA everywhere |
| Your signed Git commits | No, same keys as above |
| Git over HTTPS to GitHub | No, GitHub negotiates plain X25519 for TLS |

That table is the whole article in five rows. The tunnel got the upgrade. The identity did not.

## Your key is the part nobody fixed

Key exchange and authentication are different jobs, and only the first one is done. A key exchange protects one session. Your key proves you are you, every time, for as long as the key exists. A quantum computer that breaks Ed25519 would not just read old traffic. It could forge your identity.

OpenSSH 10.6, released October 6, 2026, is the first version with a post-quantum key you can actually generate. The type is `ssh-mldsa44-ed25519`, another hybrid: an ML-DSA-44 signature plus an Ed25519 signature together, so forging one means breaking both. Version 10.4 had it as an experiment, off by default. In 10.6 it is on by default, and keys made with the experimental version must be regenerated. The command is one line:

```bash
ssh-keygen -t mldsa44-ed25519 -C "you@example.com"
```

Check your client knows the type first:

```bash
ssh -Q key
```

![Terminal output listing the SSH key types supported by OpenSSH 9.6](/assets/img/posts/git-pq-ssh-keytypes.svg){: width="350" }
*Real output from OpenSSH 9.6: fifteen key types, and no ML-DSA among them.*

Here is where I have to stop you from doing the obvious thing. Do not upload that new key to GitHub. As of December 2, GitHub does not accept `ssh-mldsa44-ed25519` keys. One tester who offered such a key to GitHub, GitLab, Bitbucket, Codeberg, and SourceHut found that none of the five listed the type at all, and GitHub stopped answering instead of rejecting it cleanly. That last detail is worth remembering: if your agent offers the new key first, the client can hang instead of falling through to your working Ed25519 key. Keep Ed25519 as the key GitHub sees, and use the ML-DSA hybrid only on servers you run yourself, where both ends speak OpenSSH 10.6.

The same split applies to HTTPS remotes. GitHub's HTTPS side negotiates plain X25519 for TLS, not the hybrid X25519MLKEM768 group. If your remote starts with `git@`, you get post-quantum key exchange. If it starts with `https://`, you do not. Commit signing stays where it was, too: a signed commit proves the author with the same classical key, and GitHub has announced nothing about verifying ML-DSA signatures.

## Do this today

1. Run `ssh -V`. If the version is below 10.0, upgrade through your distribution. The ML-KEM default is the main thing you gain.
2. Run `ssh -Q kex | grep mlkem`. Empty output means the upgrade is still pending, or a config line is pinning old algorithms.
3. Search your configs for `KexAlgorithms` and delete stale lines. Run `ssh -G github.com | grep -i kexalgorithms` to see what actually applies to GitHub after all your config files are merged.
4. Watch December 9. That is GitHub's second brownout: `ssh-rsa` signatures and the `diffie-hellman-group-exchange-sha256` exchange switch off for the day, the same as they did on November 4. Anything in your CI or deploy pipeline that still depends on them fails that day, and both disappear permanently on January 13, 2027. If something broke on November 4 and nobody noticed, December 9 is your second warning, and it is free.
5. If you run your own servers, upgrade them to 10.6, generate an `ssh-mldsa44-ed25519` host key, and let the server log classical-only clients. That is the one place the new key type is usable today.

## What I am not doing

I am not rotating my GitHub key. There is nothing to rotate it to yet, and Ed25519 is still the key GitHub itself recommended in September. I am not silencing the `WarnWeakCrypto` warning either. It is noisy by design, and the noise is the point: it tells you which of your servers is behind.

And I am not treating the NSA's December 2 advisory as a fire alarm for my own account. The advisory tells national security systems to accelerate, and it lists EdDSA among the algorithms to flag. The joint statement issued the same day by the NSA, CISA, and the White House says the recent findings do not present an immediate and widespread threat. My colleague Tomas covered what that advisory does and does not mean in [his piece on Chrome's certificate change](/posts/chrome-will-stop-trusting-some-https-certificates-in-march/). Move faster, do not panic.

The honest summary is a split verdict. The part of Git over SSH that protects your code in transit is already post-quantum, and has been for months, quietly, by default. The part that proves the code is yours is not, and the fix for that part does not exist on any git host yet. Check the first half today. Wait on the second half, and check again in a few months.

## Frequently asked questions

**Is my Git traffic to GitHub already post-quantum?**
Probably, if you use an SSH remote. GitHub switched on the hybrid mlkem768x25519-sha256 key exchange on October 14, 2026, and any OpenSSH client from version 10.0 onward negotiates it by default. Run ssh -v git@github.com and look for the kex: algorithm: line to confirm. HTTPS remotes do not get the same protection yet.

**Should I replace my Ed25519 key with a post-quantum one?**
Not for GitHub. OpenSSH 10.6 can generate a hybrid ssh-mldsa44-ed25519 key, but GitHub does not accept one yet, and neither does any other major git host as of early December 2026. Keep Ed25519 for GitHub. Use the new key type only on servers you run yourself where both ends speak OpenSSH 10.6.

**What happens on GitHub's December 9 brownout?**
GitHub temporarily switches off the ssh-rsa signature type and the diffie-hellman-group-exchange-sha256 key exchange, the same as it did on November 4. Anything still depending on those two algorithms fails to connect for the day. Both disappear permanently on January 13, 2027.

**Does the NSA advisory mean Ed25519 is broken?**
Nobody has confirmed that publicly. The NSA's December 2 advisory tells national security systems to flag EdDSA among other algorithms and move faster to post-quantum cryptography, while the joint statement the same day from the NSA, CISA, and the White House says the recent findings do not present an immediate and widespread threat. For a personal GitHub account, Ed25519 stays the right key for now.
