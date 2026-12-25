---
title: "Shellvetica Runs a Unix Shell Inside a Font"
date: 2026-12-25 08:40:21 +0700
categories: [Dev Tools]
tags:
  - shellvetica
  - fonts
  - opentype
  - unix
  - terminal
description: "Shellvetica is a Unix shell that lives entirely inside a 4.53 MB font file. No JavaScript, no app. I checked what is actually in there, and only 2.7% of it is letters."
author: priya
image:
  path: /assets/img/posts/shellvetica-pages-lead.svg
  alt: "Shellvetica answering shell commands inside Apple Pages, with Shellvetica selected in the font panel (Image: eieio.games demo)"
og_image: /assets/og/shellvetica-runs-a-unix-shell-inside-a-font.png
faq:
  - q: "Is Shellvetica a real operating system?"
    a: "No. It is a Unix-like shell simulated inside a TrueType font using OpenType shaping rules. There is no kernel and no process running on your machine. The font only changes which glyphs your editor draws, so it cannot open your real files, use the network, or run commands on your computer."
  - q: "How do you run a command in Shellvetica?"
    a: "Install the font, select Shellvetica in a text editor, and type a dollar sign followed by a command, such as $ ls. To run the next command, type a space and a backslash instead of pressing Enter. A real newline breaks the single line of text the font is rewriting, and the session state goes with it."
  - q: "Is Shellvetica a security risk?"
    a: "Not in the way the jokes suggest. There is no JavaScript, no WebAssembly, and no code execution on your machine. The filesystem is imaginary and lives inside the font's substitution rules. The one real caution is the ordinary one: download the font from the project page, not from a random re-upload."
  - q: "What does Shellvetica cost?"
    a: "Nothing. The font is free under the SIL Open Font License, the same license as Fragment Mono, the typeface its letterforms come from."
---

The strangest terminal I have seen this year is not a terminal. It is Apple Pages, with a font called [Shellvetica](https://eieio.games/shellvetica/) selected in the font panel, answering `ls -l | grep art` with a directory listing. There is no app behind it and no JavaScript on the project page. The shell is the font. My verdict: this is a joke project executed with completely serious engineering, and it quietly proves something uncomfortable about how much computation we have been shipping inside "just text" all along.

Shellvetica is the work of Nolen Royalty, who goes by eieio and previously made One Million Checkboxes. He posted it on 23 December, and by his own account in the Hacker News thread he finished it at 6 am before heading to the airport. The project page describes it, deadpan, as "a modern, portable, Unix-like operating system that runs in a font using TrueType shaping." It is not an operating system, and Royalty does not really pretend otherwise once you read past the headline. But the shell part is real enough to be unsettling.

## Your document is the computer

Here is the part that broke my mental model. A normal shell runs commands, prints output, and forgets. Shellvetica cannot do any of that, because a font never runs anything. It only tells your editor which shapes to draw. So the whole session, every command and every file you create, has to exist as one single line of text that the font keeps reinterpreting.

That constraint produces a genuinely weird consequence. Because the editor reshapes the entire line on every keystroke, the session is reactive. Scroll back up, change an earlier `echo foo > bla.txt` into `echo foooo > bla.txt`, and the `ls` and `cat` output below it updates live, as if the past had always said that. One Hacker News commenter called it "a functional, reactive data model that pretends to be a shell," and I think that is exactly right. It is a spreadsheet wearing a terminal costume, except the cells are commands and the formula bar is your whole document.

It also explains the one rule the project page repeats like a warning label: do not press Enter. A real newline splits the text into a new shaping run, and the state machine loses the string it was rewriting. Instead you type a space and a backslash where Enter would go. The extra rows of "terminal output" you see are not lines at all. They are glyphs positioned below the baseline using the same OpenType machinery fonts use to place accents over letters, stacked to look like a scrolling session.

![Shellvetica in Apple Pages answering ls -l piped to grep with a directory listing](/assets/img/posts/shellvetica-ls-grep.svg)
*The demo running in Apple Pages. The listing under the command is drawn by the font, not printed by a program. (Image: eieio.games demo)*

## How a font computes anything

Fonts have been quietly programmable for decades. OpenType shaping is the system that turns typed characters into the right glyphs: ligatures, contextual alternates, the correct form of a letter depending on its neighbours. Rules like "when f is followed by i, draw the combined ﬁ glyph" live in a table called GSUB, and the text engine in your browser or editor, HarfBuzz in Chrome and Firefox, CoreText on Apple platforms, applies those rules every time it draws a line.

Shellvetica takes that mechanism and pushes it until it becomes a computer. Royalty explained it in the thread himself: he would not call it scripting, it is "more of a finite state machine," using roughly 45,000 invisible glyphs to store state across up to 20 passes of "given text like this, replace it with that." Chrome supports about 16,000 replacement rules, and he is using about 14,000 of them. There is an experimental HarfBuzz feature that would let a font carry WebAssembly, and he explicitly skipped it because, in his words, that is "clearly cheating." I respect the line. The whole point is that no code runs. The rules just rewrite shapes until the shapes spell out a shell session.

I downloaded the font to see how lopsided this gets, and the numbers are wonderful. Shellvetica.ttf is 4,530,956 bytes, about 4.53 MB. The GSUB substitution table, the shell itself, is 3.44 MB of that, 76% of the file. The GPOS positioning table that fakes the extra lines is another 6%. The actual letter shapes, the part a font is supposedly for, come to 121,978 bytes. That is 2.7% of the file. The font declares 44,467 glyphs, and nearly all of them are invisible state registers rather than anything you will ever see. The visible letters come from Wei Huang's Fragment Mono, which is why the name works: a shell, in Helvetica's coding cousin.

![Bar chart of the Shellvetica font file by table: substitution rules 76 percent, glyph names 9.2 percent, positioning 6 percent, letter shapes 2.7 percent](/assets/img/posts/shellvetica-anatomy.svg)
*What is inside Shellvetica.ttf, measured from the download. The letters are a rounding error.*

## What it can actually do

More than it has any right to. The project page promises basic data processing with `cut` and `grep`, text editing with `ed` (billed, correctly, as "the standard Unix text editor"), and Unix file and directory permissions. The `help` command lists the full set, and `man shellvetica` documents the syntax: pipes, redirection including stderr, exit codes, wildcards, variables, command substitution, arithmetic, and brace expansion. There are folders, sample data files to practise on, and a package manager called courier, because of course there is. Typing `vi` opens `ed`, which is the correct opinion about editors expressed as a feature.

![Shellvetica piping a CSV file through sort and head, then reporting a command not found error](/assets/img/posts/shellvetica-finances-pipe.svg)
*Pipes work, errors work, and the error message is styled like a real shell's. (Image: eieio.games demo)*

The limits are just as instructive. Sessions longer than about 20 lines can run out of memory in your editor, and the official remedy is to delete some commands, which is garbage collection as an editing decision. Safari may struggle with the browser demo. Some features may not work on Windows, which the page files under "non-Unix host operating systems" with a straight face. And the filesystem is imaginary: files you create exist only as far as the substitution rules remember them, inside that one line of text. Close the document and your home directory evaporates.

## Try it in two minutes

The browser demo on the project page is the fastest route. Open it in Chrome or Firefox, click into the text box, and type `$ ls`, then a space, a backslash, and `$ cat` on one of the files it lists. Run `help` early, because the command list is where the ambition shows. If you want the full absurdity, download the font, install it, open a word processor, and select Shellvetica. Watching Pages answer shell commands does something to your sense of what a document is. The font is free under the SIL Open Font License.

One caution, and it is the boring kind. This is not a security hole, whatever the "local font code execution" jokes say. Nothing executes, nothing touches your real files, and copying the text out of a session just gives you the commands you typed, not the output the font drew. But a font is still a file you install system-wide, so get it from the project page rather than a re-upload somewhere.

I keep coming back to the reactive part. Every terminal I use treats history as fixed and output as disposable. Shellvetica inverts both: the commands are the only real thing, output is recomputed from scratch on every keystroke, and editing the past rewrites the present. That is not how shells work. It is, however, exactly how the text engine underneath every app you own already works, redrawing your words through thousands of rules you never see. Royalty just made the rules spell `ls`. The font on your machine was always a small computer. This one admits it.

## Frequently asked questions

**Is Shellvetica a real operating system?**

No. It is a Unix-like shell simulated inside a TrueType font using OpenType shaping rules. There is no kernel and no process running on your machine. The font only changes which glyphs your editor draws, so it cannot open your real files, use the network, or run commands on your computer.

**How do you run a command in Shellvetica?**

Install the font, select Shellvetica in a text editor, and type a dollar sign followed by a command, such as $ ls. To run the next command, type a space and a backslash instead of pressing Enter. A real newline breaks the single line of text the font is rewriting, and the session state goes with it.

**Is Shellvetica a security risk?**

Not in the way the jokes suggest. There is no JavaScript, no WebAssembly, and no code execution on your machine. The filesystem is imaginary and lives inside the font's substitution rules. The one real caution is the ordinary one: download the font from the project page, not from a random re-upload.

**What does Shellvetica cost?**

Nothing. The font is free under the SIL Open Font License, the same license as Fragment Mono, the typeface its letterforms come from.
