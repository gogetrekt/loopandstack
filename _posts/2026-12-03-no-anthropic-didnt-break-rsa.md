---
title: "No, Anthropic Didn't Break RSA"
date: 2026-12-03 08:15:00 +0700
categories: [Security Tools]
tags: [anthropic, rsa, cryptography, post-quantum, ml-kem, lattice, claude]
description: "A weekend rumor said an AI lab cracked RSA-2048. Anthropic's real November 30 papers attacked the math behind RSA's replacement, not RSA, and even that attack is nowhere near practical."
author: tomas
image:
  path: /assets/img/posts/anthropic-rsa-lead.svg
  alt: "A brass combination padlock on a keyboard next to a credit card (Photo: Towfiqu barbhuiya / Unsplash)"
og_image: /assets/og/no-anthropic-didnt-break-rsa.png
faq:
  - q: "Did Anthropic break RSA-2048?"
    a: "No. As of December 3, 2026, nobody has published a factored RSA-2048 key, a new factoring algorithm, or any other evidence of a break. Anthropic's November 30 papers are about lattice cryptography, the math behind the post-quantum standards meant to replace RSA."
  - q: "What did Anthropic actually find?"
    a: "An unreleased research Claude model found a quantum algorithm that attacks certain structured lattice problems, including some versions of Ring-LWE and Module-LWE, the foundations of ML-KEM and ML-DSA. The algorithm only wins at parameter sizes far larger than anything deployed, and an independent panel of 21 cryptographers calls its cost galactic."
  - q: "Do I need to rotate my keys or change anything?"
    a: "Not because of this. RSA-2048 keys, TLS certificates, and encrypted messaging are unaffected. The one real action item is old: if you still have RSA-1024 keys anywhere, replace them, because those were already within reach of well funded attackers before this story."
  - q: "Should I still move to post-quantum cryptography?"
    a: "Yes, and the cryptographers who reviewed Anthropic's work say so explicitly. The new result lowers long-term confidence in structured lattices slightly, but delaying migration would leave you on RSA and elliptic curves, which need far fewer quantum resources to break."
---

No. RSA-2048 is not broken, your bank login is fine, and nobody needs to rotate their keys this morning. I watched this rumor build all weekend, and the gap between what people said Anthropic did and what Anthropic actually published is the whole story.

What Anthropic published on November 30 was real, and it was significant. It just was not about RSA. The company released four theoretical papers on lattice cryptography, the mathematics underneath ML-KEM and ML-DSA, the post-quantum standards meant to replace RSA. An unreleased research version of Claude found the results and wrote the formal proofs in Lean 4. This is the same lab whose Claude [rewrote its own API in Rust last month](/posts/anthropic-rewrote-claudes-api-in-rust/), so the idea of a model doing serious technical work is not new. What is new is the scale. The headline result is a quantum algorithm that attacks certain structured lattice problems. Anthropic's own summary put it plainly: "The results do not have practical, real-world consequences for today's security systems." It also said the work lowers long-term confidence in structured lattices. Both halves of that sentence matter, and the weekend managed to lose both of them.

## How a weekend rumor outran the facts

The rumor did not come from nowhere, which is why it traveled so well. It came from three real facts stapled together wrong.

In September, AI helped set two factoring records in quick succession. On September 3, a Cognition engineer factored RSA-260, an 862-bit number, with GPU code built by an AI coding agent. On September 19, Anthropic engineer Steve Weis factored RSA-896, a 270-digit challenge number, after Claude ported the CADO-NFS factoring software to GPUs. The run took about 10 days and 30 GPU-years. Weis was clear that this was engineering, not a new factoring method, and that it did not affect deployed RSA-2048 keys. One analysis put RSA-2048 at roughly 35 billion times harder than RSA-896 under the standard factoring algorithm. Records fall from the bottom up; the top is a very long way away.

Then, on November 16, Anthropic quietly shared drafts of new lattice results with a group of outside cryptographers and the US government. A closed workshop on lattices met at MIT on November 16 and 17. On November 25, quantum computing researcher Scott Aaronson wrote that AI labs were sitting on one or more cryptanalysis bombshells, while hedging that the exact nature might have been distorted in retelling. By November 27 he was writing that a major theoretical result was coming but that deployed cryptography was not suddenly at risk.

The rumor itself arrived over the November 28 to 29 weekend, as a secondhand claim on X that a frontier lab had cracked 2048-bit RSA. Elon Musk replied that he had heard it from a few people. The same day, Weis posted a link to a brand new site for the Cryptography Incident Review Group, a panel of 21 cryptographers including Dan Boneh, Matthew Green, and Vinod Vaikuntanathan. Readers connected Weis, the RSA-896 record, and the cryptic new group, and concluded a disclosure was imminent. Weis clarified within hours that the group is independent and his post was not an announcement. By then it did not matter. The rumor had a famous amplifier, a mysterious website, and a real expert's name attached. It had everything except evidence.

| Claim going around | What the record actually shows |
|---|---|
| A frontier AI lab broke RSA-2048 | No factored key, paper, or algorithm has been published. Unconfirmed. |
| Anthropic announced a break through CIRG | CIRG is independent, and Weis said his post was not an announcement. |
| AI helped factor a record RSA number | True. RSA-896 fell on September 19, 2026, with Claude's help. RSA-1024 and RSA-2048 remain unfactored. |
| AI found weaknesses in crypto designs | True. In July, Claude found attacks on the HAWK signature candidate and reduced-round AES-128. Neither affects deployed systems. |

## What Anthropic actually published

On November 30, Anthropic released the four papers in the lattices directory of its formal-math repository on GitHub, with machine-checked Lean 4 proofs covering 132 main theorem statements. The centerpiece is a 283-page monograph with a title that does a lot of quiet work: "Galactic quasi-polynomial quantum algorithms for integral and module lattices."

Lattices are the high-dimensional grids of points that post-quantum cryptography is built on. When NIST standardized replacements for RSA, it picked ML-KEM for key exchange and ML-DSA for signatures, both built on structured lattices, specifically module lattices. The bet was that these structured problems stay hard even for quantum computers. Anthropic's main paper attacks exactly that bet. It gives a quantum algorithm for certain Ring-LWE and Module-LWE problems that, as the parameters grow in one particular direction, eventually beats the best known attacks. The other three papers cut the other way: they strengthen the case for unstructured lattices, the simpler designs without the shortcuts.

Here is the part that got lost. Anthropic also tried to turn the new algorithm into a practical attack on ML-KEM and ML-DSA at their real deployed sizes, and it could not. At realistic key lengths the new algorithm runs dramatically slower than existing attacks. That is what "galactic" means in the paper's title: faster in theory, at sizes nobody uses, and slower than just guessing the secret at the sizes everyone uses. Science reported the attack would take many times the age of the universe to run at deployed parameters. The Cryptography Incident Review Group, the same panel whose website fueled the rumor, published its first assessment the same day and was blunter: even 2^1000 quantum operations would sit far below the cost of attacking the smallest parameter sets, ML-KEM-512 and ML-DSA-44, under assumptions favorable to the attacker. It found no improvement in classical attacks and no quantum improvement against unstructured lattices. Its recommendation was to keep migrating to post-quantum cryptography, not to pause it.

![The golden dilution refrigerator of an IBM quantum computer](/assets/img/posts/anthropic-rsa-quantum.svg){: width="350" }
*An IBM quantum computer's dilution refrigerator. Anthropic's new attack is a quantum algorithm, and it needs a machine far beyond anything built. (Photo: IBM)*

## The part of the story that is actually real

I think the rumor was wrong in the most interesting way possible. It pointed at the wrong target and missed the real shift, which is the speed at which AI is now doing cryptanalysis at all.

July gave us the preview. Claude Mythos Preview found an attack on HAWK, a lattice-based signature candidate, that roughly halved its effective security, and attacks on reduced-round AES-128 that ran 200 to 800 times faster than the previous best. Neither touched deployed systems. Both showed that a frontier model can now contribute to serious cryptanalysis, not just autocomplete it. November's lattice papers are the same story at a larger scale: four papers, formal proofs, a result that took the field by surprise, all found by an unreleased research model. The results themselves are not dangerous. The pace is the thing to watch.

The genuinely urgent fact in this whole saga is also the least dramatic one, and it predates the rumor by months. RSA-1024 is no longer safe enough. Weis wrote that RSA-1024 keys are vulnerable to many actors with data center-level fleets of GPUs. No RSA-1024 factorization has been published, but nobody serious is waiting for one. If you run anything that still negotiates RSA-1024, a certificate, a VPN gateway, an old embedded device, that is the key size to retire. RSA-2048 is not the emergency. RSA-1024 is the one already living on borrowed time.

## So what should you do

For most people, nothing, and I mean that as a conclusion, not a shrug. Do not panic-rotate RSA-2048 keys. Do not distrust TLS. Do not stockpile a new password manager because a post told you encryption is dead. It is not.

If you run systems, do two unglamorous things. First, inventory your RSA key sizes and retire anything at 1024 bits or below. Second, keep your post-quantum migration moving. The review group's logic here is worth sitting with: the new attack is galactic against ML-KEM and ML-DSA, while Shor's algorithm against RSA needs far fewer quantum resources. Delaying migration to wait for a perfect replacement keeps you on the cryptography that is easiest to break. The boring plan, migrate on schedule, use the highest practical security levels, prefer hybrid deployments where you can, is still the right plan. Nothing in the last two weeks changed it. The rumor only made it louder.

## Frequently asked questions

**Did Anthropic break RSA-2048?**
No. As of December 3, 2026, nobody has published a factored RSA-2048 key, a new factoring algorithm, or any other evidence of a break. Anthropic's November 30 papers are about lattice cryptography, the math behind the post-quantum standards meant to replace RSA.

**What did Anthropic actually find?**
An unreleased research Claude model found a quantum algorithm that attacks certain structured lattice problems, including some versions of Ring-LWE and Module-LWE, the foundations of ML-KEM and ML-DSA. The algorithm only wins at parameter sizes far larger than anything deployed, and an independent panel of 21 cryptographers calls its cost galactic.

**Do I need to rotate my keys or change anything?**
Not because of this. RSA-2048 keys, TLS certificates, and encrypted messaging are unaffected. The one real action item is old: if you still have RSA-1024 keys anywhere, replace them, because those were already within reach of well funded attackers before this story.

**Should I still move to post-quantum cryptography?**
Yes, and the cryptographers who reviewed Anthropic's work say so explicitly. The new result lowers long-term confidence in structured lattices slightly, but delaying migration would leave you on RSA and elliptic curves, which need far fewer quantum resources to break.
