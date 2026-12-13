---
title: "GPT-6.3 Astra Can Finally Watch Video"
date: 2026-12-13 09:36:00 +0700
categories: [AI Tools]
tags: [openai, gpt-6-3-astra, chatgpt, video-understanding, codex, github-copilot]
description: "GPT-6.3 Astra hears sound and watches motion directly, and answers questions about hour-long video for about 20x less. Here is where it works, and where it does not."
author: daniel
image:
  path: /assets/img/posts/gpt-6-3-astra-video-lead-v2.svg
  alt: "A tennis rally on Wimbledon's Centre Court seen from high behind the baseline, the kind of single-camera footage GPT-6.3 Astra analyzed in OpenAI's demo (Photo: Wikimedia Commons)"
og_image: /assets/og/gpt-6-3-astra-can-finally-watch-video.png
faq:
  - q: "Can ChatGPT watch a video I upload?"
    a: "Yes, with GPT-6.3 Astra in ChatGPT Work or Codex on a Plus, Pro, Business, or Enterprise plan. Attach an MP4 or WebM file of up to 512 MB and ask about it. It does not work in regular Chat, Temporary Chat, or Lockdown Mode, and access can differ between Work and Codex on the same account."
  - q: "How is GPT-6.3 Astra different from older models with video?"
    a: "Older OpenAI models worked from transcripts and extracted still frames. GPT-6.3 Astra processes sound directly as tokens and encodes video frames together, and it can revisit a few seconds of a long recording at a higher frame rate. That selective attention is why OpenAI's LVBench cost per answer fell from $5.11 to $0.26 while accuracy rose slightly."
  - q: "How much does video analysis cost in the API?"
    a: "There is no per-read fee. You pay standard token rates, $8 per million input tokens and $40 per million output, for the frames and audio the model actually processes. Audio bills at 1,200 input tokens per minute, so a 20-minute recording costs about 19 cents in input before the answer."
  - q: "Can I trust the timestamps GPT-6.3 Astra gives me?"
    a: "Treat them as claims to check, not facts. OpenAI warns that Video Understanding may inspect only parts of a recording and can miss brief events, fast motion, or small text, and that timestamps, transcriptions, and speaker labels may be inaccurate. Replay the original around any timestamp you plan to cite."
---

GPT-6.3 Astra can finally watch video, and I mean watch, not skim a transcript while squinting at screenshots. OpenAI's new flagship, released December 11, takes sound in directly as tokens and reads motion across frames, so it can tell you what interrupted a speaker or where a tennis ball bounced. My verdict up front: the feature is real, but the interesting part is not that it watches. It is that it chooses where to look, and that choice makes questioning an hour of footage about twenty times cheaper.

There are gates. Video analysis lives in ChatGPT Work and Codex on paid plans, not in regular Chat, and OpenAI is blunt that the model may only inspect parts of your recording. This is a tool for interrogating footage, not a court reporter. Used as an oracle, it will burn you.

## What "watching" actually means here

Until now, asking an OpenAI model about a recording meant doing the watching yourself: transcribe the audio with one tool, pull frames out with another, hand over text and stills. Anything that only existed in motion, or in a sound, was gone before the model saw it. The model got your description of the moment, never the moment itself.

[OpenAI says](https://openai.com/index/introducing-gpt-6-3-astra/) GPT-6.3 Astra processes sound directly as tokens, so it can pick up changes in a speaker's tone and background sounds a transcript would drop. In video it follows movements too subtle to notice in still frames and matches sounds to the action on screen. Two design choices do the heavy lifting. It encodes frames together instead of processing each one alone, which uses fewer tokens. And it can revisit a few seconds of an hour-long video at a higher frame rate, or listen again to a short exchange it half-heard.

The demo OpenAI chose tells you what this is for. They gave Astra an AI-generated tennis rally filmed from one camera behind the server, the view in the photo above. Listening for each racket hit and tracking the players and the ball, the model rebuilt the ball's path in three dimensions, including how high it cleared the net and where it bounced. A transcript of that clip says nothing. The information lives in motion plus sound, which is exactly the gap this model closes.

## The number that matters is not accuracy

On LVBench, a benchmark that asks questions about hour-long videos, OpenAI reports GPT-6.3 Astra at 90.6% accuracy, up from 89.5% for GPT-6.2 Astra. That 1.1-point gain is fine and forgettable. The cost figure next to it is not: an estimated $0.26 per answer, down from $5.11. Same answer, roughly twenty times cheaper, because the model stops paying to look at the boring parts.

![LVBench chart comparing GPT-6.3 Astra and GPT-6.2 Astra on accuracy and cost per answer](/assets/img/posts/gpt-6-3-astra-lvbench-chart.svg){: width="350" }
*Accuracy barely moved. Cost collapsed. (Chart: loop and stack, from OpenAI figures reported at launch)*

Be straight about the sourcing, though. The LVBench figures come from OpenAI's launch materials as reported on December 11 and 12. No independent evaluator has reproduced them, and OpenAI has not published which reasoning setting produced the 26-cent figure. Treat $0.26 as an estimate on OpenAI's chosen test, not a price list. The direction still makes mechanical sense: selective reading plus frame compression should cost far less than processing an hour frame by frame, and the API charges only for what the model reads.

The rest of the scorecard is strong but familiar. On Terminal-Bench 4.1, OpenAI lists Astra at 67.3% for $4.40 per task, ahead of Claude Fable 5.2 at 65.8% and $49.98; on the Artificial Analysis Intelligence Index, Fable still edges it, 64.8 to 64.0, at more than four times the cost. As with [our Kimi K3.1 Pro piece](/posts/kimi-k3-1-pro-matches-claude-in-cyber-tests/) earlier this week, the frontier is now a cost curve argument as much as a capability one.

## How you actually use it in ChatGPT

Video Understanding is built into GPT-6.3 Astra in ChatGPT Work and Codex for Plus, Pro, Business, and Enterprise users, per [OpenAI's help article](https://help.openai.com/en/articles/20001708-analyze-uploaded-videos-with-video-understanding). The fine print will trip people up: the model is rolling out to Edu accounts too, but the video help page does not list Edu, access can differ between Work and Codex on the same account, and the feature is unavailable in Temporary Chat, in Lockdown Mode, and for Enterprise Key Management encrypted files.

The workflow is three steps:

1. Open Work or Codex, select GPT-6.3 Astra, and attach an MP4 or WebM video of up to 512 MB. iPhone MOV files need converting first.
2. Ask a specific question. OpenAI's own examples are the right shape: "Summarize what happens and include timestamps for the key moments," "What changes on screen between 00:10 and 00:20," "What is said from 00:30 to 00:45, and what is visible at the same time?"
3. Check important details against the original recording. If the answer misses something, ask about a shorter time range.

That third step is not boilerplate. OpenAI warns the model may inspect only parts of a recording, can miss brief events, fast motion, or small text, and that timestamps and speaker labels may be inaccurate. It can even cite a timestamp for audio it never received. The model samples your footage, so its answer is a set of claims about moments it chose to inspect. A timestamp you have not checked is a rumor with a colon in it.

Where does this earn its keep? Screen recordings first: record a bug, ask what changed just before the error appeared, and get a timestamped account instead of scrubbing the timeline yourself. Meetings second. Not "transcribe this," but "when did the customer first push back, and what was on the shared screen at that moment?" Anywhere the meaning sits in the alignment of sound and motion, this beats a transcript plus thumbnails. Where it does not help: full transcripts (OpenAI still points you to its transcription tool) and anything where a missed half-second changes the conclusion.

## Developers get the receipts

Through the Responses API, video runs through a native `video_read` tool. Upload the file through the Files API with `purpose` set to `user_data`, reference it in the request, and the model decides which segments to inspect. The response includes every `video_read_call` it issued: which seconds, at what frame rate, and whether it wanted the audio. That audit trail is the difference between an answer and evidence. If the model nails a timestamp, you can see whether it read that moment or guessed.

![Diagram showing how video_read reads a short segment of an hour-long recording at two frames per second](/assets/img/posts/gpt-6-3-astra-video-read-diagram.svg){: width="350" }
*Find the moment by listening, then spend tokens only there. (Diagram: loop and stack, numbers from OpenAI's video guide)*

OpenAI's [video guide](https://developers.openai.com/api/docs/guides/tools-video-understanding) gives a concrete example: the presenter mentions a price change at 12:30, so the model inspects 12:29 to 12:31 at two frames per second. That is four 768x432 frames, about 1,616 image tokens, plus 40 tokens for two seconds of audio. There is no fee per read, but a segment read twice is billed twice. If footage cannot leave your network, a client-read mode lets your app return the frames and audio the model asks for, keeping the original file on your side.

Audio alone follows the same pattern. Send an `input_audio` item and ask about the recording directly; OpenAI's example asks what interrupted the speaker, and the answer is a doorbell at 0:04 followed by a pause. Billing counts 1,200 input tokens per minute, just under a cent a minute, about 19 cents for a 20-minute recording before output. The limits matter: each recording can run up to 20 minutes, uploads cap at 100 MiB, inline audio at 50 MiB, and one request holds at most 64 MiB of decoded audio counting earlier turns. For an hour-long call, split it into four 15-minute clips, ask for timestamps relative to each clip, and add the offsets yourself.

Pricing is unchanged from GPT-6.2 Astra: $8 per million input tokens, $0.40 cached, $40 output, with a 1,050,000-token context window. One catch: above 272,000 input tokens, long-context rates apply to the whole request at $16 input and $60 output. Selective reading helps you stay under that line. Plus, Pro, and Business users also get three times the Astra usage they had with 6.2, and OpenAI says API serving speeds rose 25%.

## It landed in Copilot the same day

GitHub made GPT-6.3 Astra generally available in Copilot on December 11 for Pro+, Max, Business, and Enterprise users, rolling out gradually across VS Code, Visual Studio, Copilot CLI, the coding agent, github.com, GitHub Mobile, JetBrains IDEs, Xcode, and Eclipse. Copilot Free and the $10 Pro plan are not on the list. It bills at provider list pricing, and on Business and Enterprise seats new models are enabled by default unless an admin has turned that default off. [GitHub's changelog](https://blog.github.com/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot/) says Astra matched or beat GPT-6.2 Astra on terminal tasks while using significantly fewer tokens and steps, and caught nearly twice as many real issues in code review as GPT-6.1 Sol. That second claim uses an older, cheaper baseline, and GitHub publishes no absolute numbers, so file it under promising vendor testing rather than proof. The token-efficiency claim is the one I would watch: under per-token billing, fewer steps is a direct discount.

Astra is also, per OpenAI, its best model yet at creating and editing video, following storyboards more closely and making precise scene changes. I am more skeptical of generated-video claims than of analysis claims, since a demo reel is cherry-picked by definition. But the pairing is logical: a model that can watch a rough cut can be handed notes on its own output.

![A coastal scene with a glass bathhouse and a castle-like hotel, from a video created with GPT-6.3 Astra](/assets/img/posts/gpt-6-3-astra-video-scene.svg){: width="350" }
*A frame from Astra's creative work: it now edits scenes as well as watching them. (Image: OpenAI)*

## Should you try it now?

If you pay for Plus or above, yes, and start with a recording whose answer you already know. Ask for timestamps on a clip you have watched, check them, and learn how much to trust the next answer. Ten minutes of that teaches you more than any benchmark table, mine included. On the Free plan, or in regular Chat rather than Work, nothing changes today, and the staged rollout means eligible accounts may see it in Codex before Work, or not yet at all.

My honest take: "AI can watch video" demos have been oversold before, usually because frame extraction quietly did the watching and the model did the describing. This is the first OpenAI release where the watching itself is native, selective, and cheap enough to point at an hour of footage without wincing. The accuracy gain is modest and the cost claim is OpenAI's own, so keep your skepticism. But the workflow change is real. We spent years converting recordings into text because models could not handle anything else. Now the recording is the input, and the transcript is just one of the things you can ask for.

## Frequently asked questions

**Can ChatGPT watch a video I upload?**

Yes, with GPT-6.3 Astra in ChatGPT Work or Codex on a Plus, Pro, Business, or Enterprise plan. Attach an MP4 or WebM file of up to 512 MB and ask about it. It does not work in regular Chat, Temporary Chat, or Lockdown Mode, and access can differ between Work and Codex on the same account.

**How is GPT-6.3 Astra different from older models with video?**

Older OpenAI models worked from transcripts and extracted still frames. GPT-6.3 Astra processes sound directly as tokens and encodes video frames together, and it can revisit a few seconds of a long recording at a higher frame rate. That selective attention is why OpenAI's LVBench cost per answer fell from $5.11 to $0.26 while accuracy rose slightly.

**How much does video analysis cost in the API?**

There is no per-read fee. You pay standard token rates, $8 per million input tokens and $40 per million output, for the frames and audio the model actually processes. Audio bills at 1,200 input tokens per minute, so a 20-minute recording costs about 19 cents in input before the answer.

**Can I trust the timestamps GPT-6.3 Astra gives me?**

Treat them as claims to check, not facts. OpenAI warns that Video Understanding may inspect only parts of a recording and can miss brief events, fast motion, or small text, and that timestamps, transcriptions, and speaker labels may be inaccurate. Replay the original around any timestamp you plan to cite.
