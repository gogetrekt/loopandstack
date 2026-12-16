---
title: "ChatGPT Can Now Drive Your Mac"
date: 2026-12-16 09:22:00 +0700
categories: [AI Tools]
tags: [chatgpt, openai, skydive, macos, computer-use, ai-agents]
description: "OpenAI's Skydive lets ChatGPT watch your Mac screen live and click, type and navigate while you talk. Here is who gets it, what it costs in usage, and the permission checklist to run before you let it drive."
author: daniel
image:
  path: /assets/img/posts/chatgpt-skydive-mac-lead.svg
  alt: "The ChatGPT Mac app sidebar with the Open Skydive tooltip over the new Skydive icon next to the profile (Screenshot: OpenAI)"
og_image: /assets/og/chatgpt-can-now-drive-your-mac.png
faq:
  - q: "What is Skydive in ChatGPT?"
    a: "Skydive is a new mode in the ChatGPT desktop app for macOS, launched on December 14, 2026. It watches a live video feed of your screen and clicks, types and navigates across your apps while you give instructions by voice or text. It runs on GPT-6.1 Terra and replaces the older screenshot-by-screenshot computer use loop."
  - q: "Who can use Skydive?"
    a: "ChatGPT Pro users outside the EEA, United Kingdom and Switzerland, and Business Premium users worldwide. Free, Go, Plus and Business Standard seats are excluded at launch. You also need a Mac on macOS 26 or later with the latest ChatGPT desktop app. Windows support is promised with no date."
  - q: "How much does Skydive cost?"
    a: "There is no separate charge, but Skydive draws from your existing ChatGPT and Codex usage allowance, including while it is only listening. OpenAI estimates a full allowance buys about 5 hours a week on Pro 100, 10 on Pro 200, 25 on Pro 500 at Default speed, 2.7 on Pro 500 at Fastest speed, and 5 on Business Premium."
  - q: "Is Skydive safe to turn on?"
    a: "It needs macOS Screen Recording and Accessibility permissions, which together mean full desktop control, so treat the first week as a supervised trial. OpenAI says screen images, video and audio are never stored, and Skydive pauses for review before actions like sending a message or permanently deleting files. Keep sensitive windows closed while it works, and use the Stop button rather than grabbing the mouse when something goes wrong."
---

Computer use has been the clumsiest part of AI agents for two years. You give an instruction, the model takes a screenshot, thinks, clicks, takes another screenshot, and you watch a slideshow of your own desktop at half speed. Skydive, which OpenAI launched on December 14 inside the ChatGPT app for Mac, throws that loop away. It watches a live video feed of your screen and starts moving while you are still mid-sentence.

My verdict up front: this is the first computer-use feature I would actually leave on during real work, and I still would not hand it an unsupervised afternoon. The plumbing is genuinely new. The price gate, the permissions, and the way it burns your shared usage allowance are the real decision. Run the checklist below before you click Allow on anything.

## What actually changed

Older computer use, OpenAI's own included, worked in turns: request a screenshot, send it to the model, act, request a new screenshot to see what happened. Every step waited for the last one. Skydive streams instead. Your desktop goes to the model as continuous video, including while actions are still running, and your voice arrives as a stream of audio tokens rather than a finished recording. That is why it can start on step one of a task before you have finished describing step three.

![Diagram comparing the old screenshot loop with Skydive: previous computer use requests a screenshot, sends it, acts, then takes a new screenshot, while Skydive streams live video and live audio continuously as the model acts](/assets/img/posts/chatgpt-skydive-live-video-v2.svg)
*The architectural change in one picture. The old loop sees stills; Skydive sees motion and hears you in real time (Diagram: loop and stack, after OpenAI).*

Two consequences matter more than the speed headline. First, Skydive can guide instead of act. It overlays pointers, drawings and text on your screen, so you can ask where a setting lives and it circles the control, then say "do it for me" and it takes the cursor. If you are learning software you will use again, guide mode teaches you the tool. Act mode just does the chore. I would use guide mode far more than OpenAI's marketing suggests.

Second, it is not autonomous in the way agent demos usually imply. You watch it work, you redirect it mid-task by talking or typing, and moving your mouse prioritizes your input. OpenAI says it pauses for a few seconds and asks for review before actions like sending a message or permanently deleting files. Think of a fast junior colleague with your screen shared, not a robot you send off to work alone. That framing is less exciting and much more accurate.

Skydive runs on GPT-6.1 Terra, the model behind ChatGPT's existing computer use, in a rebuilt harness. Do not confuse it with GPT-6.3 Astra, the flagship OpenAI shipped on December 11. We covered [what Astra's video understanding changes](/posts/gpt-6-3-astra-can-finally-watch-video/) earlier this week; Skydive is a different bet, speed of interaction rather than depth of perception.

## The speed claims, read carefully

OpenAI's numbers are big, so let me put them in the right buckets. Response time, meaning how fast the model can see new information and click on it, is 17 times faster on the Default tier and 26 times faster on Fastest than the same GPT-6.1 Terra model in the old computer-use setup, [according to OpenAI](https://openai.com/index/meet-skydive/). On OSWorld 2.1, a benchmark of desktop tasks, Skydive finished in about 2 minutes per task against 11 minutes before, at similar accuracy. For context, OpenAI puts the median human time at 1.6 hours per task, which tells you these are long, fiddly jobs, not "open my email."

Every one of those figures is OpenAI measuring itself. No independent test had been published when I wrote this, and [Reuters notes the same caveat](https://www.reuters.com/technology/what-is-openais-skydive-how-does-it-let-chatgpt-run-your-computer-2026-12-15/) in its launch explainer. The direction is believable, because removing the screenshot round-trip mechanically removes most of the waiting. The exact multiples will depend on your apps. Skydive still waits for slow pages exactly like you do. A 26x faster model driving a beach-balling spreadsheet is still a beach ball.

## Who gets it, and who is locked out

This is where the story gets less fun. Skydive is rolling out to Pro users outside the EEA, United Kingdom and Switzerland, and to Business Premium users globally. Everyone else waits.

| Plan | Skydive at launch |
| --- | --- |
| Pro 100 ($100/mo),<br>outside EEA/UK/Switzerland | Yes |
| Pro 200 ($200/mo),<br>outside EEA/UK/Switzerland | Yes |
| Pro 500 ($500/mo),<br>outside EEA/UK/Switzerland | Yes, plus<br>Fastest speed |
| Business Premium seat | Yes,<br>worldwide |
| Free, Go, Plus,<br>Business Standard | No |
| Windows, any plan | Not yet,<br>no date given |

You also need macOS 26 or later. That requirement is quietly brutal: an older Mac that cannot update will not run Skydive no matter what plan you pay for, and OpenAI's getting-started steps do not shout about it. If you are in Indonesia, Pro access outside the excluded regions includes you in principle, but the rollout is gradual. Update the app, look for the Skydive icon at the bottom-left of the sidebar, and if it is missing after a quit-and-reopen, your account has not been reached yet. [MacRumors has the same checklist](https://www.macrumors.com/2026/12/14/openai-skydive-real-time-mac-control/) from launch day.

## Setting it up takes five minutes. Deciding to is the work

The mechanics are short. Update the ChatGPT desktop app, click the Skydive icon next to your profile, and follow the prompts. After setup it also lives in your Dock and opens from any app with a shortcut, Control + Space by default. Command + D switches between voice and typing mid-session, and pressing Escape twice within a second stops it.

![The Skydive icon in the macOS Dock, a blue cloud-shaped glyph with its name label showing above it, sitting next to the ChatGPT app icon](/assets/img/posts/chatgpt-skydive-dock.svg)
*After setup, Skydive sits in the Dock and opens over any app. It is a mode inside ChatGPT, not a separate download (Screenshot: OpenAI).*

Now the part that deserves your full attention. Skydive asks for two macOS permissions that, combined, are total: Screen Recording, so it can see everything on your display, and Accessibility, so it can click and type anywhere. The microphone is optional, and I would skip it at first. Typing works fine, and voice mode counts against your allowance even while it is only listening in the background.

![Card listing the three macOS permissions Skydive requests: Screen Recording, required so it can see your screen as live video; Accessibility, required so it can click and type, which means full desktop control; and Microphone, optional, only for voice requests](/assets/img/posts/chatgpt-skydive-permissions.svg)
*Two required, one optional. You can revoke any of them later in System Settings under Privacy and Security.*

Before you grant those, run this audit. Close or minimize anything you would not read aloud in a meeting: password managers, banking tabs, private messages, client documents under NDA. Skydive acts inside your signed-in apps, which is the whole point, and security researchers quoted by Reuters make the obvious point that anything visible on screen can in theory be acted on or exposed. There is a subtler risk too. Skydive reads content on your screen, and malicious instructions hidden in a web page or document could try to steer it, the classic prompt-injection problem now with a cursor attached.

OpenAI rebuilt its safety stack for the speed. Real-time checks can block a response or stop an action before it happens, and a probe monitors the model's internal activations for signs of misbehavior, per the launch briefing. On privacy, OpenAI says screen images, video and microphone audio are never stored or retained and are not used for training. Read the next sentence too: it may retain a transcript of what you said, a text summary of your screen, and a record of actions if safety checks flag a concern. That is a reasonable design, but "never stored" applies to the video, not to every trace of the session.

One control detail from OpenAI's help docs is worth burning into memory. Grabbing the mouse pauses Skydive, but some actions may continue, and it can take the pointer back once you stop moving. When something goes wrong, hit the on-screen Stop button. Do not wrestle the cursor. And set the action speed to Deliberate for your first sessions. Model speed and cursor speed are separate settings; slow clicks you can follow beat fast clicks you have to apologize for.

## The allowance math nobody puts in the headline

Skydive has no separate price tag, which sounds generous until you see the meter. It draws from the same ChatGPT and Codex allowance as your other agent work, both while acting and while listening. OpenAI's own estimates for spending your entire allowance on Skydive look like this.

![Bar chart of estimated Skydive hours per week if the whole plan allowance went to Skydive: Pro 100 gives 5 hours, Pro 200 gives 10 hours, Pro 500 at Default speed gives 25 hours, Pro 500 at Fastest speed gives 2.7 hours, and Business Premium gives 5 hours](/assets/img/posts/chatgpt-skydive-usage-hours.svg)
*OpenAI estimates, checked December 16, 2026. Real hours will be lower, because the same allowance feeds ChatGPT Work and Codex.*

Two traps hide in that chart. Fastest speed, a Pro 500 perk, burns the allowance roughly nine times faster than Default, collapsing 25 hours into 2.7. It is a demo mode for most people, not a daily driver. And background listening counts. Leave Skydive open and unmuted while you think, and you are spending the same budget your coding agent needs later. Skydive does warn you: brief notices appear as usage climbs, and the first time you cross 50 percent of your five-hour or weekly allowance it pauses, stops listening, and asks whether to continue. Muting when you are not speaking and closing it when you are done is the cheapest habit you can build.

## What to try first, in order

Start where a mistake costs nothing. Ask it to find a control ("where do I turn on dark mode?") and watch how well it points. Then a guided walkthrough of something you want to learn, with you clicking. Then one reversible edit, like bolding a header row, so you learn how Stop feels while Undo can save you. Work on copies of important files for the first multi-step edits, and correct it mid-task to see how it takes redirection. Save cross-app work for last, and end those requests with "draft it, do not send." Skydive pauses before sending anyway, but your own review is the real checkpoint.

Set custom instructions early, under Settings, then Integrations, then Skydive. Naming your default mail, browser and document apps saves it from guessing, and guessing is where agents get expensive. Tell it your habits once, in writing, rather than correcting the same choice every session.

Know the edges before they surprise you. Skydive cannot do pinch or zoom gestures, does not work on a locked Mac, and cannot be driven from your iPhone or a second Mac. It is a same-desk tool. If your workflow needs remote control of a machine in another room, this is not that product, whatever the launch video implies.

## My take

Skydive comes from OpenAI's acquisition of Sky, built by Ari Weinstein and Conrad Kramer, the pair behind Workflow, which Apple bought and turned into Shortcuts. That lineage shows. The product feels like an interface idea, not a model demo, and Sam Altman's comparison to the shift from keyboard and mouse to multitouch is grandiose but not baseless. Watching an agent react while you talk, and steering it like a person, is a real change from the screenshot slideshow we have put up with.

So who should turn it on? If you already pay for Pro or hold a Business Premium seat, and your Mac runs macOS 26, yes, with the audit above and Deliberate speed for week one. The guide mode alone justifies the trial for anyone who lives in complex apps. If you are on Plus, the honest answer is that Skydive currently costs you at least $100 a month, and five hours a week of supervised clicking is not yet worth that jump for most people. Wait for independent testing, wait for the price gate to move, and let the Pro crowd find the sharp edges. The slideshow era of computer use is ending. You do not have to be in the first row to benefit.

## Frequently asked questions

**What is Skydive in ChatGPT?**

Skydive is a new mode in the ChatGPT desktop app for macOS, launched on December 14, 2026. It watches a live video feed of your screen and clicks, types and navigates across your apps while you give instructions by voice or text. It runs on GPT-6.1 Terra and replaces the older screenshot-by-screenshot computer use loop.

**Who can use Skydive?**

ChatGPT Pro users outside the EEA, United Kingdom and Switzerland, and Business Premium users worldwide. Free, Go, Plus and Business Standard seats are excluded at launch. You also need a Mac on macOS 26 or later with the latest ChatGPT desktop app. Windows support is promised with no date.

**How much does Skydive cost?**

There is no separate charge, but Skydive draws from your existing ChatGPT and Codex usage allowance, including while it is only listening. OpenAI estimates a full allowance buys about 5 hours a week on Pro 100, 10 on Pro 200, 25 on Pro 500 at Default speed, 2.7 on Pro 500 at Fastest speed, and 5 on Business Premium.

**Is Skydive safe to turn on?**

It needs macOS Screen Recording and Accessibility permissions, which together mean full desktop control, so treat the first week as a supervised trial. OpenAI says screen images, video and audio are never stored, and Skydive pauses for review before actions like sending a message or permanently deleting files. Keep sensitive windows closed while it works, and use the Stop button rather than grabbing the mouse when something goes wrong.
