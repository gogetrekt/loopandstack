---
title: "Congress Wants a Tracker in Every AI Chip"
date: 2026-12-22 08:21:30 +0700
categories: [Hardware, Networking]
tags:
  - ai-chips
  - nvidia
  - export-controls
  - chip-security-act
  - s6088
  - asml
description: "The House passed S.6088 by 331-0, sending AI chip export licenses, location verification, and allied tool controls to Trump. It is not law yet, and the clock matters."
author: elena
image:
  path: /assets/img/posts/ai-chip-tracker-congress-lead.svg
  alt: "An NVIDIA H100 data center GPU held in two hands, NVIDIA logo visible on the black and gold enclosure (Photo: Geekerwan, Wikimedia Commons, CC BY 3.0)"
og_image: /assets/og/congress-wants-a-tracker-in-every-ai-chip.png
faq:
  - q: "Is the AI chip tracker bill law yet?"
    a: "No. The Senate passed S.6088 by unanimous consent on December 20, 2026, and the House passed the same text 331-0 on December 21. It now goes to President Trump, who had not said whether he will sign it. Nothing in the bill is in force until he signs, or until the constitutional clock runs out in a way that makes it law without his signature."
  - q: "Does the bill put a kill switch in AI chips?"
    a: "No. The Chip Security Act section requires a way to prove exported data center chips were not diverted: periodic on-site audits, attestation by a U.S.-headquartered company, or ping-based location verification through a trusted landmark server. The text does not order a kill switch or geofencing, and it bars requiring physical hardware changes. Chips inside the United States, non-GPU CPUs, and network switches are outside that section."
  - q: "Which chips would be blocked from China?"
    a: "Chips at the restricted tier, total processing performance of 21,000 or more, or DRAM bandwidth of 6,500 GB/s or more, could not be licensed to entities located in a country of concern. Lawmakers say that tier covers Nvidia Blackwell. The covered tier below it, starting at TPP 4,800, could still be licensed, but Congress gets at least 15 days notice before approval, and shipments to China and Macau are capped at 50% of shipments to U.S. end users."
  - q: "What happens if Trump does nothing?"
    a: "Once the enrolled bill is presented, the president has 10 days, Sundays excepted, to sign or veto. If Congress adjourns in a way that prevents the bill's return, inaction kills it, the pocket veto. The 119th Congress ends at noon on January 3, 2027, and the House has no more scheduled voting days, which is why the timing of presentment matters as much as the vote count."
---

The House voted 331 to 0 on Monday to put location checks on exported AI chips, license the rest, and dare the allies to fall in line. Nobody voted no. Not one member, in a chamber that cannot agree on lunch.

That unanimity is the story, and also the trap. S.6088, the Export Controls Modernization Act of 2026, has cleared both chambers, Senate by unanimous consent early Sunday, House under suspension of the rules Monday afternoon. It is not law. It goes to President Trump, who wanted more Nvidia sales to China, not fewer, and who had not said by Tuesday morning whether he will sign it. I have covered enough chip policy to know the vote is the easy part. The signature is where this gets interesting.

![House vote on S.6088: 331 yes, 0 no, 101 not voting](/assets/img/posts/ai-chip-tracker-vote.svg)
*House roll call 382, December 21, 2026. Suspension of the rules needed two-thirds. It got everyone who showed up. Chart: loop and stack, from the House Clerk's roll call.*

## Why Congress stopped trusting the executive branch

This did not come out of nowhere. Lawmakers spent the fall investigating how Nvidia's most advanced chips kept reaching China through third countries, and [AP's account of Monday's vote](https://www.wvlt.tv/2026/12/22/house-passes-bill-tighten-ai-export-controls-aftermath-nvidia-hearings/) frames the bill as a response to an administration members of both parties thought was slow to act. Jensen Huang acknowledged in December that computers containing Nvidia chips had been smuggled. When the CEO of the company at the center of it says the quiet part out loud, Congress writes a bill.

The mechanism Congress chose is telling. Rather than trusting Commerce Department discretion, the [bill text](https://www.govinfo.gov/content/pkg/BILLS-119s6088es/html/BILLS-119s6088es.htm) hard-codes thresholds, deadlines, and a congressional notification window into statute. That is what a legislature does when it thinks the executive will soften the rules later. We have seen this movie with export controls before, except usually the fight is over whether controls exist at all. Here 331 members agreed the controls were too loose and too easy to route around.

## Two tiers, and Blackwell is over the line

The AI Overwatch section splits advanced chips into two tiers by total processing performance, TPP. Covered chips start at TPP 4,800, with alternate paths for dense or high-bandwidth parts below that line. Restricted chips start at TPP 21,000, or DRAM bandwidth of 6,500 GB/s. Licenses for restricted chips to entities located in a country of concern, the Country Group D:5 list plus Hong Kong and Macau, must be denied. Representative Gregory Meeks said plainly that this bans Nvidia Blackwell sales to China, while H200-class parts sit in the covered tier, licensable but watched.

![S.6088 TPP thresholds: license needed at TPP 4,800, restricted at TPP 21,000, China and Macau capped at 50 percent of U.S. shipments](/assets/img/posts/ai-chip-tracker-thresholds.svg)
*The two TPP tiers and the 50% cap, plus the three headline measures in the package. Chart: loop and stack, from the S.6088 text.*

Watched is doing real work in that sentence. Every covered license goes to the House Foreign Affairs and Senate Banking committees at least 15 days before approval, with certifications that shipments to China and Macau stay at or below 50% of shipments to U.S. end users, that U.S. supply is not being delayed, and that foundry capacity is not being diverted from American customers. Commerce also has 60 days from enactment to write rules for remote and cloud access, because renting a chip in a foreign data center is the obvious loophole, and lawmakers know it. Chinese firms' foreign subsidiaries get a presumption of denial rather than an outright ban, which is a softer landing than earlier drafts and, in my view, the seam smugglers will probe first. A data center in Malaysia owned from Beijing can still apply. It just starts the argument losing.

## The tracker, minus the kill switch

The Chip Security section is where the headline writes itself, so let me be precise, because the precision is the point. Exported data center products must be secured by a mechanism that can prove they were not diverted. The bill offers three routes: periodic on-site audit and inventory, attestation by a company headquartered in the United States, or ping-based location verification through a trusted landmark server. A report is due in 210 days, proposed rules in 270, and the requirement must bite within a year of enactment.

What the text does not do matters as much. It does not order a kill switch. It does not order geofencing. It explicitly bars requiring physical changes to the hardware. Chips inside the United States are exempt, as are non-GPU CPUs and network switches. So the honest version of my own headline is narrower: Congress wants proof of where exported AI chips are, and a ping to a trusted server is the option that scales. Anyone who has run attestation in production knows the hard part is not the ping. It is deciding what a missed ping means, who gets believed, and how fast a rack in a third country can be made to answer from somewhere it is not. The bill buys a year to argue about that, which is either prudent or an invitation, depending on your faith in rulemaking.

## The part aimed at ASML, and at allies

The MATCH section reaches past chips to the machines that make them. Commerce must review chokepoint tools within 90 days, explicitly including all DUV immersion photolithography, the ASML workhorse that China still buys in volume, while dry DUV is carved out. Allies get up to 150 days to align their controls, and if they do not, U.S. jurisdiction stretches over their machines. There is one waiver, capped at 90 days, and the section sunsets after five years. Existing fabs in China owned by companies from outside the concern list get a carve-out, the Samsung and SK hynix pattern, though the text names no companies.

Dutch Prime Minister Rob Jetten called MATCH a "bad, bad bill," and I understand why. This is Washington telling The Hague that its export policy will be set in a 150-day countdown or else. [Nextgov's summary](https://www.nextgov.com/artificial-intelligence/2026/12/congress-passes-ai-chip-export-controls-package/417940/) describes the package as three bills joined together, which is the political framing; the text also carries model-theft sanctions, tougher penalties, and a fentanyl sanctions extension riding along. Civil penalties jump from $300,000 to $1.2 million, or from twice to four times the transaction value, with a 10-year statute of limitations. If you are a compliance officer, that last number should keep you up at night. A decade is a long time for a shipment to come back.

![S.6088 deadlines after enactment, from 60 days for remote access rules to one year for location checks](/assets/img/posts/ai-chip-tracker-deadlines.svg)
*Every clock in the bill starts at enactment, which is why the signature date matters. Chart: loop and stack, from the S.6088 text.*

China's foreign ministry spokesman Guo Jiakun called the legislation illegal sanctions on Monday and promised resolute measures to protect China's sovereignty and development interests. That is the standard formulation, but the standard formulation has preceded real countermeasures before, and rare earths are the obvious lever. We [covered the supply side of this squeeze on Sunday](/posts/micron-says-ram-gets-tighter-in-2027-ssds-wont/), where memory is already tight through 2028. A retaliation cycle would land on a supply chain with no slack in it.

## The clock is the opposition now

Here is where I land. The policy argument is over; 331-0 and a unanimous Senate settled it. What remains is a calendar problem. Once the enrolled bill is presented to Trump, he has 10 days, Sundays excepted, to sign or veto. If he does nothing and Congress has adjourned in a way that prevents the bill's return, it dies silently, a pocket veto. The 119th Congress ends at noon on January 3, and Monday was the House's last scheduled voting day. A regular veto could be overridden on these numbers without breaking a sweat, but only if there is a Congress sitting there to override it.

So the most consequential AI chip bill of the year may live or die on presentment timing and one man's silence. Trump has backed selling less advanced chips to China and has not committed either way on this package. If he signs, the deadlines above start ticking and the ping-based tracker becomes a real engineering problem for Nvidia, AMD, and every cloud renting accelerators abroad. If he lets it die, Congress starts over in January with a Democratic House and the same smuggling problem. Either way, nobody in Washington is pretending the current system works. On the evidence of the last few months, they are right about that much.

## Frequently asked questions

**Is the AI chip tracker bill law yet?**

No. The Senate passed S.6088 by unanimous consent on December 20, 2026, and the House passed the same text 331-0 on December 21. It now goes to President Trump, who had not said whether he will sign it. Nothing in the bill is in force until he signs, or until the constitutional clock runs out in a way that makes it law without his signature.

**Does the bill put a kill switch in AI chips?**

No. The Chip Security Act section requires a way to prove exported data center chips were not diverted: periodic on-site audits, attestation by a U.S.-headquartered company, or ping-based location verification through a trusted landmark server. The text does not order a kill switch or geofencing, and it bars requiring physical hardware changes. Chips inside the United States, non-GPU CPUs, and network switches are outside that section.

**Which chips would be blocked from China?**

Chips at the restricted tier, total processing performance of 21,000 or more, or DRAM bandwidth of 6,500 GB/s or more, could not be licensed to entities located in a country of concern. Lawmakers say that tier covers Nvidia Blackwell. The covered tier below it, starting at TPP 4,800, could still be licensed, but Congress gets at least 15 days notice before approval, and shipments to China and Macau are capped at 50% of shipments to U.S. end users.

**What happens if Trump does nothing?**

Once the enrolled bill is presented, the president has 10 days, Sundays excepted, to sign or veto. If Congress adjourns in a way that prevents the bill's return, inaction kills it, the pocket veto. The 119th Congress ends at noon on January 3, 2027, and the House has no more scheduled voting days, which is why the timing of presentment matters as much as the vote count.
