---
title: "Two IIS Zero-Days in One Week: Patch Now"
date: 2026-12-12 07:33:00 +0700
categories: [Security Tools]
tags: [iis, cve-2026-142748, cve-2026-105519, nemesiis, microsoft, windows-server, asp-net]
description: "Microsoft patched two actively exploited IIS flaws in three days. You need two separate updates, a restart, and fresh machine keys. Here is the full checklist."
author: tomas
image:
  path: /assets/img/posts/iis-zero-days-lead.svg
  alt: "Internet Information Services (IIS) Manager open on a Windows Server 2025 desktop (Screenshot: Microsoft Azure Marketplace)"
og_image: /assets/og/two-iis-zero-days-in-one-week-patch-now.png
faq:
  - q: "Do I need both the December 8 and December 10 updates?"
    a: "Yes. The December 8 .NET Framework update fixes NemesIIS, and the December 10 Windows update fixes CVE-2026-105519. Microsoft states explicitly that the two are separate, so installing only one leaves the other flaw open."
  - q: "Does CVE-2026-105519 affect my server?"
    a: "Only if your application uses ASP.NET Forms authentication together with configuration-based access restrictions on a protected endpoint. NemesIIS is the wider threat: it needs no application at all, just IIS with classic ASP.NET enabled."
  - q: "Why rotate machine keys after patching?"
    a: "Attackers have been stealing ASP.NET machine keys from compromised servers. A stolen key lets them forge ViewState tokens and run code again on a fully patched server, so the patch alone does not lock them out. Generate new keys after patching, then restart IIS."
  - q: "What is the deadline for patching?"
    a: "CISA put NemesIIS in its Known Exploited Vulnerabilities catalog on December 9 with a December 12 due date, and CVE-2026-105519 on December 10 with a December 13 due date. Those deadlines bind US federal agencies, but everyone else should treat them as the same urgency."
---

Microsoft patched two actively exploited IIS flaws in three days this week, and if you run a Windows web server, this is the one update cycle you do not postpone. The first bug, NemesIIS, lets an unauthenticated attacker run code on a stock IIS server with a single crafted request. The second, CVE-2026-105519, slipped past login rules on ASP.NET sites. Both are already being exploited, and CISA has put both in its Known Exploited Vulnerabilities catalog with deadlines of December 12 and 13.

Here is the part that caught me off guard, and the reason I am writing this instead of a one-paragraph news blurb: the two fixes are separate updates, and patching alone does not evict anyone who already got in. Attackers have spent the week stealing ASP.NET machine keys, and a stolen key lets them walk back into a fully patched server. So the job is patch both updates, restart, rotate the keys, then go hunting. Skip any of those steps and you have done the easy part and left the door open.

## Tuesday: NemesIIS, the bad one

NemesIIS is CVE-2026-142748, a code injection flaw in classic ASP.NET on .NET Framework, scored 9.8 out of 10. It was found by Adam Kues at Searchlight Cyber and fixed in Microsoft's December 8 Patch Tuesday release. I keep coming back to one detail: it works against the default configuration. No custom application, no misconfiguration, no login. A fresh Windows install with IIS and ASP.NET switched on is enough, and one unauthenticated HTTP request is all it takes.

That is why it went from disclosure to mass exploitation in about a day. Huntress observed attacks on December 9, and by the evening of December 10 it counted 3,247 impacted servers across roughly 2,945 organizations. The post-exploitation playbook is the usual grim list: web shells, cryptominers, Cobalt Strike, credential harvesting. CISA's catalog now flags NemesIIS as used in known ransomware campaigns, which is the part that turns a bad week into a worse one for anyone still unpatched.

![Rows of server racks in a data center](/assets/img/posts/iis-server-racks.svg){: width="350" }
*Server racks in a data center (Photo: EAS Summit)*

The scale is what makes this different from a normal Patch Tuesday scare. Censys counts around 2 million hosts running IIS and about 17.8 million IIS web properties. NemesIIS hits .NET Framework 3.5 and 4.6.2 through 4.8.1 on Windows 10, Windows 11, and Windows Server 2016 through 2025. ASP.NET Core and .NET 5 and later are not affected, and neither are servers that never enabled classic ASP.NET. If your shop still runs Exchange or SharePoint on premises, those inherit the flaw through the same runtime, so check them too.

## Thursday: the second zero-day

Two days later, Microsoft shipped an out-of-band update for a second exploited IIS flaw, CVE-2026-105519, scored 8.1. It is a path equivalence bug: the server treats two different-looking request paths as the same resource, which lets an unauthenticated request slip past the access rules in an application's configuration. Microsoft credits Kyle Huang and Yizhou Feng, both at Microsoft, along with Yangzheng Li, for reporting it.

This one is narrower than NemesIIS. It only bites when the application uses ASP.NET Forms authentication together with configuration-based access restrictions on a protected endpoint. Censys estimates about 72,000 IIS hosts present a login that looks like Forms authentication, a small slice of the total, but still a large number of real servers. Microsoft confirmed active exploitation and a public disclosure before the fix, which is why the update came outside the normal monthly schedule. Huntress reproduced the bypass in its lab and notes it has not yet seen the flaw exploited among its own customers, but Microsoft and CISA both treat it as actively exploited, so I would not wait for a second opinion.

## Two updates, not one

This is the trap. The December 10 update is cumulative for Windows, so if you missed Patch Tuesday it also pulls in the December 8 Windows fixes in a single install and a single restart. What it does not include is the .NET Framework fix for NemesIIS. Microsoft says so plainly in the update notes: the two are separate, and you need both.

| Windows version | December 10 update | Fixes |
| --- | --- | --- |
| Server 2016 | KB5143581 | CVE-2026-105519 |
| Server 2019 | KB5143582 | CVE-2026-105519 |
| Server 2022 | KB5143584 | CVE-2026-105519 |
| Server 2025 | KB5143580 | CVE-2026-105519 |
| Server 2025 hotpatch | KB5143588 | CVE-2026-105519, no restart needed |

On top of whichever of those applies, install the December 8 .NET Framework cumulative update for your version. The hotpatch build for Server 2025 is the one exception to the restart rule; everything else needs a restart before the fix takes effect, and Microsoft is blunt about it: you are not protected until the restart is complete. Patch internet-facing servers first, then anything hosting business-critical applications, then the rest.

## The part everyone skips: machine keys

Patching closes the hole. It does not remove anyone who already climbed through it, and this week the intruders have been after something specific: ASP.NET machine keys. Huntress and other researchers have watched attackers search configuration files, memory, and IIS folders for them, and drop small webshells into subfolders like aspnet_client and App_Start that survive the patch.

A machine key is the secret that protects ViewState and session data in classic ASP.NET. With it, an attacker can forge ViewState tokens and run code again on a server you just patched. Nobody has publicly reported that follow-up attack happening yet, but the key theft is confirmed, and the capability is real. That is why CISA's guidance ends with a step most admins will be tempted to skip: after patching, rotate the ASP.NET machine keys, then restart IIS. Do it on every internet-facing server that was exposed and unpatched after December 8, even if you found no sign of compromise. On a web farm, use the same new key on every server.

![IIS Manager showing the server home page with its feature icons](/assets/img/posts/iis-manager-features.svg){: width="350" }
*IIS Manager on a Windows server (Screenshot: Sherman Loan)*

While you are in there, look at the logs. CISA suggests reviewing IIS, reverse-proxy, and HTTPERR logs for odd requests carrying encoded quotation marks, Unicode punctuation, or line separators in URL paths. Those are the fingerprints of the NemesIIS request shape. Check the worker process for unexpected child processes, and look for new .aspx files in folders that should not have them. If anything looks off, treat the box as compromised and run incident response instead of just patching over it.

## What to do right now

1. Install the December 8 .NET Framework update for NemesIIS on every IIS server running classic ASP.NET.
2. Install the December 10 Windows update for CVE-2026-105519 (the KB for your Server version is in the table above).
3. Restart the server, or the hotpatch build if you run Server 2025 hotpatch. Verify both updates show as installed.
4. Rotate the ASP.NET machine keys on every exposed server, then restart IIS so the new keys take effect.
5. Hunt: check IIS and HTTPERR logs for encoded quotes and odd punctuation in paths, look for webshells in IIS subfolders, and review for new admin accounts or scheduled tasks.
6. If you cannot patch immediately, put a WAF rule in front of the server to block exploitation attempts. That buys time, it does not replace the patch.

Two zero-days in one week is a bad draw, but the fix is straightforward and the deadlines are public: December 12 for NemesIIS, December 13 for the second flaw. The servers that get hurt worst this week will not be the ones that patched late. They will be the ones that patched and stopped there, never rotating the keys or checking whether someone had already been inside.

## Frequently asked questions

**Do I need both the December 8 and December 10 updates?**
Yes. The December 8 .NET Framework update fixes NemesIIS, and the December 10 Windows update fixes CVE-2026-105519. Microsoft states explicitly that the two are separate, so installing only one leaves the other flaw open.

**Does CVE-2026-105519 affect my server?**
Only if your application uses ASP.NET Forms authentication together with configuration-based access restrictions on a protected endpoint. NemesIIS is the wider threat: it needs no application at all, just IIS with classic ASP.NET enabled.

**Why rotate machine keys after patching?**
Attackers have been stealing ASP.NET machine keys from compromised servers. A stolen key lets them forge ViewState tokens and run code again on a fully patched server, so the patch alone does not lock them out. Generate new keys after patching, then restart IIS.

**What is the deadline for patching?**
CISA put NemesIIS in its Known Exploited Vulnerabilities catalog on December 9 with a December 12 due date, and CVE-2026-105519 on December 10 with a December 13 due date. Those deadlines bind US federal agencies, but everyone else should treat them as the same urgency.
