---
title: "Your TV Knows When It's Being Tested"
date: 2026-12-17 09:19:00 +0700
categories: [Hardware]
tags: [tv, lg, samsung, tcl, hisense, rtings, judder, oled, firmware, buying-guide]
description: "RTINGS found its own name inside TV firmware from LG, Samsung, TCL and Hisense. One brand fixed the test, not your shows. Here is the verdict per brand, and how to check your own TV."
author: elena
image:
  path: /assets/img/posts/tv-test-targeting-lead.svg
  alt: "A TV showing the RTINGS judder test pattern, a white square on a black grid, beside a panel of firmware code that turns the judder fix on only when the pattern matches (Illustration: loop and stack)"
og_image: /assets/og/your-tv-knows-when-its-being-tested.png
faq:
  - q: "Did LG cheat on RTINGS' judder test?"
    a: "RTINGS does not use that word, and neither do we. What RTINGS documented is narrower and, in its own way, worse: on the LG G6, a detector tuned to the brightness fingerprint of RTINGS' test pattern switched on a judder correction that real 25fps shows did not get. Change the test background from black to very dark gray and the correction vanished. LG says the code names do not mean features were built only for tests. The behaviour, though, only showed up for the test."
  - q: "Which TV brands had RTINGS references in their firmware?"
    a: "Four: LG, Samsung, TCL and Hisense. The outcomes differ sharply. Samsung's judder fix also worked on real 25fps content when RTINGS checked several Samsung TVs. LG's judder fix did not, until firmware 43.22.38. TCL and Hisense had upscaling that worked on a native 480p HDMI signal but appeared to do nothing when the same low-resolution content arrived inside a 4K signal from a streaming box."
  - q: "Does firmware 43.22.38 fix the LG judder problem?"
    a: "It appears to. RTINGS tested firmware 43.22.38, released December 1, 2026, and says it does now appear to fix judder on real-world content, and that the judder code no longer references RTINGS. Two caveats: RTINGS' formal retest is still pending, and LG's SDR brightness and white-balance code still references RTINGS. Install the newest firmware your TV offers, since version numbers vary by model and region."
  - q: "Can I still trust TV review scores?"
    a: "Trust the retested ones. RTINGS changed its LG judder pattern, keeps its Hisense HDR pattern secret, varies test window sizes instead of only using the standard 10 percent, and updated the affected reviews with results from the altered tests. A review score from before December 2026, on a firmware version nobody names, deserves more skepticism than a retest that states its firmware and checks real content."
---

A television that recognizes the exam paper is not a metaphor this week. It is a line of firmware. RTINGS, the review lab most of us check before spending serious money on a TV, decompiled the firmware of sets from every major brand and kept finding its own name. In [its December 14 investigation](https://www.youtube.com/watch?v=1Lka-hNXP74), RTINGS reports references to itself in code from LG, Samsung, TCL and Hisense.

My verdict up front, because the headline version of this story is already going wrong: having a reviewer's name in your firmware is not cheating. Samsung proves that. What crosses the line is a fix that works on the test pattern and not on the shows the test was built to represent. That is what RTINGS documented on LG's G6 OLED, and it is the only finding here I would call indefensible. The rest ranges from legitimate engineering to sloppy test coverage, and lumping all four brands together lets the worst case hide inside the mild ones.

## Judder, in one paragraph of arithmetic

Judder is uneven frame timing. A show made at 25 frames per second, common for British, European and Australian television, needs each frame on screen for 60 divided by 25, or 2.4 refreshes, on a 60Hz signal. Frames only come in whole refreshes, so some get three and some get two, and a slow camera pan stutters instead of gliding. At 120Hz it is 4.8 refreshes per frame, which a good TV can round to a near-even 5, 5, 5, 5, 4. Film at 24fps divides into 120Hz exactly, five refreshes every frame, which is why 120Hz panels fixed film judder years ago and 25fps content stayed the awkward case.

RTINGS measures this with a one-second clip of a white square moving across a black background, photographed with a one-second exposure. Even timing means every square in the photo is equally bright. Uneven timing means the shades vary. After members complained about 25fps judder, RTINGS added that case to its test, and over time the industry's scores improved. That improvement is what RTINGS set out to audit: had manufacturers fixed judder, or learned the test?

![Diagram showing refreshes per frame for 25fps content: an uneven 3, 2, 2, 3, 2 pattern inside a 60Hz signal versus the near-even 5, 5, 5, 5, 4 cadence RTINGS measured on its test pattern](/assets/img/posts/tv-judder-cadence.svg)
*The whole problem is division. 25 does not divide into 60 or 120, so the TV has to choose which frames linger. A correction that only triggers for one specific picture is not a correction.*

## Samsung: the name in the code, the fix in the living room

RTINGS found a specific mention of itself in Samsung's judder code, so it did the obvious check. It tested several Samsung TVs with real 25fps content, not patterns, and the fix held up. Samsung told RTINGS it had addressed the underlying problem, and the real-content results match that claim.

I want to dwell on this for a second, because it is the control case for the whole story. A manufacturer reading a review, finding the weakness the review exposed, and shipping a fix that works on real shows is the review ecosystem working as intended. The code comment naming the reviewer is just an engineer leaving a note about why the work was done. If we treat that as scandal, we punish the one behaviour we want more of.

## LG: a detector for the test, a stutter for the show

LG's G6 is the opposite outcome. On RTINGS' standard pattern, the G6 showed almost no judder, running that near-even 5, 5, 5, 5, 4 cadence. On real 25fps content, RTINGS reports, the TV could not de-judder the signal correctly. Inside the firmware, RTINGS found a detector tuned to one very specific brightness histogram, the fingerprint of a white square on a black background: almost every pixel black, a sliver white. One reported code string reads "RTINGS pattern(%u) 25to60(%u) 5554(%u)". When the detector matched, the TV adjusted its frame cadence. When RTINGS changed the pattern's background from black to a very dark gray, a change no viewer would notice, the histogram no longer matched and the improvement disappeared.

That dark-gray swap is the most damning experiment in the investigation, and it is why I am not moved by LG's statement. LG says the RTINGS-related code names "do not indicate features designed to operate solely in specific test environments or exclusively to produce favorable evaluation results," and that the picture technologies also apply to ordinary viewing. Fine. Intent is LG's to claim. Behaviour is measurable, and the measured behaviour was a correction keyed to the test's fingerprint that real shows did not receive. RTINGS, to its credit, stops short of accusing LG of intent and says it cannot tell why the firmware is built this way. I will stop there too. But a fix your customers cannot see is not a fix, whatever the comment in the code says.

![Diagram of one LG G6 in three states: smooth motion on the RTINGS test pattern, the improvement gone when the background changes to dark gray, and stutter remaining on real 25fps content, with a note that firmware 43.22.38 appears to fix real judder](/assets/img/posts/tv-judder-behaviour.svg)
*One TV, three behaviours, firmware before 43.22.38. The middle row is the tell: change nothing a viewer can see, and the fix switches off.*

LG had a second, smaller finding. Its firmware improves white balance for test windows covering 8% to 12% of the screen. RTINGS uses a 10% window, squarely inside that band. At 7% or 13%, measured accuracy changes: still good, RTINGS says, but not as good, and enough to move a score. Nobody's living room contains a 10% white patch, so this one is score-shaping at the margins rather than a broken picture. It still should not be there.

The timeline matters, so here it is plainly. RTINGS says it has been in contact with LG about judder since May 2026, and updates through version 43.21.62 had not fixed real content. Firmware 43.22.38 arrived on December 1, before the video published, and RTINGS says it does now appear to fix judder on real-world content, with the judder code no longer referencing RTINGS. The SDR brightness and white-balance functions still do. RTINGS' formal retest is pending, so "appears to fix" is the honest phrase, and I am keeping it until the retest lands. LG did not scramble after the video; the fix predates it, which cuts both ways. The company had months of contact and shipped a working correction only on December 1.

## TCL and Hisense: upscaling with a narrow door

The TCL and Hisense finding is about upscaling, how a 4K TV sharpens lower-resolution content. Feed these TVs a native 480p signal over HDMI, as RTINGS' upscaling test does, and the setting works. Send the same 480p content inside a 4K signal from a streaming box like an Apple TV, which is how most people actually watch old content now, and the setting appeared to do nothing. RTINGS notes that Sony's equivalent processing still applied some upscaling in that configuration.

Hisense replied that this is by design: embedded low-resolution content inside a 4K signal is a different signal type from native 480p, and its TVs process each accordingly. It called the RTINGS labels engineering notes from a tuning round that partly drew on issues RTINGS reviews had raised, and said they are not a switch that activates for test patterns. TCL did not comment. Hisense also had a window-size result: on the U7SG, HDR brightness tracking followed the target curve closely at the standard 10% window and veered off at other sizes, making the image brighter or darker than mastered.

My read: this is the murkiest of the four, and the least sinister. Treating a DVD player's 480p output differently from a streaming box's 4K wrapper is a defensible engineering choice. The problem is disclosure by omission. A buyer reading an upscaling score earned on native 480p reasonably assumes it describes the box under their TV, and for TCL and Hisense owners it apparently does not. That is a test-coverage failure RTINGS shares some blame for, and RTINGS seems to agree: it changed its tests rather than only pointing fingers.

![Diagram of three test windows on black screens at 7 percent, 10 percent and 13 percent of screen area, showing accuracy dropping outside the standard 10 percent window](/assets/img/posts/tv-test-windows.svg)
*Standard test conditions are public knowledge, which makes them tunable targets. Real highlights and real scenes do not arrive at 10% of the screen.*

## The verdict per brand

| Brand | What RTINGS found | Real-world result | My verdict |
| --- | --- | --- | --- |
| Samsung | RTINGS referenced in judder code | Fix worked on real 25fps content | Legitimate. This is reviews working. |
| LG | Detector tuned to the judder pattern's histogram; white balance tuned for 8-12% windows | Judder fix failed on real content until 43.22.38 | The test-only fix. Update and wait for the retest. |
| TCL | Upscaling tied to native 480p HDMI | Setting appeared inactive for low-res inside 4K | Narrow, undisclosed. No comment from TCL. |
| Hisense | Same upscaling split; HDR tracking accurate mainly at 10% window | Depends how you feed the TV | Plausible design, poor disclosure. |

One scope note before anyone extrapolates: these findings are about picture processing. RTINGS did not report manipulated gaming measurements such as input lag or variable refresh rate, and I am not going to imply otherwise. The damage here is to review scores for motion, color accuracy and upscaling, which is quite enough.

## Test your own TV in fifteen minutes

You do not need a lab. You need one 25fps scene and the discipline to change one thing at a time.

1. **Update first.** On LG sets from 2020 onward, go to Settings, All Settings, Support, Software Update, then Check for Updates, [per LG's own guide](https://www.lg.com/ca_en/support/product-support/troubleshoot/help-library/cs-CT20098005-20150151303053/). Version numbers vary by model and region, so install whatever is newest rather than hunting for 43.22.38 specifically. Turn on Auto Update in the same menu while you are there.
2. **Pick a real 25fps scene.** A British, European or Australian series works. Choose a slow sideways camera pan or a scrolling credit roll, note the timestamp, and watch it twice. Judder shows up as a rhythmic hitch in the pan, not random stutter. Buffering pauses picture and sound together; judder leaves the sound alone.
3. **Toggle frame-rate matching on your streamer.** On Apple TV it is Settings, Video and Audio, Match Content, then Match Frame Rate. Replay the same scene. Watch the TV's input banner: if the signal switches to 50Hz, the TV no longer has to squeeze 25fps into 60Hz, and a pan that smooths out tells you the problem was the signal path, not the panel.
4. **Compare the TV's own app against the HDMI box.** Play the same title in the TV's built-in app, then through your streaming box. If motion differs, you have found a processing split like the TCL and Hisense one, and the better-looking path is the one to keep using.
5. **Check upscaling the way you actually watch.** Play an old SD title through your streaming box and toggle the TV's upscaling or sharpness setting. If nothing visibly changes, try a native low-resolution source, a DVD player if you still own one. A setting that only wakes up for native 480p is worth knowing about before you pay for it in a buying decision.

If you play content from a PC, the same frame-rate matching logic applies, and it is one reason home-theater PC setups keep winning converts; our [LibreELEC Hades piece](/posts/libreelec-hades-brings-dolby-vision-to-pcs/) covers the Dolby Vision side of that world.

## What RTINGS changed, and the uncomfortable trade-off

RTINGS responded the right way. It altered its LG judder pattern, uses a secret pattern for Hisense's HDR tracking, varies window sizes instead of only testing at the standard 10%, keeps some test parameters undisclosed, checks measurements against real content, and updated the affected reviews. Its stated goal is a test where passing means the manufacturer made a better product.

I support the change and I still find the secrecy uncomfortable, because secret tests are exactly what open methodology was supposed to prevent. A lab that publishes everything can be gamed; a lab that hides parameters asks for trust it used to earn with receipts. RTINGS is threading that needle about as well as it can be threaded, publishing most of its method and hiding the parts that function as exam answers. But notice what this costs all of us: every future score now carries an asterisk that says the test was designed so the manufacturer could not study for it. That is better than a gamed score. It is worse than a world where studying for the test meant making a better TV.

Samsung showed that world is possible. The fix that names the reviewer and still works on your couch is the whole point of reviewing. LG's G6, until December 1, was the other thing. Update your firmware, run the fifteen-minute check, and from now on read TV reviews the way you would read any measurement: ask what firmware was tested, whether real content was checked, and whether the score survived a retest. A number that cannot answer those questions is just a square on a black background, waiting to be recognized.

## Frequently asked questions

**Did LG cheat on RTINGS' judder test?**

RTINGS does not use that word, and neither do we. What RTINGS documented is narrower and, in its own way, worse: on the LG G6, a detector tuned to the brightness fingerprint of RTINGS' test pattern switched on a judder correction that real 25fps shows did not get. Change the test background from black to very dark gray and the correction vanished. LG says the code names do not mean features were built only for tests. The behaviour, though, only showed up for the test.

**Which TV brands had RTINGS references in their firmware?**

Four: LG, Samsung, TCL and Hisense. The outcomes differ sharply. Samsung's judder fix also worked on real 25fps content when RTINGS checked several Samsung TVs. LG's judder fix did not, until firmware 43.22.38. TCL and Hisense had upscaling that worked on a native 480p HDMI signal but appeared to do nothing when the same low-resolution content arrived inside a 4K signal from a streaming box.

**Does firmware 43.22.38 fix the LG judder problem?**

It appears to. RTINGS tested firmware 43.22.38, released December 1, 2026, and says it does now appear to fix judder on real-world content, and that the judder code no longer references RTINGS. Two caveats: RTINGS' formal retest is still pending, and LG's SDR brightness and white-balance code still references RTINGS. Install the newest firmware your TV offers, since version numbers vary by model and region.

**Can I still trust TV review scores?**

Trust the retested ones. RTINGS changed its LG judder pattern, keeps its Hisense HDR pattern secret, varies test window sizes instead of only using the standard 10 percent, and updated the affected reviews with results from the altered tests. A review score from before December 2026, on a firmware version nobody names, deserves more skepticism than a retest that states its firmware and checks real content.
