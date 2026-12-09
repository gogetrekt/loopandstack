---
title: "SQLite 3.55 Was Partly Written by AI"
date: 2026-12-09 20:55:00 +0700
categories: [Dev Tools]
tags: [sqlite, sqlite-3-55, ai-assisted-development, databases, richard-hipp]
description: "SQLite 3.55.0 is the first release shaped by AI coding agents, after a flood of machine-written bug reports forced the world's most-used database to change how it works."
author: priya
image:
  path: /assets/img/posts/sqlite-355-ai-code-lead.svg
  alt: "Lines of code glowing on a laptop screen at night (Photo: Adobe Stock)"
og_image: /assets/og/sqlite-3-55-was-partly-written-by-ai.png
faq:
  - q: "Did AI write SQLite 3.55?"
    a: "Not on its own. AI agents proposed patches and test cases, but every change was reviewed and committed by a human developer. Creator Richard Hipp put it plainly on the SQLite forum: the developers are still in control, and the developers still do all the check-ins."
  - q: "Why did SQLite start using AI at all?"
    a: "A flood of machine-written bug reports started in mid-October 2026. The small team went from three or four reports a day to dozens, sometimes more than 40, and most of the triage fell to Hipp himself. Using coding agents was the only way to keep up."
  - q: "What is SQLITE_LIMIT_CTES?"
    a: "A new run-time limit in 3.55.0 that caps how many common table expressions one SQL statement can use. Nested CTE joins can make the cursor count explode, so the limit stops hostile SQL from turning into a denial-of-service attack."
  - q: "Should I upgrade to SQLite 3.55?"
    a: "Yes, it is a normal upgrade for most apps, with faster joins, LIKE/GLOB, and integrity checks. If your app runs SQL from untrusted sources, look at SQLITE_LIMIT_CTES first, since that is the change aimed directly at you."
---

SQLite 3.55.0 shipped on December 7, and it is the first SQLite release that was not written entirely by humans. Version 3.54.1, from October 16, was the last one. That is the headline, and my verdict up front is that the change is smaller and stranger than it sounds. No robot took over the codebase. The team turned to AI because AI would not leave them alone.

I keep coming back to that detail, because it flips the usual story. This was not a project chasing a trend. It was the most conservative codebase in software, a database its creator has promised to support until 2050, getting swamped by the very thing it now uses.

## The flood started in October, and nobody knows why

Something happened in the middle of October, and Hipp himself says he does not know what. Before that, the team handled three or four bug reports a day. Then the reports started arriving in large numbers, dozens a day, sometimes more than 40. On the morning of December 3, the day Hipp sat down for a video interview with HackerNoon, thirteen had already come in. Most of them were not written by a person.

That matters because SQLite is a tiny project. Six committers, about three of them active, and most significant bug work falls to Hipp and Dan Kennedy. Every report still has to be read, classified, and answered when it is real. Many of the machine-written ones are not real. Some are trivial corner cases a human tester would never bother hitting. Some are not bugs at all, just a model misreading the documentation. But each one still costs a human an hour of attention, and the hours added up fast enough that Hipp told the interviewer his weekly runs had dropped from 30 or 35 miles to about 15.

The project had already tried to route around the problem. Back on May 17, Hipp split the forums: machine-generated reports, from AI agents, fuzzers, and static analyzers, go to a dedicated bug forum at sqlite.org/bugs, while the main forum stays for human users. It helped. It did not stop the flood.

![A modern data center aisle lined with server racks](/assets/img/posts/sqlite-355-datacenter.svg){: width="350" }
*SQLite runs on more devices than any other database engine, which is why a bug-report flood aimed at it lands so hard. (Photo: Kalagenset)*

## So the team started using the machine back

Here is the part the headlines keep getting wrong, and Hipp corrected it himself on the SQLite forum on December 6. The code on trunk is being developed "with the support and assistance of LLM tools." That is different, he wrote, from code developed "by LLM tools." Then the line that settles it: "The developers are still in control. The developers still do all the check-ins."

The workflow he described to the interviewer is a loop, not a handoff. A bug report goes to an agent, the agent proposes a patch and some test cases, and Hipp pushes back. He asks whether that is the right way to do it, suggests another way, and goes back and forth several times before anything lands. A typical fix is one or two lines of code plus thirty or forty lines of new tests, and the agents, he says, are very good at writing that test code. One morning during the interview week, a report against an old, undocumented extension went to Claude and a solution came back in two minutes. He checked it in.

The guardrails are the interesting part, and I think they are the reason this works at all. Open-loop agents failed; Hipp's description of that experiment was unkind. The agents run on disposable cloud servers that hold no passwords, no customer data, and nothing proprietary. Every patch still gets measured against the byte-count gate the project has applied for two decades, because the library has to stay small enough for the devices it lives in. And the project's own rules for agents, written down in its AGENTS.md, say plainly that agents must not commit changes unless asked, that patches are proof of concept the developers rewrite from scratch, and that no agent may file more than one bug report in 24 hours without approval. Every report needs a reproducible test case.

That is the model I would steal if I ran a project like this. Not "AI writes the code now" but "AI does the first draft of the boring part, under a human who has spent 25 years learning exactly how this code should look." Hipp's own test for success is a good one: "You cannot tell which part is written by us and which part is written by the agents. If you can tell, then we have not done it right."

## What 3.55 actually ships

The process story is the news, but 3.55 is a real release, and the changelog reads like a project that spent two months fighting hostile input. The [release notes](https://sqlite.org/releaselog/3_55_0.html) say it plainly: "Countless fixes for obscure AI-discovered bugs."

The headline change is a new limit, SQLITE_LIMIT_CTES, which caps how many common table expressions a single SQL statement can use. Nested joins of CTEs can make the number of cursors SQLite needs explode exponentially, so a crafted query can turn into a denial-of-service attack against any app that runs SQL it did not write. The limit stops statement compilation as soon as the count approaches the cap. If your app only runs its own queries, you will never notice it. If it runs SQL from untrusted sources, or from AI agents generating queries on the fly, this one is aimed at you.

The same defensive instinct runs through the rest of the release. DDL statements are now blocked while another statement on the same connection is part-way through writing to the table being modified, or while a prepare is running. Defensive mode blocks CREATE INDEX on shadow tables. And in my favorite detail of the whole release, the developers removed two extensions, dbdump.c and vtshim.c, from the source tree specifically so they would no longer be a target of AI-powered bug scanners. The code still exists in older checkouts. They deleted working code to make the scanners go away.

Testing got a serious upgrade too, about 10,000 lines of new CLI-based tests. The command line shell gained conditional scripting with .if, .elseif, .else, and .endif, a capable(X) function so scripts can check compile-time options, a .safe mode that .recover scripts now start with, and a --runtests option. On performance, the release brings a tree-tracker join optimization, partial indexes that can now act as covering indexes, and faster LIKE/GLOB matching, materialized CTEs, and integrity checks. The default memory-mapped database size rises to 64 GiB. JSON functions now accept integer literals too large for a 64-bit signed integer, treating them as the nearest floating-point value, and PRAGMA integrity_check now catches surplus entries in a partial index.

For scale, the project counts about 156,000 lines of production C checked by roughly 92 million lines of test code, scripts, and data, close to 590 times as much. Hipp cautions that much of that total is test data rather than executable test code, but either way, the ratio explains why the agents are so good at writing tests for this codebase. The tests are the project.

![A close-up of a laptop screen showing syntax-highlighted code](/assets/img/posts/sqlite-355-code-closeup.svg){: width="350" }
*A typical AI-assisted fix in this release is one or two lines of code and thirty or forty lines of new tests. (Photo: StockCake)*

## The one question nobody can answer yet

There is a loose end, and to the project's credit it is not hiding it. SQLite is public domain software, a status the project has guarded for 25 years. Hipp says the team is "operating under the assumption that agentic code is public domain," while acknowledging that its legal status is not settled. That is an honest answer to a question the law has not answered for anyone yet, and it is braver than pretending the question does not exist.

I think that is the right way to read this whole release. SQLite did not adopt AI because it believes in AI. It adopted AI because the flood left it no choice, and it adopted it on terms a careful maintainer would recognize: humans review, humans commit, agents run in a sandbox, and the code has to be indistinguishable from the code that was already there. Other projects will face the same flood. Most of them do not have Hipp's discipline. This release is the example to copy, and the warning is that copying the tooling without the guardrails is how you end up with a codebase nobody can vouch for.

Upgrade normally. If you run untrusted SQL, read up on SQLITE_LIMIT_CTES first. And the next time an AI-written bug report lands in your inbox, remember the team that got thousands of them and answered by putting the machine to work, on a very short leash.

## Frequently asked questions

**Did AI write SQLite 3.55?**

Not on its own. AI agents proposed patches and test cases, but every change was reviewed and committed by a human developer. Creator Richard Hipp put it plainly on the SQLite forum: the developers are still in control, and the developers still do all the check-ins.

**Why did SQLite start using AI at all?**

A flood of machine-written bug reports started in mid-October 2026. The small team went from three or four reports a day to dozens, sometimes more than 40, and most of the triage fell to Hipp himself. Using coding agents was the only way to keep up.

**What is SQLITE_LIMIT_CTES?**

A new run-time limit in 3.55.0 that caps how many common table expressions one SQL statement can use. Nested CTE joins can make the cursor count explode, so the limit stops hostile SQL from turning into a denial-of-service attack.

**Should I upgrade to SQLite 3.55?**

Yes, it is a normal upgrade for most apps, with faster joins, LIKE/GLOB, and integrity checks. If your app runs SQL from untrusted sources, look at SQLITE_LIMIT_CTES first, since that is the change aimed directly at you.
