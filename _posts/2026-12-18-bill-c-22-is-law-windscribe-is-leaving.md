---
title: "Bill C-22 Is Law. Windscribe Is Leaving."
date: 2026-12-18 19:19:00 +0700
categories: [Security Tools]
tags: [bill-c-22, lawful-access-act, windscribe, vpn, canada, privacy, metadata]
description: "Canada's Lawful Access Act received Royal Assent on December 16, and Windscribe announced the same day that it is moving out. Here is what the law actually does, what starts in June 2027, and what has not changed yet."
author: tomas
image:
  path: /assets/img/posts/windscribe-leaving-canada-lead.svg
  alt: "Windscribe's mascot heads for the border in the company's own announcement graphic. Image: Windscribe"
og_image: /assets/og/bill-c-22-is-law-windscribe-is-leaving.png
faq:
  - q: "Is Bill C-22 in force now?"
    a: "It is law, but its main powers are not switched on yet. Bill C-22, the Lawful Access Act, received Royal Assent on December 16, 2026. Part 1, the new subscriber information powers, comes into force on June 14, 2027, the 180th day after assent. Part 2, the provider obligations and metadata retention framework, starts on a date cabinet sets by order, and the regulations that name core providers and specific duties still have to be written."
  - q: "Does Bill C-22 force VPNs to log users for six months today?"
    a: "No. Six months is a ceiling, not a duty in force. Part 2 allows future regulations for designated core providers, or a ministerial order to a single provider lasting up to two years, to require retention of categories of metadata for reasonable periods not exceeding six months. No core provider classes have been designated yet, no such regulation is in force, and Windscribe itself says it would first have to be served an order or covered by regulations."
  - q: "Why is Windscribe leaving Canada?"
    a: "Windscribe says Bill C-22 could let the government order it to start collecting user metadata while staying silent about the order. The company, founded in Toronto in 2016, says it has answered 671 law enforcement data requests since the start of 2018 with the same response, that it does not store the data. It is moving its headquarters out of Canada, has not named the destination or dates, and says its service and no-logs policy stay the same for users."
  - q: "Are Signal, NordVPN, and Proton leaving Canada too?"
    a: "No confirmed exits. Signal has said it would leave a market rather than betray its users, but it has announced no Canadian exit since the law passed. NordVPN told CyberInsider on December 17 that it continues providing services in Canada as usual while it watches the regulations. Proton dropped plans to expand in Canada in October and says it will not accept metadata demands beyond its Swiss obligations, but it has not withdrawn service."
---

On December 16, Canada's Bill C-22 received Royal Assent and became the Lawful Access Act. Hours later, Windscribe announced it is moving its headquarters out of the country it has called home for nearly 11 years.

That pairing makes a clean headline. The reality underneath it is messier, and I think the messy version matters more if you use a VPN or an encrypted messenger. One company is actually leaving. The powers that scared it are not in force yet. And the part of the law that decides who must keep what, for how long, has not been written.

I have read the [assent text](https://www.parl.ca/documentviewer/en/45-1/bill/C-22/royal-assent), the government's [Royal Assent release](https://www.canada.ca/en/public-safety-canada/news/2026/12/lawful-access-legislation-to-keep-canadians-safe-receives-royal-assent.html), and [Windscribe's own announcement](https://windscribe.com/blog/windscribe-is-leaving-canada/). Here is where the three agree, where they argue, and what changes for you today. Short version: today, nothing.

## What Windscribe actually said

Windscribe was founded in Toronto in 2016 and says it serves 115 million users. Its pitch has always been simple. It does not keep logs, so it has nothing to hand over.

The numbers it put on that claim are the most concrete thing in this whole story. Since the start of 2018, Windscribe says it received 671 law enforcement data requests. Every one got the same answer: "We don't store this data."

Bill C-22 threatens that answer, not because it hands police a new form to fill in, but because it can order a provider to start collecting data it does not currently keep, and to stay silent about the order. Windscribe's post puts it bluntly: stay and weaken its privacy protections, or leave. "We have chosen to leave."

Two details are worth holding onto. First, Windscribe has not named its new home or any dates. CEO Yegor Sak testified before senators while, by the company's account, its lawyers prepared the move in parallel. Second, Windscribe says the service, the no-logs policy, and the privacy commitment stay the same for users. If you use Windscribe today, your app did not change on December 16.

## How the law passed, and what got stripped out

Bill C-22 was introduced on March 12, 2026, by Public Safety Minister Gary Anandasangaree, and passed the House of Commons on June 18. The Senate committee reported it on November 26 with 11 amendments, the safeguards. The Senate passed it at third reading on December 3, by 58 votes to 6, with 3 abstentions.

Then the safeguards mostly died. On December 9, the House accepted eight Senate amendments and rejected the three that privacy critics cared about most. On December 14, the Senate agreed to the House wording without a recorded vote and did not insist on its rejected amendments. Royal Assent followed on December 16. The Act is now Statutes of Canada 2026, chapter 34.

![Timeline of Bill C-22 from introduction on March 12, 2026 through Royal Assent on December 16, 2026, with Part 1 starting June 14, 2027 and Part 2 awaiting a cabinet date](/assets/img/posts/bill-c22-timeline.svg)
*Bill C-22's path from introduction to Royal Assent, and the two start dates that follow. Part 2 has no date yet: cabinet sets it, and the regulations still have to be written.*

Law professor Michael Geist summed up the three dropped items on December 15 as no necessary and proportionate standard for regulations, no annual reporting requirement, and no clarification on encryption. Each of those needs its scope stated, because the flat version misleads.

The necessary and proportionate test that vanished was the Senate's per-obligation test for regulations. Ministerial orders to a single provider still carry a test. The minister must be satisfied the order as a whole is "necessary and proportional in the circumstances," weighing feasibility, cost, privacy, and cybersecurity impact, and the Intelligence Commissioner must approve it in writing before it is valid.

Annual reporting split in two. The Senate's annual public count of Part 1 subscriber information orders was dropped. Annual reporting on Part 2 ministerial orders survived: the minister must prepare a report within 90 days after each calendar year, publish it with any redactions within 60 days, and give the unredacted version to the oversight bodies. So Canadians will get a yearly count of secret provider orders, in aggregate, but no yearly count of subscriber information orders until the parliamentary review in the third year after the whole Act is in force.

Encryption is the subtlest one. What the Senate wanted, and lost, was a clarification that weakening encryption can count as a systemic vulnerability. What survived is a real limit: no obligation under Part 2 compels a provider to decrypt information unless the provider supplied the encryption and holds the decryption information. A systemic vulnerability exemption also survived, along with a Technical Advisory Committee route. Whether compelled changes to software that holds no keys can still defeat encryption in practice is exactly the argument Signal has been making, and the Act does not settle it.

Two Senate votes show how contested this was. Senator Colin Deacon's amendment to limit retention to data already collected was defeated 38 to 32 on December 2. Senator Yuen Pau Woo's amendment to bar compelled weakening of end-to-end encryption was defeated 49 to 13 on December 3. This was not a rubber stamp. It was a fight the government won.

![Centre Block on Parliament Hill, home to the House of Commons and Senate chambers that passed Bill C-22](/assets/img/posts/bill-c22-parliament-hill.svg)
*Centre Block on Parliament Hill, home to the House of Commons and Senate chambers that passed Bill C-22. Photo: Saffron Blaze, Wikimedia Commons*

## Part 1 and Part 2 are different animals

Most coverage mashes the Act into one blob called surveillance powers. The text is really two tools with different checks, different targets, and different start dates. Keeping them separate is the whole game.

Part 1 amends the Criminal Code and the CSIS Act. It creates a confirmation of service demand and a subscriber information production order. They sound similar. They are not.

The confirmation demand goes to telecommunications providers only. An officer with reasonable grounds to suspect an offence, and that the answer will assist the investigation, can require a yes or no answer on whether the provider serves a named person, account, or identifier. No judge signs this. The provider gets at least 24 hours, can apply to a judge within five business days to revoke or vary it, and does not have to answer until that application is decided. Police can attach non-disclosure for up to one year if disclosure would jeopardize the investigation. Medical and privileged information are carved out.

The production order is the bigger tool, and it does need a judge. But the standard is reasonable grounds to suspect, not the higher reasonable grounds to believe. It can reach any person who provides services to the public, and it covers defined subscriber information the provider actually holds: name, pseudonym, address, phone, email, account numbers and other identifiers, service types, subscription period, and device information. Public Safety calls this narrow and judicially authorized. The Canadian Civil Liberties Association calls the suspect standard a lowering of the bar. Both descriptions point at real features of the same text. I am not going to pretend one framing cancels the other.

Part 2 enacts the Supporting Authorized Access to Information Act. This is the part Windscribe is fleeing. It applies to electronic service providers that serve people in Canada or carry on part of their business in Canada. Cabinet can designate classes of core providers by regulation. No classes are designated yet. Regulations for core providers can require operational and technical access capabilities, equipment and testing, notices, and retention of categories of metadata for reasonable periods not exceeding six months. The regulations may not require retention of content, web browsing history, or social media activity, and a metadata category can only be required if cabinet is satisfied it is essential for effective and timely investigations.

The second route is a ministerial order to any single provider, core or not, for up to two years. The provider gets a chance to make representations first and can require consultation of the Technical Advisory Committee on systemic vulnerability risk. The order needs the Intelligence Commissioner's written approval, goes to the National Security and Intelligence Review Agency within 30 days of that decision, and overrides regulations where they conflict. Providers must reasonably assist with testing access equipment, can be inspected, and may not disclose an order without the minister's written permission. The minister must consider whether disclosure is appropriate, and must grant permission where the information is relevant to a regulator's duties.

When critics say Part 2 works without judicial authorization, this is what they mean. There is no judge. There is a minister, an Intelligence Commissioner checking whether the minister's conclusions are reasonable, and oversight bodies reading the paperwork afterward. You can decide for yourself whether that is a safeguard or a rubber stamp with better stationery. I know which way I lean, and it is not toward comfort.

|  | Part 1 vs Part 2 |
|---|---|
| What it does | **Part 1:** New ways for police and CSIS to get subscriber information. **Part 2:** Providers must build the means to give access. |
| Who it hits | **Part 1:** Any service provider (production order); telecom providers only (confirmation demand). **Part 2:** Electronic service providers serving Canada; heaviest duties on cabinet-designated core providers. |
| Judge? | **Part 1:** Production order needs a judge (reasonable grounds to suspect). Confirmation demand: no judge. **Part 2:** No judge. Cabinet regulations, or a minister order approved in writing by the Intelligence Commissioner. |
| What can be required | **Part 1:** Defined subscriber info: name, address, phone, email, account and device IDs. **Part 2:** Access capability and equipment; metadata kept up to 6 months. Not content, browsing history, or social activity. |
| Secrecy | **Part 1:** A demand can carry non-disclosure for up to a year. **Part 2:** Orders are confidential; disclosure only with the minister's written permission. |
| When | **Part 1:** June 14, 2027. **Part 2:** A cabinet-set date; regulations unwritten, and Public Safety says it will engage industry and privacy advocates first. |

## Who else is leaving? Almost nobody, yet

The Hacker News thread on this story ran under a plural headline about companies leaving Canada. As of this writing, that plural is doing a lot of unearned work.

Windscribe is the only confirmed exit since Royal Assent. NordVPN, which is not based in Canada, told CyberInsider on December 17 that its concerns remain, that the law's reach depends on regulations that could take years, and that "we continue providing our services in Canada as usual." Its privacy advocate Laura Tyrylytė added that NordVPN would not systematically compromise the security protections its users depend on. That is a warning with a condition attached, not a departure.

Signal's position is also conditional, and older than the assent. Vice-president Udbhav Tiwari told MPs in June that if Signal is ever forced to choose between betraying its users and leaving a market, it will leave. He repeated the substance to senators in November, including a scenario where an order could require adding a hidden participant to a group conversation. Signal has announced no Canadian exit since December 16. Proton dropped its Canada expansion and North American headquarters plans in October, says extended metadata demands beyond its Swiss obligations would be a no-go, and has not withdrawn service. Psiphon, the Toronto censorship circumvention service, began preparing relocation plans in October. No post-assent update from Psiphon has surfaced.

So the honest roster is one exit, several conditional warnings, and a lot of watching. That can change fast once regulations name who counts as a core provider. It has not changed yet.

## The question Windscribe's move does not answer

Here is the part I keep coming back to. Part 2 reaches providers that serve people in Canada, not only companies headquartered there. A headquarters move alone may not place Windscribe outside the law if it keeps serving Canadians, keeps Canadian infrastructure, or keeps business ties in Canada.

Windscribe says it expects to be based outside Canada, "out of reach of such orders," before any order could take effect. It has not said whether Canadian servers stay online. CyberInsider and TechRadar both flagged the same open question. I read Windscribe's move as a serious, expensive signal of intent, and probably the right call for a no-logs VPN whose entire product is the promise that the data does not exist. I do not read it as a settled legal exemption. Nobody should, until the regulations exist and a court has had its say.

That court fight is coming. Geist wrote on December 15 that court challenges are a certainty, and that with no necessary and proportionate standard anchoring the regulations, courts will decide whether mandatory metadata retention fits the Charter. OpenMedia has said it will support a Charter challenge, pointing to Supreme Court decisions that treat subscriber information and IP addresses as carrying a reasonable expectation of privacy. As of this writing, I found no filed challenge to report. Expected is not filed, and I will not blur that line.

## What you should do

If you use Windscribe, do nothing today. The service is unchanged, the move has no public destination or date, and no retention duty is in force. Watch for two things: where Windscribe lands, and whether it keeps Canadian servers. Those answers tell you more than the announcement did.

If you use Signal, Proton, or NordVPN in Canada, also do nothing today, but understand what you are waiting on. The trigger is not the Act existing. The trigger is a regulation designating your provider's class, or a ministerial order landing on your provider. Both are months to years away by the government's own account. Public Safety says it will now engage industry, law enforcement, and privacy advocates on the regulations. Geist reports officials expect that drafting to take years.

If you run a service that serves Canadians, your homework is different. Read Part 2's definition of electronic service provider against your own footprint, including the serves-people-in-Canada limb, and get advice before the core provider classes are named, not after.

My take, plainly: Windscribe made the credible move, and the government made the weaker law by stripping the safeguards that would have made its own case easier to defend in court. A retention regime with no annual public count of subscriber orders, no proportionality test on the regulations themselves, and secret orders checked by reasonableness review instead of a judge is asking Canadians to trust process they cannot see. Some of that trust may be earned in the regulations. None of it has been earned yet.

Canada is not alone in wanting its services built on its own terms. We covered [Europe's governments switching to Matrix](/posts/europes-governments-are-switching-to-matrix/) last week, where the state built its own messenger instead of ordering private ones to change. Canada chose the other road. Windscribe just showed what the toll looks like.

## Frequently asked questions

**Is Bill C-22 in force now?**

It is law, but its main powers are not switched on yet. Bill C-22, the Lawful Access Act, received Royal Assent on December 16, 2026. Part 1, the new subscriber information powers, comes into force on June 14, 2027, the 180th day after assent. Part 2, the provider obligations and metadata retention framework, starts on a date cabinet sets by order, and the regulations that name core providers and specific duties still have to be written.

**Does Bill C-22 force VPNs to log users for six months today?**

No. Six months is a ceiling, not a duty in force. Part 2 allows future regulations for designated core providers, or a ministerial order to a single provider lasting up to two years, to require retention of categories of metadata for reasonable periods not exceeding six months. No core provider classes have been designated yet, no such regulation is in force, and Windscribe itself says it would first have to be served an order or covered by regulations.

**Why is Windscribe leaving Canada?**

Windscribe says Bill C-22 could let the government order it to start collecting user metadata while staying silent about the order. The company, founded in Toronto in 2016, says it has answered 671 law enforcement data requests since the start of 2018 with the same response, that it does not store the data. It is moving its headquarters out of Canada, has not named the destination or dates, and says its service and no-logs policy stay the same for users.

**Are Signal, NordVPN, and Proton leaving Canada too?**

No confirmed exits. Signal has said it would leave a market rather than betray its users, but it has announced no Canadian exit since the law passed. NordVPN told CyberInsider on December 17 that it continues providing services in Canada as usual while it watches the regulations. Proton dropped plans to expand in Canada in October and says it will not accept metadata demands beyond its Swiss obligations, but it has not withdrawn service.
