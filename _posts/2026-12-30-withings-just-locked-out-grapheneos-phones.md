---
title: "Withings Just Locked Out GrapheneOS Phones"
date: 2026-12-30 19:49:00 +0700
categories: [Mobile]
tags:
  - withings
  - grapheneos
  - android
  - play-integrity
  - smartwatch
description: "Withings app 26.50.1 now refuses GrapheneOS and microG phones, even with Play installed. What broke, why the security argument is shaky, and your options."
author: marcus
image:
  path: /assets/img/posts/withings-grapheneos-lead.svg
  alt: "A Withings ScanWatch Nova on its charger (Photo: Kaitlyn Cimino / Android Authority)"
og_image: /assets/og/withings-just-locked-out-grapheneos-phones.png
faq:
  - q: "Which phones does the Withings block affect?"
    a: "Android phones running GrapheneOS or a setup based on microG, such as /e/OS. Withings says version 26.50.1 of its app will no longer work on those systems even if the Play Store is installed. The change is Android only, so iPhones are not affected."
  - q: "Can I still use my Withings watch without the app?"
    a: "The watch still tells the time and tracks on the wrist, but setup and syncing run through the app, and Withings says its devices cannot be set up from a computer. Data already in your account can be exported as CSV from the web dashboard. Gadgetbridge added initial support for the ScanWatch, ScanWatch 2 and ScanWatch Light in November, though testing was still limited."
  - q: "Am I owed a refund?"
    a: "Not automatically. GrapheneOS says owners are owed one regardless of purchase date, but Withings has announced no refund program. Withings gives 30 days for direct orders, and beyond that your rights depend on the retailer and the consumer law where you live. Recent buyers have the strongest case."
  - q: "Why does Play Integrity reject GrapheneOS?"
    a: "Its device verdict requires a Google-certified manufacturer image with a locked bootloader. GrapheneOS is signed with its own keys, so it fails the certification part even with verified boot on. Android hardware attestation can check the boot state and signing key directly, which would let an app allow GrapheneOS if it chose to."
---

If you wear a Withings watch and carry a GrapheneOS phone, your setup stopped working this month, and neither device is broken. Withings updated its Android app to ask Google whether your phone's operating system is on an approved list. GrapheneOS is not, so the app refuses to run, and the watch on your wrist lost the only official way to sync.

I cover phones and apps here, and I have watched this exact fight play out with banking apps for years. We covered [GrapheneOS warning that Google is coming for its bootloader](/posts/grapheneos-says-google-is-coming-for-your-bootloader/) last month, and this is that pressure arriving through a watch app instead. A health watch is a different case. You paid for hardware, in some cases $369.95 for a ScanWatch 2 at Withings' own store, and a software update just changed what that hardware is allowed to talk to. That deserves more scrutiny than a release note gives it.

## What actually changed

The change sits in [Withings' Q4 release notes](https://support.withings.com/hc/en-us/articles/50398036309905-Withings-App-2026-Q4-Release-Notes), dated December 21, as one bullet under version 26.50.1: a "Security Update (Android Only) for Google Play Integrity now requires a registered OS." The next sentence names the casualties. The app "will no longer work on devices running GrapheneOS or MicroG even if the Play Store is installed."

That last clause matters. Plenty of GrapheneOS owners install Google Play in the sandboxed compatibility layer and get on with life. It does not help here. The check is not about whether Play exists on the phone. It is about who signed the operating system, and GrapheneOS signs its own releases.

microG users are in the same boat, which means /e/OS phones and other Google-free builds too. iPhones are untouched. So are ordinary Android phones from Samsung, Google, and the rest, which is rather the point.

The practical fallout lands on everything that syncs through the app: ScanWatch models, Body scales, sleep trackers, blood pressure monitors. [Android Authority](https://mobile.androidauthority.com/withings-blocks-grapheneos-3750519/) found one owner with three ScanWatches and a Body Scan scale who had used the gear for years. Withings' own spec pages say its devices "cannot be set up from a computer," so a watch still in its box needs a phone the app accepts before it does anything at all.

![The Withings app showing a Cardio Check-Up ECG result on a phone](/assets/img/posts/withings-app-cardio-checkup.svg){: width="350" }
*The app is where ECG results, sleep, and weight history live. Lose the app and the hardware goes quiet. (Image: Withings)*

## The security argument does not hold up well

Withings calls this a security update, and on the surface that sounds reasonable. Health data is sensitive. Nobody wants a tampered app feeding fake readings into an account, or a compromised phone reading your heart history.

Here is the problem. Play Integrity's device verdict does not measure how secure your phone is. On modern Android it checks for hardware-backed proof that the bootloader is locked and the loaded system is a certified manufacturer image. GrapheneOS passes the locked bootloader part. It fails the certified part, because Google does not certify it. A years-old stock phone with stale patches can pass while a current GrapheneOS Pixel, which ships fixes fast and locks down far more than stock, cannot. That is a licensing check wearing a security badge.

GrapheneOS has published an [attestation compatibility guide](https://grapheneos.org/articles/attestation-compatibility-guide) making exactly this point, and the technical claim is sound. Android's hardware attestation API reports the verified boot state and the OS signing key fingerprint directly, signed by the phone's secure hardware. An app can check both, then allow GrapheneOS's published release keys alongside the manufacturer images. The project calls that a stronger form of attestation than Play Integrity, and it avoids depending on Google's servers at all. Withings could have taken that route. It chose the simpler one that locks people out.

![Diagram comparing Play Integrity with Android hardware attestation](/assets/img/posts/withings-attestation-paths.svg)
*Both checks use the phone's secure hardware. Only one of them can say yes to GrapheneOS. (Diagram: loop and stack)*

To be fair to Withings, it never promised GrapheneOS support, and plenty of companies make the same choice quietly. The difference is the hardware. A bank can point you at its website. A ScanWatch has no website. When the companion app is the only door, closing it strands a physical product someone already bought.

## GrapheneOS wants refunds. Reality is messier

The GrapheneOS project responded on December 28 with a campaign, not a complaint. It told watch owners to start the refund process, dispute the charge with their payment provider before the chargeback window closes, and leave negative reviews on Withings products. Its position is blunt: "It doesn't matter how long ago you purchased a Withings device, you're owed a refund if you use GrapheneOS."

I agree with the anger and not quite with the advice. A chargeback is a blunt instrument, it can get your account with the retailer flagged, and on a watch bought two years ago it will likely fail anyway. Withings has announced no refund program. Its standard policy gives 30 days from receipt for direct orders. Past that, your rights depend on the retailer and local consumer law. Recent buyers, especially anyone inside a holiday return window, have a clean case and should use it. EU buyers may have stronger conformity arguments when a product stops working as sold, but that is a claim to make to the seller, not a guarantee.

If you do ask, keep it boring and documented: receipt, the release note naming your operating system, and a short note that the device no longer syncs with your phone. That paper trail helps with a retailer, a card dispute, or a consumer agency, in that order.

![Withings ScanWatch 2 in black and silver](/assets/img/posts/withings-scanwatch-2-packshot.svg){: width="350" }
*The ScanWatch 2 sells for $369.95 at Withings' store. That price is why an app lockout stings. (Image: Withings)*

## Your options, ranked by how much I like them

First, if the app still works on your phone, turn off auto-update for it in the Play Store and buy yourself time. Owners report the last version without the check is the 26.50.0 beta, and one /e/OS user was told by support that staying on 26.48 might work as a workaround, with no guarantee. Treat an old version as a bridge, not a home. It will age, and sideloading random APKs from mirror sites to chase it is a genuinely bad idea for an app holding health data.

Second, try Gadgetbridge if you own a watch. The open-source companion app added initial support for the ScanWatch, ScanWatch 2, and ScanWatch Light in November. Initial is the honest word here, and testing on the ScanWatch 2 was limited, so check what syncs before you rely on it. Scales and sleep trackers have no equivalent rescue.

Third, export your history now, whichever way you jump. Withings lets you [download your data as CSV](https://support.withings.com/hc/en-us/articles/201491377-Withings-App-Online-Dashboard-Exporting-my-data) from the web dashboard: avatar, Settings, pick the user, then Download my data. That covers what already reached your account. Readings still sitting on a watch that cannot sync are not in there, which is its own argument for acting before the onboard memory fills.

The remaining options are the ugly ones. Move the app to an iPhone or a stock Android phone, reflash your Pixel back to Google's image, or sell the watch. All three mean Withings' update gets to decide what phone you carry. I would not reward that quickly, but I also would not pretend the choice is free.

Withings has not explained the decision beyond the release note, and reporters who asked have not heard back yet. The fix is available and documented: check hardware attestation, allow the GrapheneOS keys, keep the security story honest. Until then, if you run GrapheneOS or microG, do not buy Withings hardware, and if you already own some, export your data and check your return window this week, while both are still yours to use.

## Frequently asked questions

**Which phones does the Withings block affect?**

Android phones running GrapheneOS or a setup based on microG, such as /e/OS. Withings says version 26.50.1 of its app will no longer work on those systems even if the Play Store is installed. The change is Android only, so iPhones are not affected.

**Can I still use my Withings watch without the app?**

The watch still tells the time and tracks on the wrist, but setup and syncing run through the app, and Withings says its devices cannot be set up from a computer. Data already in your account can be exported as CSV from the web dashboard. Gadgetbridge added initial support for the ScanWatch, ScanWatch 2 and ScanWatch Light in November, though testing was still limited.

**Am I owed a refund?**

Not automatically. GrapheneOS says owners are owed one regardless of purchase date, but Withings has announced no refund program. Withings gives 30 days for direct orders, and beyond that your rights depend on the retailer and the consumer law where you live. Recent buyers have the strongest case.

**Why does Play Integrity reject GrapheneOS?**

Its device verdict requires a Google-certified manufacturer image with a locked bootloader. GrapheneOS is signed with its own keys, so it fails the certification part even with verified boot on. Android hardware attestation can check the boot state and signing key directly, which would let an app allow GrapheneOS if it chose to.
