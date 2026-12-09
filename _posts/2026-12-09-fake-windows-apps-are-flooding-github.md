---
title: "Fake Windows Apps Are Flooding GitHub"
date: 2026-12-09 14:00:00 +0700
categories: [Security Tools]
tags: [github, clickfix, infostealer, malware, windows, powershell, fake-repositories]
description: "Attackers created 214 GitHub accounts in 39 minutes and filled them with fake repos for ChatGPT, Zoom, and Docker. The trap is a command the page asks you to paste."
author: tomas
image:
  path: /assets/img/posts/fake-windows-apps-lead.svg
  alt: "A laptop displaying lines of code on a desk in a modern office (Photo: The Virtual IT Professional)"
og_image: /assets/og/fake-windows-apps-are-flooding-github.png
faq:
  - q: "I pasted a command from a GitHub Pages download site. What do I do now?"
    a: "Assume the PC is compromised. Disconnect it from the network, then change your passwords from a different, clean device and revoke active sessions. Run a full Microsoft Defender scan followed by an offline scan, and check for a file named cmmd.exe and for a Defender exclusion covering the whole C: drive."
  - q: "How do I tell a fake GitHub repo from a real one?"
    a: "Look for code, releases, forks, and watchers. The fake repos in this campaign had no code and no releases, just a README with one button. They piled up hundreds of stars within days while having no forks or watchers, and they sat on accounts created days earlier with no followers."
  - q: "Is GitHub itself hacked?"
    a: "No. The attackers created ordinary accounts and abused GitHub's free hosting and trust signals: repositories, stars, and GitHub Pages sites. GitHub removed 213 of the first 215 fake repos within four days and acted on the rest after the researcher reported them."
  - q: "What does the malware steal?"
    a: "BleepingComputer reports the dropped file is detected as an infostealer on VirusTotal, and the script uploads a screenshot of the victim's desktop to the attacker's server. The exact list of stolen data is unconfirmed, which is why the advice is to reset passwords and revoke sessions rather than guess what was taken."
---

If a GitHub repo for ChatGPT or Docker Desktop asks you to paste a command into PowerShell, close the tab. That is the whole article, and the rest is why you should believe it.

On November 22, someone created 214 GitHub accounts in 39 minutes. Two days later those accounts published 215 repositories, each named after a well-known Windows program. None of them contained any software. What they contained was a README with a single button, and that button led to a page that talked visitors into running a command that installed an infostealer. [BleepingComputer reported the campaign on December 7](https://www.bleepingcomputer.com/news/security/hackers-flood-github-with-fake-windows-apps-in-clickfix-attacks/), after researcher MAT Armel, who runs the site Upstar, spotted the fake repos climbing his rankings of fast-rising repositories.

My verdict up front: the repos are gone, mostly, but the trick is not. The same campaign kept coming back in waves, and a related one is still running with game cheats as the bait. The defense is one habit: never paste a command a website hands you. Get Windows software from the vendor's own site or an app store.

## Thirty-nine minutes

The timeline is what makes this campaign different from the usual fake download site, and the numbers read like a factory schedule.

On November 22, between 16:12 and 16:51 UTC, 214 accounts appeared in two bursts of 41 and 173. On November 24, between 09:39 and 12:45, those accounts published 215 repositories. Every repo was named after a popular program with "for Windows 10/11" in the title: ChatGPT, Zoom, WhatsApp Business, Adobe Premiere Pro, AutoCAD, GitHub Desktop, Docker Desktop, VMware Workstation, the Epic Games Launcher. Security products got the same treatment, which I find especially grim: Bitdefender, Avast, Kaspersky, Proton VPN, Bitwarden, and LastPass all had fake repos, so the people most careful about their security were the ones being hunted. The researcher also names Rancher Desktop, Slack Enterprise, Webroot, and Avid Media Composer.

Then the stars arrived. Sixty-two of the repos gained between 75 and 110 stars a day, in near-identical daily batches. BleepingComputer examined two of them, fake repos for ASUS Armoury Crate and OpenVPN Connect, and found more than 300 stars each with no forks and no watchers. A real project with 300 stars has forks, issues, pull requests, and people arguing in the comments. These had a README and a button.

GitHub took down 213 of the first 215 within four days. Armel reported the last two himself, and GitHub Trust and Safety confirmed the violations on December 1. Another 270 accounts were created on November 27 and 28, and 267 of their repos were still online when BleepingComputer published. A third wave followed from December 2 to 4, another 460 repos from accounts created December 1, which the researcher says GitHub removed on December 7. That is more than 900 fake repos in about two weeks, all from accounts that were days old.

![Hands typing on a laptop showing a software installation at 45 percent](/assets/img/posts/fake-windows-apps-installing.svg){: width="350" }
*The fake pages mimic exactly this moment: a normal install, nothing to be suspicious of. (Photo: AdSIS Online)*

## The page does the typing for you

The attack is called ClickFix, and the name is honest about what happens. The fake repo holds no download. Its README has one large button, labeled "Open reference page" according to the researcher, and the button opens a GitHub Pages site at `<account>.github.io`. That page claims the software is from a trusted publisher and verified by GitHub, then tells you to press Win + R and type `cmd`, or press Win + X to open PowerShell, and paste a command. The page has already copied the command to your clipboard. It tells you the latest version will download and install itself.

That is the whole trick. Your browser never downloads a file, so there is no download warning, no SmartScreen check, no antivirus scan of an installer. You run the attacker's code yourself, in a terminal you opened.

The campaign even hides from researchers. BleepingComputer found the server checks the HTTP user agent: visit with a Chrome user agent and you get a harmless script pretending to be a "Windows component check" that reports no issues found. Request the same URL with a Windows PowerShell user agent and you get the real script. Anyone who tried to verify the page in a browser saw nothing wrong, which is presumably the point.

The real script downloads a Base64-encoded executable, decodes it, saves it as `cmmd.exe`, and launches it. If it runs with administrator rights, it tries to turn off SmartScreen and adds a Microsoft Defender exclusion for the entire C: drive. It screenshots the desktop and uploads it to the attacker's server, shows a fake diagnostic scan to keep you watching something reassuring, then clears the clipboard and the PowerShell command history. The executable's file properties name it "Nexxus System Utilities", and VirusTotal flags it as an infostealer. BleepingComputer found it talks to a command-and-control server with a Russian-language panel called "Nox". VirusTotal researchers reported an infostealer called NOX Stealer in October, later rebranded as BOMBAY Stealer, but BleepingComputer says it could not confirm whether this campaign's malware is related.

![A Windows Terminal window showing a PowerShell prompt](/assets/img/posts/fake-windows-apps-terminal.svg){: width="350" }
*The paste step is the whole attack. No legitimate installer has ever needed you to do this. (Photo: BetaNews)*

## Spot it in 30 seconds

I have written the "check the name twice" advice for years, and this campaign is why it needs an update. The name was right: ChatGPT, Docker Desktop, Bitwarden, all spelled correctly, on the platform developers are trained to trust. The tells are elsewhere, and all five are visible before you click anything.

1. **The repo has no code.** Open the repo and look. The fakes had a README and nothing else: no source files, no commits of substance, no releases tab with actual files. A real project for a product as big as Zoom has thousands of files. A repo that only has a README is not a download source, it is a billboard.
2. **The only way in is a button to a github.io page.** Real projects link to their own website, their docs, their release page. The fake repos funnel you to a GitHub Pages site, because that is free hosting on a trusted domain.
3. **The page asks you to paste a command.** This is the one that should end the visit. No legitimate installer asks you to open the Run dialog or PowerShell and paste a command to finish installing. Read any command before you run it, and treat a command a website put on your clipboard as hostile until proven otherwise.
4. **The account is days old.** Click the account name. The fake accounts were created days before the repos, with no followers and no other activity. A project like Docker Desktop does not live on an account born last Tuesday.
5. **The stars do not add up.** Hundreds of stars within days, with no forks and no watchers, is a bought signal. Armel caught this campaign precisely because the stars looked wrong: near-identical daily batches, 75 to 110 a day, across dozens of repos at once. Stars are now a worthless trust signal on their own. Check forks, watchers, issues, and commit history, or skip the check entirely and go to the vendor's site.

## If you already pasted it

If you ran a command from one of these pages, assume the PC is compromised. Do not try to figure out whether you got lucky. Act as if you did not.

1. Disconnect the PC from the network so a stealer cannot keep sending data.
2. From a different, clean device, change the passwords for your email, Microsoft, Google, banking, and work accounts. Revoke active sessions and sign-ins on those accounts, since stolen browser sessions can outlive a password change. Revoke and recreate any GitHub, cloud, or API tokens that were on the PC.
3. Search the PC for a file named `cmmd.exe`. Finding one is a strong sign. Also check Defender exclusions: open Windows Security, go to Virus and threat protection, Manage settings, then Add or remove exclusions. An exclusion for the whole C: drive that you did not add matches what BleepingComputer describes. Remove it.
4. Run a full Defender scan, then an offline scan, which restarts the PC and scans from the Windows Recovery Environment. Save open files first.
5. If the PC belongs to your employer, tell your IT team now and do not wait for the scan results. They may want to isolate it.
6. If a scan finds the infection, or you cannot be sure it is clean, reinstalling Windows is the safe call. A stealer that had admin rights and a Defender exclusion is not something I would try to clean by hand.

Two more indicators if you are checking a machine for someone else: the malicious PowerShell script has SHA-256 `e4c282308db1eed510dc7bcc846b473d1398e4c29d0be968a6e97819c30cfcec`, and the dropped `cmmd.exe` is `9207b3fc61b5b838f7403c4b8248d9fc44a56781680d8546c23ecabd48a6b456`. The script hosts on `file-installer.cc`, and the researcher reports `windows-installer.pro` in other repos from the same campaign. The script clears the PowerShell history and the clipboard, so an empty history proves nothing. [Microsoft's own write-up on ClickFix](https://www.microsoft.com/en-us/security/blog/2025/08/21/think-before-you-clickfix-analyzing-the-clickfix-social-engineering-technique/) notes that commands typed into the Run dialog leave a record in the `RunMRU` registry key, which admins can check.

## Same trick, new costumes

The fake Windows apps are one costume for this trick, and it is already wearing others. On December 8, researchers at SafeDep [reported a related campaign](https://safedep.io/blog/github-clickfix-cheat-campaign) using GitHub repos that pose as game cheats, Roblox executors, cracked software, and portable AI tools. Same shape: the repos hold no software, the download link opens a fake GitHub release page on a hacked small-business website, and the page tells you to press Win + R, Ctrl + V, Enter. SafeDep flagged 171 of these repos on December 8. Of the 144 still online, 128 led to a working ClickFix page on one of 31 hacked websites. SafeDep says these look like a later phase of the same operation, and notes the backend also appears in a JFrog report on 3,501 Hugging Face Spaces and 1,559 GitHub repositories spreading a Windows infostealer.

This is the second time in a month the trusted download turned out to be the attack: I wrote about [three poisoned releases in November](/posts/when-trusted-downloads-turn-malicious/) where the official package itself was the malware. The GitHub campaign is the same story one level up. The attacker does not need to fool you about the software, only about where you are standing when you download it.

## My take

GitHub deserves some credit here, and I will give it: 213 of 215 repos gone in four days is a fast takedown, and Trust and Safety acted on the stragglers. But takedowns are not a fix for a trust model that lets a three-day-old account with a README and bought stars look exactly like Docker Desktop to anyone who is not already suspicious. GitHub could make this much harder tomorrow: a warning on repos with no code and no releases, a friction step before a brand-new account can publish a repo named after a famous product, a star velocity check that flags 100 stars a day on an empty repo. None of that stops a determined attacker. All of it would have stopped this wave from reaching anyone who was not already looking closely.

For the rest of us, the rule is simple. Software comes from the vendor's own site or an app store. GitHub is where you read code. The moment a repo asks you to paste a command into your own terminal, believe it and close the tab.

## Frequently asked questions

**I pasted a command from a GitHub Pages download site. What do I do now?**

Assume the PC is compromised. Disconnect it from the network, then change your passwords from a different, clean device and revoke active sessions. Run a full Microsoft Defender scan followed by an offline scan, and check for a file named cmmd.exe and for a Defender exclusion covering the whole C: drive.

**How do I tell a fake GitHub repo from a real one?**

Look for code, releases, forks, and watchers. The fake repos in this campaign had no code and no releases, just a README with one button. They piled up hundreds of stars within days while having no forks or watchers, and they sat on accounts created days earlier with no followers.

**Is GitHub itself hacked?**

No. The attackers created ordinary accounts and abused GitHub's free hosting and trust signals: repositories, stars, and GitHub Pages sites. GitHub removed 213 of the first 215 fake repos within four days and acted on the rest after the researcher reported them.

**What does the malware steal?**

BleepingComputer reports the dropped file is detected as an infostealer on VirusTotal, and the script uploads a screenshot of the victim's desktop to the attacker's server. The exact list of stolen data is unconfirmed, which is why the advice is to reset passwords and revoke sessions rather than guess what was taken.
