---
title: "Freenet 1.0 Wants to Replace the Web"
date: 2026-12-27 07:52:00 +0700
categories: [Dev Tools, Networking]
tags:
  - freenet
  - peer-to-peer
  - decentralization
  - webassembly
  - open-source
description: "Freenet 1.0 promises apps with no servers and no owner in control. The 1.0 label is a compatibility promise, not a finished product. Here is what actually runs today."
author: priya
image:
  path: /assets/img/posts/freenet-1-river-lead.svg
  alt: "River group chat running on Freenet, with rooms on the left and a live conversation in the middle (Image: Freenet)"
og_image: /assets/og/freenet-1-0-wants-to-replace-the-web.png
faq:
  - q: "Is Freenet 1.0 the same Freenet from the 2000s?"
    a: "No. The original Freenet was spun off in March 2023 and is now maintained as Hyphanet. Freenet 1.0 is a ground-up redesign, written in Rust, and it is not compatible with the old network."
  - q: "Does Freenet make you anonymous like Tor?"
    a: "No. Freenet does not provide built-in anonymity. It is about removing servers and central control from applications, not hiding who you are. If anonymity is what you need, this is the wrong tool."
  - q: "What does the 1.0 label actually promise?"
    a: "Backwards compatibility for applications. The contract and delegate interfaces will keep changing, but in ways that preserve compatibility with contracts already deployed on the network. Founder Ian Clarke still calls the project experimental in many respects."
  - q: "How can I try Freenet without installing anything?"
    a: "The project hosts a gateway, so you can try Freenet in your browser, and River, its group chat app, is open to join. Running your own node is the fuller version, since your computer then contributes bandwidth, storage, and processing to the network."
---

Ian Clarke released [Freenet 1.0](https://freenet.org/about/news/freenet-1-0/) on Christmas Day and did not undersell it. His opening line calls it "a decentralized replacement for the World Wide Web." I have read enough decentralization pitches to flinch at that sentence. What kept me reading is the sentence right after the hype, where Clarke admits the thing is still experimental and asks for a bigger audience precisely because it needs stress-testing.

That honesty is the story. Freenet 1.0 is not a finished web replacement. It is a working network, live for about a year, with real apps on it and a specific promise attached to the version number. Whether you should care depends on whether that promise is the one developers have been waiting for.

## What 1.0 actually means

Most 1.0 releases mean "feature complete." This one does not, and Clarke says so plainly. The network has been running for a year, spent on bugs, performance, and learning how routing and synchronization behave outside a lab. The code itself barely changed for the release. What changed is the commitment: the contract and delegate interfaces, the two surfaces developers build against, will keep improving in ways that preserve compatibility with contracts already deployed.

That sounds bureaucratic until you think about what it prevents. On a normal platform, the owner can deprecate an API, change the terms, or shut the service down, and your app dies with it. Freenet's pitch is that nobody, including an app's own creator, has inherent control over its users. A compatibility promise is how you make that pitch credible to a developer deciding whether to build something they cannot later be locked out of.

I find that more convincing than any feature list. It is also a promise the project now has to keep in public, which is the hard part.

## How an app runs with no server

Every website you use runs on servers someone owns, pays for, and controls. Freenet flips the hosting onto its users. Everyone running a node contributes a little bandwidth, storage, and processing power, and together those computers host every app on the network. As more people use an app, more peers hold and serve its data, so capacity is supposed to grow with demand instead of melting a single origin server.

An app is split into three parts, and the split is the clever bit.

![Diagram of Freenet's three parts: contract, delegate, and UI](/assets/img/posts/freenet-1-architecture.svg)
*Shared state, private state, and interface, kept apart on purpose. (Chart: loop and stack, based on the Freenet manual)*

The **contract** is the shared, public state: a WebAssembly module that defines what data is valid and how replicas of it merge, replicated across peers with no global consensus and no blockchain. The **delegate** is private: a local WebAssembly agent on your device that holds your keys and secrets and signs things on your behalf, so the app itself never sees them. The **UI** is an ordinary web interface, except it is downloaded from the network itself rather than from a company's server.

If you have built on federated systems like Mastodon or Matrix, notice what is missing: there is no home server. Your account is not an entry in someone's database. That is a genuinely different shape, and it is why the "replacement for the web" framing, while grand, is not empty.

## What is actually running

A platform with no apps is a whitepaper. Freenet has apps, and the announcement lists them without much padding: River for group chat, Fora for forums and imageboards, FreeChess, a shared 3D voxel world called VoxRedux, a collaborative pixel canvas, FreeHole for encrypted file transfer, Freebird for microblogging, and a search app. The discovery directory, Atlas, itself built on Freenet, lists over 180 of them.

![Examples of apps already running on Freenet](/assets/img/posts/freenet-1-apps.svg)
*Chat, games, file transfer, and discovery, all serverless. (Chart: loop and stack, data: Freenet)*

I would not move my group chat to River tomorrow. It is a test application for the core capabilities and the project treats it that way. But a chat app with private rooms, a forum, and a chess game running with no servers at all is a different kind of proof than a demo video. These are the exact workloads, real-time, multi-user, stateful, that decentralized systems usually hand-wave.

## The name problem, and the anonymity problem

Two warnings before anyone installs this expecting the old Freenet.

First, this is not the Freenet from the 2000s. That project, the anonymous distributed data store Clarke designed as an undergraduate in 1999, was spun off in March 2023 and lives on as Hyphanet. The new Freenet is a redesign, written in Rust, incompatible with the old network. The rename was disputed by the original maintainers, and the project's own FAQ acknowledges that. If you go looking for the old network, you want Hyphanet.

Second, and more important: Freenet does not provide anonymity. It is not Tor and it is not trying to be. The goal is removing servers and central control from applications. Your keys stay on your device and no company sits in the middle, but nobody is hiding your network presence for you. Anyone who installs Freenet believing otherwise has misunderstood the product in a way that could actually hurt them.

## Where I land

The honest summary is Clarke's own: experimental, with open problems and undiscovered bugs, ready for a larger audience because some things about a decentralized network cannot be learned until enough people use it. That is a reasonable thing to ship. It is not a reasonable thing to bet your company's product on this quarter.

What I would do is try it. The project hosts a gateway, so you can [try Freenet in your browser](https://freenet.org/about/news/freenet-1-0/) with no install, and River is open to join. If you are a developer, the quickstart and tutorial are the real test: build a small contract, deploy it, and see whether the model clicks. Running your own node is the fuller version, since your machine then carries part of the network.

We have had twenty-five years of "replace the web" projects, and most died as manifestos. This one shipped a network, kept it up for a year, put 180 apps on it, and made a narrow, checkable promise about compatibility. That is not the web replaced. It is the first version of the argument I can actually go and test, and I respect that more than the headline.

## Frequently asked questions

**Is Freenet 1.0 the same Freenet from the 2000s?**

No. The original Freenet was spun off in March 2023 and is now maintained as Hyphanet. Freenet 1.0 is a ground-up redesign, written in Rust, and it is not compatible with the old network.

**Does Freenet make you anonymous like Tor?**

No. Freenet does not provide built-in anonymity. It is about removing servers and central control from applications, not hiding who you are. If anonymity is what you need, this is the wrong tool.

**What does the 1.0 label actually promise?**

Backwards compatibility for applications. The contract and delegate interfaces will keep changing, but in ways that preserve compatibility with contracts already deployed on the network. Founder Ian Clarke still calls the project experimental in many respects.

**How can I try Freenet without installing anything?**

The project hosts a gateway, so you can try Freenet in your browser, and River, its group chat app, is open to join. Running your own node is the fuller version, since your computer then contributes bandwidth, storage, and processing to the network.
