---
title: "OpenProject and XWiki Take On Jira"
date: 2026-12-15 15:41:02 +0700
categories: [Dev Tools]
tags: [openproject, xwiki, jira, confluence, atlassian, open-source, self-hosting]
description: "Twelve European organizations are co-funding OpenProject and XWiki as a Jira and Confluence exit before Atlassian's 2029 deadline. Here is what the money buys, and where the free stack still has a paywall."
author: priya
image:
  path: /assets/img/posts/openproject-xwiki-jira-lead.svg
  alt: "An OpenProject work package with its Wikis tab open, showing a linked XWiki page and a Referenced in entry (Screenshot: OpenProject)"
og_image: /assets/og/openproject-and-xwiki-take-on-jira.png
faq:
  - q: "Can OpenProject and XWiki replace Jira and Confluence today?"
    a: "For many teams, yes, with planning. OpenProject covers work packages, Gantt charts, Scrum and Kanban boards, backlogs, and time and cost tracking. XWiki covers pages, permissions, history, and structured documentation. The migration tools are the constraint: OpenProject's Jira Migrator is still in beta, and XWiki's Confluence Migration Toolkit is a paid package with a free trial of one space and 200 pages per run."
  - q: "What does the TOSIT and Cigref co-funding actually pay for?"
    a: "Twelve organizations signed three-year subscriptions covering both tools, with revenue split equally between OpenProject GmbH and XWiki SAS and one-third reinvested in a shared roadmap, according to XWiki's answers to reporters. The funded work stays under OpenProject's GPLv3 and XWiki's LGPL 2.1 licenses, so non-funders get the improvements too. The organizations are unnamed and the total amount is undisclosed."
  - q: "Is the OpenProject and XWiki integration free?"
    a: "No. Both core products are free to self-host, but the native integration is paid on both sides. OpenProject requires its Corporate Enterprise plan, which starts at 250 users and is priced on request. XWiki's OpenProject Integration (Pro) starts at 95 euros per year depending on users and support level. Without those plans, the two tools run side by side without the linked Wikis tab and embedded work packages."
  - q: "When does Jira Data Center stop working?"
    a: "Atlassian's own timeline sets end of life for March 28, 2029 at 23:59 Pacific time. On that date Data Center subscriptions and Marketplace app licenses expire and the products become read-only. Earlier milestones matter too: sales to new customers ended March 30, 2026, and sales and expansions for existing customers end March 30, 2028."
---

Twelve large European organizations just agreed to pay, together, for an exit from Atlassian. That sentence is the whole story, and it is more interesting than the usual "open source alternative launches" headline, because nobody launched anything. OpenProject and XWiki have existed for years. What changed on December 8 is that the customers started funding the roadmap.

Here is my verdict up front. If you run Jira and Confluence on your own servers, this pairing is now the most credible self-hosted exit available, and the funding makes it more credible, not less. I would not migrate a huge, heavily customized Jira estate this quarter. I would start a pilot this quarter, because the deadline is real and the migration tooling is still catching up. Those two positions fit together fine.

## The deadline is doing the persuading

Atlassian announced in September 2025 that its Data Center products reach end of life on March 28, 2029. [Atlassian's own timeline](https://www.atlassian.com/migration) is blunt about what that means: subscriptions and Marketplace app licenses expire, and Jira and Confluence become read-only. Sales to new customers already ended on March 30, 2026. Existing customers lose the ability to buy expansions on March 30, 2028.

For organizations that self-host because of data control, legal exposure, or cost predictability, Atlassian's preferred answer, move to Cloud, is the one option they already rejected. So the choice is a different vendor's cloud or a platform they run themselves. [The December 8 press release](https://www.openproject.org/press/press-release-openproject-eurocommons/), led by TOSIT with support from Cigref, frames it exactly that way: migrations at this scale take years, so the alternative has to be credible now, with the features members rank as critical shipping through 2027.

![Timeline of the Atlassian exit: the December 2026 co-funding announcement, critical features through 2027, Atlassian ending Data Center sales to existing customers on March 30 2028, and Data Center end of life on March 28 2029](/assets/img/posts/openproject-xwiki-timeline.svg)
*Dates from Atlassian's published Data Center timeline and the TOSIT and Cigref announcement of December 8, 2026.*

## What the money actually buys

TOSIT is a French association of large public and private organizations that pools open source work; Cigref is the association of large French companies and public bodies that use digital services. Their members wrote a shared needs analysis and roadmap, then put money behind it.

The mechanics, from XWiki's answers to reporters after the announcement: 12 organizations signed three-year subscriptions covering both products, revenue split equally between OpenProject GmbH in Berlin and XWiki SAS in Paris, with one-third of that revenue reinvested directly in roadmap development. The participating organizations are unnamed for confidentiality reasons, and the total committed amount is undisclosed. I would like both numbers. Their absence is the weakest part of the announcement, and you should weigh it.

What I like is the licensing term, stated in the press release itself: work funded through the collaboration stays under OpenProject's GPLv3 and XWiki's LGPL 2.1, benefiting the wider community. Funders shape priorities and get support and gap analyses; they do not get a private fork. Other European organizations can join through EuroCommons, the Caisse des Dépôts initiative, starting with a registration of intent rather than a funding commitment.

This is also the second big European procurement signal in three weeks. On November 23, OpenProject announced it had won Lot 4 of ITZBund's Europe-wide tender, making it the German federal IT provider's open source issue tracker, with Jira migration services, training, support, and further development in the framework agreement (EU contract award notice 777311-2026). The tender explicitly targeted complex Jira estates, including ScriptRunner extensions, and required proven upstream contributions. German press reports put the framework at up to 150,776 person-hours over four years across as many as 1,450 instances. That is a government buying migration capacity, which is exactly the part most Jira exits underestimate.

## OpenProject takes the Jira chair

OpenProject is the project management half: work packages (its name for issues and tasks), Gantt charts and timelines, Scrum and Kanban boards, backlogs with sprint goals, time and cost tracking, meetings, and a built-in wiki. It covers classic, agile, and hybrid planning in one tool, which is a genuine difference from Jira rather than a missing feature. Teams that live in Gantt charts will feel at home; teams that live in Jira's workflow editor will have opinions.

The current release, 18.0 from December 2 (18.0.2 landed December 9), is a good snapshot of where the product is heading. Sprint reports with burnup and burndown charts are in the free Community edition. Work package type variants let each project adapt fields and forms without multiplying types. The MCP server, for connecting external AI assistants, moved into Community too. Velocity and epic progress charts sit in the paid Professional tier.

![The OpenProject 18.0 sprint report showing a sprint goal, scope change counters, completed and unfinished work, and a burnup chart](/assets/img/posts/openproject-xwiki-sprint-report.svg)
*OpenProject 18.0's sprint report, with scope changes and a burnup chart. The basic report is in the free Community edition. (Screenshot: OpenProject)*

## XWiki takes the Confluence chair

XWiki, founded in 2004, is the knowledge half: pages and spaces, real-time collaborative editing, comments, version history with authors and timestamps preserved, granular permissions per wiki, space, page, or group, and structured data through forms, templates, and its App Within Minutes builder. It is the open source wiki closest to Confluence in scope, and it has been migrating Confluence customers for years. XWiki reports more than 230 completed Confluence migrations using its tools and support.

The two companies formalized their partnership in July 2025, committing to joint integration development and mutual support reselling. The integration now runs both ways. In OpenProject, a Wikis tab on each work package lets you create or link XWiki pages, reference them in descriptions, and see which XWiki pages mention the work package. In XWiki, the OpenProject Integration (Pro) displays work packages as tables, cards, charts, or calendar views inside pages, and you can insert one by typing # followed by three characters, or turn selected text into a new work package. Each user connects accounts over OAuth 2.0, and both systems keep enforcing their own permissions.

![The XWiki page editor with the insert menu open, showing options for lists, tables, quotes, and info boxes on a project documentation page](/assets/img/posts/openproject-xwiki-editor.svg)
*XWiki's editor on a documentation page. Confluence users get the familiar pieces: visual editing, templates, comments, and full version history. (Screenshot: XWiki)*

## The seam: the joined-up stack is not the free stack

Here is the part the sovereignty pitch tends to skip, and it matters for budgeting. Both core products are free to self-host: OpenProject Community and XWiki Standard cost nothing but your infrastructure. The integration between them is paid on both sides.

On the OpenProject side, the native XWiki integration is a Corporate Enterprise add-on. Corporate starts at 250 users and is priced on request, on top of published tiers of 5.95 euros (Basic), 10.95 euros (Professional), and 15.95 euros (Premium) per user per month. On the XWiki side, the OpenProject Integration (Pro) starts at 95 euros per year depending on users and support level, and is included in XWiki Pro and Confluence Migration Toolkit packages.

So a 40-person company can run both tools for free, but it cannot have the linked Wikis tab and embedded work packages without stepping into a 250-user-minimum quote conversation. I find that pricing shape hard to defend for smaller teams, and it is the single most likely reason a pilot stalls. The funded roadmap may change this over time; today, price the integration before you promise it to anyone.

| Role | Atlassian | Open source pair | Migration tool | Watch out for |
| --- | --- | --- | --- | --- |
| Project work | Jira | OpenProject (GPLv3) | Jira Migrator, beta | Jira Cloud sources not supported |
| Knowledge base | Confluence | XWiki (LGPL 2.1) | Confluence Migration Toolkit | Paid package, 200-page free trial |
| The link between them | Native | Wikis tab and embedded work packages | OAuth 2.0, per user | OpenProject Corporate plan, 250-user minimum |

## Migration is the hard part, and both tools admit it

OpenProject's Jira Migrator connects to Jira Server and Data Center 10.x and 11.x with an administrator's personal access token. It imports selected projects, issues with descriptions, history, comments and attachments, users and groups, statuses, types, and the custom fields that have an OpenProject equivalent. Version 18.0 added issue relationships, tracked time, labels, watchers, inline images, and resolution data. It is still in beta, OpenProject recommends test setups, and it does not support Jira Cloud sources. It is a one-way import, not a sync service, so a staged migration needs a cutover plan for anything changed after the pilot import. Workflow migration and board migration sit on the Q2 2027 roadmap, with better status, type, and custom field mapping planned for Q1 2027. If your Jira depends on ScriptRunner automations, that roadmap is your schedule.

XWiki's Confluence Migration Toolkit is further along. It imports pages, attachments, comments, history, users, groups, permissions, and metadata, supports batch imports, and repairs references between separately imported spaces. XWiki says the toolkit supports 147 Confluence macros, with partial handling for 140 more, and 2026 updates added macros like ui-button, ui-tabs, and ui-steps plus experimental Confluence Cloud CSV support. The free trial covers one space and 200 pages per run, which is enough to learn whether your macros survive. Budget for the paid toolkit after that; it is included in XWiki's Business and Enterprise plans and priced per year by user count.

One honest gap applies to the pair together: preserving Jira-to-Confluence links as OpenProject-to-XWiki links is not guaranteed automatically. XWiki's own guidance says it depends on how links are stored across issues, pages, macros, and app data, and has to be tested per environment. Test it with your ugliest project, not your cleanest one.

## Who should move, and who should wait

Move first if you self-host Data Center today, your workflows are mostly standard, and your deadline pressure is regulatory or contractual. The pilot path is cheap: stand up both free editions, run the migrators against a representative project and space, and read the migration reports before you commit to anything. The 2027 feature wave and the German federal framework both work in your favor if you start while there is still slack.

Wait, or budget for professional migration help, if your Jira runs on ScriptRunner, marketplace apps with no open source equivalent, or Jira Cloud. Cloud sources are simply not supported by the migrator today, and no amount of European funding changes that this quarter.

We have watched a decade of "Jira killer" launches die on migration tooling and on the boring question of who pays for maintenance in year four. This announcement answers the second question with signed subscriptions and answers the first with a funded roadmap and a federal tender. That is why I take it seriously. The tools still have to earn the migration, project by project. But for the first time, the money, the deadline, and the software are all pointing the same way.

## Frequently asked questions

**Can OpenProject and XWiki replace Jira and Confluence today?**

For many teams, yes, with planning. OpenProject covers work packages, Gantt charts, Scrum and Kanban boards, backlogs, and time and cost tracking. XWiki covers pages, permissions, history, and structured documentation. The migration tools are the constraint: OpenProject's Jira Migrator is still in beta, and XWiki's Confluence Migration Toolkit is a paid package with a free trial of one space and 200 pages per run.

**What does the TOSIT and Cigref co-funding actually pay for?**

Twelve organizations signed three-year subscriptions covering both tools, with revenue split equally between OpenProject GmbH and XWiki SAS and one-third reinvested in a shared roadmap, according to XWiki's answers to reporters. The funded work stays under OpenProject's GPLv3 and XWiki's LGPL 2.1 licenses, so non-funders get the improvements too. The organizations are unnamed and the total amount is undisclosed.

**Is the OpenProject and XWiki integration free?**

No. Both core products are free to self-host, but the native integration is paid on both sides. OpenProject requires its Corporate Enterprise plan, which starts at 250 users and is priced on request. XWiki's OpenProject Integration (Pro) starts at 95 euros per year depending on users and support level. Without those plans, the two tools run side by side without the linked Wikis tab and embedded work packages.

**When does Jira Data Center stop working?**

Atlassian's own timeline sets end of life for March 28, 2029 at 23:59 Pacific time. On that date Data Center subscriptions and Marketplace app licenses expire and the products become read-only. Earlier milestones matter too: sales to new customers ended March 30, 2026, and sales and expansions for existing customers end March 30, 2028.
