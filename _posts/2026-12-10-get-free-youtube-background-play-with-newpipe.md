---
title: "Get Free YouTube Background Play With NewPipe"
date: 2026-12-10 20:17:00 +0700
categories: [Mobile]
tags: [newpipe, youtube, background-play, android, f-droid, open-source]
description: "NewPipe plays YouTube in the background for free, with no account and no ads. Here is how to install it safely, what it does better than Premium, and where it falls short."
author: marcus
image:
  path: /assets/img/posts/newpipe-background-play-lead.svg
  alt: "NewPipe's play queue with Blender open movies lined up (Screenshot: NewPipe project)"
og_image: /assets/og/get-free-youtube-background-play-with-newpipe.png
faq:
  - q: "Is NewPipe free?"
    a: "Yes, completely. It is open source under the GPL 3.0 license, with no ads, no account, and no paid tier. The current release is 0.29.3, published on November 10, 2026."
  - q: "Does NewPipe work on iPhone?"
    a: "No. NewPipe is Android only, and it needs Android 6.0 or newer. It is not on Google Play or the App Store, so iPhone users need a different route to background play."
  - q: "Why did NewPipe suddenly stop working?"
    a: "YouTube changes its site regularly, and NewPipe reads YouTube's pages instead of using an official API, so a YouTube change can break playback overnight. The fix is almost always the same: update to the latest release from F-Droid or GitHub."
  - q: "Can I bring my YouTube subscriptions into NewPipe?"
    a: "Yes. Export them from Google Takeout as a CSV or ZIP, then import the file from NewPipe's Subscriptions screen. They live on your phone after that and do not sync to any account."
---

YouTube charges $15.99 a month in the US for background play, as part of Premium, after raising the individual plan from $13.99 in April 2026. That is the price of listening to a podcast with your screen off. I think that is a silly thing to paywall, and I am not the only one. NewPipe has been doing the same job for free since 2015, with no account, no ads, and no Google services on your phone at all.

My verdict up front: if you mostly listen to YouTube rather than watch it, podcasts, music mixes, lectures, long interviews, install NewPipe and stop paying for the privilege of turning your screen off. If you want your watch history and subscriptions to follow you across devices with zero maintenance, keep paying. NewPipe is a local app, not a service, and that is both its best feature and its main catch.

## Install it from the right place

NewPipe is not on Google Play, and that is deliberate. Google's developer policies do not allow apps that download YouTube content, so the project distributes everywhere else. There are only three sources you should trust, and the project's own site lists all of them.

The easiest route is F-Droid, the open-source app store. Install the F-Droid app from f-droid.org, search for NewPipe, and install it. Updates then arrive through F-Droid like any other app, which matters more than it sounds like, because NewPipe breaks and gets fixed often. The project also runs its own F-Droid repository, listed on newpipe.net with a QR code, for updates that arrive even faster. The standard F-Droid catalog can lag behind a hotfix by days, and when YouTube breaks playback, days feel long.

The third route is the APK straight from the [TeamNewPipe releases page on GitHub](https://github.com/TeamNewPipe/NewPipe/releases). The current release is 0.29.3, published November 10, 2026, a hotfix for Bandcamp and SoundCloud extraction. The APK is about 16 MB and needs Android 6.0 or newer. Support for Android 5 ended with 0.29.0, so a very old phone stays on 0.28.7.

One warning that will save you a headache: pick one source and stick with it. The F-Droid build and the GitHub build are signed with different keys, so Android will refuse to update one with the other. Switching sources means uninstalling and starting over, subscriptions included. Skip the random APK mirror sites entirely. A repackaged APK is the oldest trick in the book, and the official channels are free anyway.

## The button that matters

Setup takes about a minute because there is no setup. Open the app, search for a video, and play it. No sign-in screen, no permissions lecture, no onboarding carousel. Under the video title sit three small buttons: background, popup, and download. The background one, a headphones icon, is the whole point of this article.

Tap it and the audio keeps playing when you leave the app or lock the screen. Playback controls live in the notification shade, and the app only fetches the audio stream, so it uses less mobile data than a video playing in the background. The same buttons show up in the long-press menu on search results and playlists, so you can queue an hour of audio without opening each video first. The play queue holds the whole session, and you can reorder it or set the speed. The project's own screenshots show a queue running at 1.26x, which is exactly the speed I listen to most podcasts at.

That is the feature YouTube sells for $15.99 a month. The cheaper official alternative is Premium Lite at $8.99, which has covered background play for most non-music videos since February 2026. NewPipe still wins on price, and on the fact that it never shows you an ad before the thing you actually wanted to hear.

## The popup player is the bonus you will actually use

Background play gets the headline, but the popup player is the feature I keep coming back to. Tap the popup button and the video shrinks into a small floating window you can drag anywhere and resize. It stays on top of whatever else you are doing, your messages, a map, a browser. The video just refuses to leave.

![NewPipe's popup player floating over a browser window](/assets/img/posts/newpipe-popup-player.svg){: width="350" }
*The popup player floats over any app and can be moved and resized. (Screenshot: NewPipe project)*

There is an audio-only mode too, which strips the video stream entirely. Between that and the background player, NewPipe is really a podcast app wearing a YouTube skin.

## Downloads and playlists, all on your phone

The download button opens a small dialog with a choice the official app never gives you: video, audio, or captions, each in the format and resolution you pick. A 720p copy of one of the Blender shorts runs about 32 MB, and picking audio only costs a fraction of that.

One honest note here. YouTube's terms do not allow downloading its content unless YouTube expressly allows it, and NewPipe does not change that. Save things you have the right to save, your own uploads, Creative Commons work, the Blender open movies the project itself uses in its screenshots, and treat the rest as a gray area you are choosing to walk into.

Playlists and bookmarks work the same local way. You build lists inside the app, they live on your device, and everything can be exported to a file, so moving to a new phone is a matter of copying one export rather than rebuilding your library by hand.

![NewPipe's download dialog with video, audio, and caption options](/assets/img/posts/newpipe-download-dialog.svg){: width="350" }
*Downloads let you pick video, audio, or captions, plus format and resolution. (Screenshot: NewPipe project)*

## Bring your subscriptions with you

The part people worry about most is subscriptions, and the answer is less painful than it sounds. NewPipe never signs in to your Google account, so nothing syncs automatically. Instead, you export your subscriptions once from Google Takeout, as a CSV file or a ZIP containing it, then import that file from NewPipe's Subscriptions screen. NewPipe has accepted the Takeout file directly since version 0.21.10, so the process is one export and one import, and then your feed works.

After that, your subscriptions live on your phone. That is genuinely good for privacy, and genuinely annoying in one specific way: nothing follows you to a tablet or a new phone unless you export and import again. There is no watch history sync either, and no personalized recommendations, because there is no account to build them from. I consider that a fair trade, but if your YouTube habit depends on the algorithm surfacing the next video, you will feel the difference on day one.

It also plays SoundCloud, Bandcamp, PeerTube, and the Chaos Computer Club's media archive, media.ccc.de, from the same interface. Bandcamp and SoundCloud were the whole reason for the 0.29.3 hotfix in November.

## Where it bites back

No free lunch, and NewPipe's bill comes due in maintenance. The app reads YouTube's web pages instead of using Google's official API, which is why it can skip the account and the ads. It is also why a quiet change on YouTube's side can break playback overnight. The project's release history is a long series of exactly that: a YouTube change, a hotfix, repeat.

In practice this means two habits. Keep the app updated, and when something stops playing, update before you assume anything else is wrong. F-Droid users get the fix automatically. APK users have to remember to check, and that is the real cost of the free tier: a minute of attention every few weeks.

The other cost is support. There is no help desk, no company to email, just a GitHub issue tracker and a community that translates the app into more than 70 languages. That is plenty for a free app, and it is not the same as a service with a service level agreement. Go in with that expectation and you will not be disappointed.

![Bookmarked playlists in NewPipe, stored locally on the device](/assets/img/posts/newpipe-bookmarks.svg){: width="350" }
*Bookmarks and playlists live on your phone, not on a server. (Screenshot: NewPipe project)*

## Who should install it

Install NewPipe if you listen to YouTube more than you watch it, if you are tired of paying a monthly fee to turn your screen off, or if you want a YouTube client with no account attached to it. It is free, open source under the GPL 3.0, light at around 16 MB, and it runs on phones back to Android 6.0.

Skip it if you want your subscriptions and history on every device without thinking about it, or if you never want to think about app updates at all. In that case, Premium Lite at $8.99 covers background play for most non-music videos, and full Premium at $15.99 adds music and downloads. Both are fine products. They are just charging you every month for something a small open-source team gives away, and has given away for a decade.

The install takes two minutes. The background button takes one tap. If your whole YouTube life does not live in the recommendations feed, NewPipe is the easiest money you will save this year.

## Frequently asked questions

**Is NewPipe free?**

Yes, completely. It is open source under the GPL 3.0 license, with no ads, no account, and no paid tier. The current release is 0.29.3, published on November 10, 2026.

**Does NewPipe work on iPhone?**

No. NewPipe is Android only, and it needs Android 6.0 or newer. It is not on Google Play or the App Store, so iPhone users need a different route to background play.

**Why did NewPipe suddenly stop working?**

YouTube changes its site regularly, and NewPipe reads YouTube's pages instead of using an official API, so a YouTube change can break playback overnight. The fix is almost always the same: update to the latest release from F-Droid or GitHub.

**Can I bring my YouTube subscriptions into NewPipe?**

Yes. Export them from Google Takeout as a CSV or ZIP, then import the file from NewPipe's Subscriptions screen. They live on your phone after that and do not sync to any account.
