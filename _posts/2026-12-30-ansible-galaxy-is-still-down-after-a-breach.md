---
title: "Ansible Galaxy Is Still Down After a Breach"
date: 2026-12-30 13:38:00 +0700
categories: [Dev Tools]
tags:
  - ansible
  - ansible-galaxy
  - red-hat
  - supply-chain
  - github
description: "Ansible Galaxy has been offline since December 26 after a breach exposed admin and GitHub tokens in public logs. What happened, and the checks worth doing now."
author: priya
image:
  path: /assets/img/posts/ansible-galaxy-breach-lead.svg
  alt: "An Ansible Galaxy import log showing an ansible-doc error above a Completed status (Screenshot: Lava Security)"
og_image: /assets/og/ansible-galaxy-is-still-down-after-a-breach.png
faq:
  - q: "Is Ansible Galaxy back online?"
    a: "No. Galaxy went offline on December 26 and the Ansible Community team says it will stay offline during the investigation, with no return date given. The next Ansible community package, 15.2.0, and collection releases such as community.general 14.2.0 are waiting on its return."
  - q: "Were any Ansible collections tampered with?"
    a: "That has not been established. StepSecurity recovered 1,026 collection versions published between December 7 and 26 and found no malicious change to any collection a user would install, but it is explicit that this is not an all-clear. Only Red Hat's forensic work can answer it fully."
  - q: "What should I do if I downloaded collections in December?"
    a: "Inventory everything your machines and CI pipelines fetched from Galaxy since December 7, including re-downloads of pinned versions, and compare the files against a source outside Galaxy, such as the maintainer's git release tag. Keep your build logs and cached archives rather than purging them."
  - q: "I signed in to Galaxy with GitHub. Am I affected?"
    a: "Possibly, even if you downloaded nothing. Lava Security says the public import logs exposed 62 GitHub user tokens. Revoke the Ansible Galaxy app under GitHub Settings, then Applications, then Authorized OAuth Apps, and rotate any Galaxy API token you use for publishing."
---

Ansible Galaxy, the public registry where most teams download Ansible collections and roles, has been offline since December 26, and there is still no date for its return. If your CI pipeline fetches collections at build time, you already know this. The part worth your attention is why it is down, because the answer involves your GitHub account, not just Red Hat's servers.

Here is the short version. Security firm [Lava Security](https://lava.security/blog/ansible-galaxy-zero-day-breach) says an attacker ran code on Galaxy's production servers on December 7, and that the output, including administrator credentials and users' GitHub tokens, sat in Galaxy's public import logs for 19 days. The [Ansible Community team](https://forum.ansible.com/t/galaxy-ansible-com-currently-down/47041) has confirmed a security incident, rotated credentials, and invalidated every Galaxy session. It has not confirmed Lava's details, and nobody has shown that any token was used or any collection was altered. I cover developer tools for a living, and that gap between what researchers can prove and what the operator will say is the story here.

![Timeline of the Ansible Galaxy breach from December 7 to December 30](/assets/img/posts/ansible-galaxy-breach-timeline.svg)
*Sixteen minutes of uploads, then 19 days of nobody noticing. (Chart: loop and stack)*

## A help text that ran code

Galaxy processes every uploaded collection on its own servers with a background import worker. One of the worker's jobs is collecting documentation, and for that it runs ansible-doc, the tool that prints a module's help text. A module's documentation can point to a documentation fragment, which is a Python file, and that file can come from the uploaded collection itself.

You can probably see where this goes. Reading the help text meant importing the fragment, and importing a Python file runs its top-level code. Lava says the attacker put the payload in that fragment, so Galaxy's own worker executed it. Nobody had to install anything or run a playbook. The collections were near-empty shells with names like exfilpoc and exfilprobe, six of them in 14 versions, uploaded between 09:02 and 09:18 UTC on December 7.

Then Galaxy helpfully published the results. When ansible-doc failed, the error output was copied into the collection's public import log, and the import was still marked Completed. The attacker did not need a command-and-control server. The registry was the drop box.

![Diagram of the four steps in the Ansible Galaxy attack](/assets/img/posts/ansible-galaxy-attack-chain.svg)
*Three failures had to line up: code execution, production credentials, and a public log. (Diagram: loop and stack)*

## What was in the logs

This is where it stops being an outage story. According to Lava's technical report, the logs exposed 31 Galaxy API tokens, including tokens for 12 administrators, and an administrator can publish to any namespace. They also exposed 62 GitHub user tokens, the production database password, an AWS access key pair, the client secret for Galaxy's GitHub OAuth app, Galaxy's Django secret key, its Redis password, and password hashes for four administrators. The attacker's code also counted the database: 38,215 user accounts, 6,686 API tokens, and 20,432 linked GitHub accounts.

Two boundaries matter, and I want to be careful with both. First, exposure is not use. Lava says the attacker's attempts to create a new AWS key and assume other roles were denied, and there is no public evidence that any token was used. Second, Red Hat and the Ansible Community team have not officially confirmed the token exposure at all. Their notice, last updated December 28 at 14:20 UTC, confirms the incident and the containment steps and nothing more. Lava found the compromise on December 26, reported it to Red Hat the same day, and Galaxy went offline that afternoon, initially described as maintenance. On December 27, Red Hat turned off ansible-doc for uploads in the public galaxy_ng configuration.

![An Ansible Galaxy collection page with Install and Import log tabs](/assets/img/posts/ansible-galaxy-collection-page.svg)
*The Import log tab is where the attacker read the results. It was public. (Screenshot: Lava Security)*

## The question everyone actually has

If you run Ansible, your question is not about Red Hat's AWS keys. It is whether a collection you downloaded in December was quietly replaced, because automation code runs with serious privileges, often across thousands of servers at once.

The best public answer so far comes from [StepSecurity](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure), which recovered 1,026 collection versions that Galaxy published between December 7 and 26 from public mirrors and checked every one. Of those, 374 matched their maintainers' git release tags file for file, and the other 652 were compared against their previous versions, with about 700 dependency and metadata changes reviewed. It found no malicious change to any collection a user would install. For 150 popular collections, 487 versions also matched byte for byte across a second mirror.

That is genuinely reassuring, and StepSecurity still refuses to call it an all-clear, which is the right call. A mirror audit covers what mirrors preserved. It cannot see Galaxy's internal database or storage logs. Pinning a version does not settle it either: for unsigned collections, Ansible's verification checks your files against Galaxy's own copy, so a registry that replaced both the files and their checksums would pass its own check. Compare against a source outside Galaxy, such as the maintainer's git tag, or you are asking the suspect to vouch for itself.

## What to do this week

Four things, in order of how much they matter.

First, if you have ever signed in to Galaxy with GitHub, revoke the Ansible Galaxy app in your GitHub settings under Applications, then Authorized OAuth Apps. Do this even if you downloaded nothing in December. The 62 exposed GitHub tokens are the one part of this breach that reaches into accounts Red Hat does not control, and revoking takes a minute. We wrote yesterday about [GitHub blocking leaked tokens on push](/posts/github-now-blocks-leaked-anthropic-tokens/), but that protection covers tokens committed to repositories, not OAuth tokens sitting in someone else's log.

Second, rotate any Galaxy API token you use for publishing, once Galaxy is back and issuing them again.

Third, inventory what you fetched. Find everything your machines and CI pipelines downloaded from Galaxy since December 7, including re-downloads of pinned versions, and keep the build logs and cached archives instead of purging them. Ansible leaves a small record per installed collection, so `ansible-galaxy collection list` plus the install records beside each collection will get you most of the way there.

Fourth, if you run your own galaxy_ng or Private Automation Hub, set `run_ansible_doc = False` in `/etc/galaxy-importer/galaxy-importer.cfg` and rotate the credentials your import workers hold. The same importer ships in the self-hosted products, so the same hole likely exists there until Red Hat ships a proper fix.

## The outage is the smaller problem

Galaxy being down is painful in a mundane way. Builds fail, and releases queue up behind it: Felix Fontein from the Ansible Steering Committee noted that the community package 15.2.0 and collection releases like community.general 14.2.0 all wait for Galaxy to return. If your pipelines depend on a free community registry at deploy time, this is your reminder to cache or mirror what you ship. That lesson is cheap and obvious.

The harder problem is trust. A registry's whole job is vouching for code, and for 19 days this one's public logs contained the keys to publish as anyone. The researchers have done the explaining so far, in detail, with receipts. The operator has confirmed an incident and gone quiet. Until Red Hat publishes what its forensics found, including whether those tokens were touched, every team that pulled collections in December is doing its own incident response on partial information. That, more than the downtime, is what Galaxy will have to earn back.

## Frequently asked questions

**Is Ansible Galaxy back online?**

No. Galaxy went offline on December 26 and the Ansible Community team says it will stay offline during the investigation, with no return date given. The next Ansible community package, 15.2.0, and collection releases such as community.general 14.2.0 are waiting on its return.

**Were any Ansible collections tampered with?**

That has not been established. StepSecurity recovered 1,026 collection versions published between December 7 and 26 and found no malicious change to any collection a user would install, but it is explicit that this is not an all-clear. Only Red Hat's forensic work can answer it fully.

**What should I do if I downloaded collections in December?**

Inventory everything your machines and CI pipelines fetched from Galaxy since December 7, including re-downloads of pinned versions, and compare the files against a source outside Galaxy, such as the maintainer's git release tag. Keep your build logs and cached archives rather than purging them.

**I signed in to Galaxy with GitHub. Am I affected?**

Possibly, even if you downloaded nothing. Lava Security says the public import logs exposed 62 GitHub user tokens. Revoke the Ansible Galaxy app under GitHub Settings, then Applications, then Authorized OAuth Apps, and rotate any Galaxy API token you use for publishing.
