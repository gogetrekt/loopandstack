---
title: "Git Is Switching to SHA-256"
date: 2026-12-05 13:10:00 +0700
categories: [Dev Tools]
tags: [git, github, sha-256, sha-1, git-3.0]
description: "GitHub now lets new repositories use SHA-256 instead of SHA-1. The choice is permanent, Git 3.0 makes it the default, and your tooling needs a check first."
author: priya
image:
  path: https://res.cloudinary.com/highereducation/images/f_auto%2Cq_auto/v1664382119/ComputerScience.org/Person-coding-laptop-computer-desktop-desk-office/Person-coding-laptop-computer-desktop-desk-office.jpg?_i=AA
  alt: "Two developers working at desks with code on their monitors (Photo: ComputerScience.org)"
og_image: /assets/og/git-is-switching-to-sha-256.png
faq:
  - q: "Can I convert an existing repository to SHA-256?"
    a: "No. Git has no command that converts a repository in place, and GitHub will not change the algorithm of a repository after you create it. The only route is git fast-export and git fast-import into a fresh SHA-256 repository, which rewrites every commit ID in the history."
  - q: "Will my old SHA-1 repositories stop working?"
    a: "No. Git has no plan to deprecate the SHA-1 object format, and GitHub says existing repositories continue to use SHA-1. The change only affects new repositories, and only when Git 3.0 flips the default."
  - q: "What version of Git do I need for SHA-256 repositories?"
    a: "Git 2.30 or later, which shipped in December 2020. Anything older cannot read a SHA-256 repository at all, so check the Git version on your machines and in CI before you create one."
  - q: "When does SHA-256 become the default?"
    a: "With Git 3.0, which the maintainers have targeted for spring 2027. Until then SHA-1 stays the default for new repositories, and you have to ask for SHA-256 explicitly."
---

On December 3, GitHub opened a [public preview for SHA-256 repositories](https://blog.github.com/changelog/2026-12-03-sha-256-git-repositories-are-now-in-public-preview/). New repositories on github.com can now identify every commit, tree, and blob with SHA-256 instead of SHA-1. It sounds like a small checkbox in the create-repo form, and it is, but it is also the moment a transition Git has been planning for years finally reaches the place where most of us actually keep our code.

My call up front: try it on a scratch repository this weekend, and move nothing real yet. The interesting part is not the checkbox. It is the deadline attached to it. Git 3.0, targeted for spring 2027, makes SHA-256 the default for new repositories, and the choice, once made for a repository, is permanent. This preview is a rehearsal window, and the smart move is to spend it finding out where your tooling breaks, not switching your projects over.

## SHA-1 has been living on borrowed time

Every commit ID you have ever copied is a SHA-1 hash: a 160-bit fingerprint of the commit's contents. That design is from 2005, when SHA-1 was still considered solid. It is not anymore.

The break came in 2017, when researchers at Google and CWI Amsterdam announced [the first practical SHA-1 collision](https://security.googleblog.com/2017/02/announcing-first-sha1-collision.html): two different PDF files with the same SHA-1 hash. A follow-up attack in 2020, called Shambles, made chosen-prefix collisions cheaper still. NIST had already deprecated SHA-1 back in 2011, and Git's own list of breaking changes for 3.0 cites four published attacks against it.

Nobody is quietly rewriting your repository history with this today. Git has extra defenses, and aiming a collision at a real repo is still expensive and fiddly. But the direction has been obvious for a decade, and Git has had the answer ready since version 2.30, released in December 2020: repositories that use SHA-256 instead. The reason almost nobody used them is simple. The biggest code host on the planet did not support them. Now it does.

## What changes: 24 extra characters

The visible difference is the length of a commit ID. SHA-1 gives you 40 hexadecimal characters. SHA-256 gives you 64. That is the whole user-facing change, and it is bigger than it looks, because twenty years of tooling has quietly assumed the first number.

![A real SHA-1 commit hash with 40 characters next to a real SHA-256 commit hash with 64 characters](/assets/img/posts/git-sha256-hash-length.svg){: width="350" }
*The SHA-1 hash is a real commit from a local repository; the SHA-256 hash is from a test repository created for this article.*

Everything else works the way you expect. When you clone a repository, Git picks up the algorithm automatically, so you never have to check first. GitHub's API can tell you which algorithm a repository uses if you need to know. You need Git 2.30 or later on your machine, and anything older cannot open a SHA-256 repository at all, which is worth checking on that one build server everyone forgot about.

## The one-way door

Here is the part I want you to actually remember. When you create a repository on GitHub, you pick SHA-1 or SHA-256 in the web interface or through the API, and that is the last time anyone gets a say. You cannot change a repository's hash algorithm after you create it. Existing repositories stay on SHA-1, with no forced migration and no timeline for one.

It goes further than that. A SHA-1 repository and a SHA-256 repository cannot push to or fetch from each other. They are different formats that happen to share a command line. And Git has no command to convert a repository in place. The only way to move an existing history into SHA-256 is to export it and import it into a fresh repository, which rewrites every single commit ID. Every link, every reference in a chat message, every signed commit, all of it points at IDs that no longer exist.

That permanence is why I am not telling you to switch. A preview feature with a one-way door is a feature you test on something disposable, and GitHub knows it: the announcement asks you to create a test repository and report issues, not to migrate your company.

## Try it in five minutes

Locally, this has worked for years. One flag at creation time:

```bash
git init -b main --object-format=sha256 demo
git rev-parse --show-object-format
```

I ran that on Git 2.43.0, and this is the real output:

![Terminal output showing a SHA-256 repository being created, with the object format confirmed as sha256 and a 64-character commit ID](/assets/img/posts/git-sha256-terminal.svg){: width="350" }
*Real output from Git 2.43.0: a SHA-256 repository, confirmed, with a 64-character commit ID.*

If you want SHA-256 to be your default for every new local repository before Git 3.0 does it for you, set `git config --global init.defaultObjectFormat sha256`, or use `GIT_DEFAULT_HASH=sha256` for a single shell. Then make a commit, push it to a new SHA-256 repository on GitHub, and watch what happens. The interesting part is what your own setup does next: your hooks, your CI, your deploy scripts. That is the test.

## What breaks is not Git

Git itself handles this fine. The weak point is everything around Git that assumed a commit hash is exactly 40 hexadecimal characters. Regexes like `[0-9a-f]{40}` in scripts. Database columns sized `CHAR(40)`. Tools that parse commit IDs out of API responses and webhooks and slice them to a fixed length. GitHub's own checklist says exactly this: update your tooling to handle both lengths.

The ecosystem is closer to ready than it was a year ago. GitLab has supported SHA-256 repositories since 2024, and Forgejo does too. libgit2, the library behind a large share of Git tooling, switched SHA-256 support on by default in August. The gap that remains is JGit, the Java implementation behind Gerrit and Eclipse's Git support, which still has no SHA-256 support according to the notes from the Git Contributors' Summit in September. If your workflow touches Gerrit, that is your blocker, and it is not a small one.

GitHub was the last big holdout, which is why Git 3.0 kept waiting. Now the holdout has moved, and the remaining gaps have a deadline to close against.

## The Git 3.0 clock

The current plan, [discussed at the Git Contributors' Summit](https://lwn.net/Articles/1094840/bigpage), is Git 2.56 in September 2026, then a jump to 2.98 in December, then 2.99 and 3.0 together in spring 2027. Three defaults flip at once: SHA-256 for new repositories, the reftable format for storing references, and `main` as the default branch name.

Your existing repositories are untouched. The change only bites new repositories, and only if you never touch the setting, which is exactly why procrastination works right up until the day you create a repo and the default has changed under you.

## My call

For a new side project or a throwaway repo, pick SHA-256 now. It is the future default, it costs you nothing to learn on something disposable, and you will find out fast where your own tooling creaks. For anything with CI, hooks, or another human depending on it, wait for general availability, and spend the waiting time on one piece of homework: search your scripts and hooks for anything that assumes a hash is 40 characters long. That grep is the whole job. The hash algorithm is the least interesting part of this story. The interesting part is how much of your workflow secretly hard-coded a number from 2005.

## Frequently asked questions

**Can I convert an existing repository to SHA-256?**
No. Git has no command that converts a repository in place, and GitHub will not change the algorithm of a repository after you create it. The only route is git fast-export and git fast-import into a fresh SHA-256 repository, which rewrites every commit ID in the history.

**Will my old SHA-1 repositories stop working?**
No. Git has no plan to deprecate the SHA-1 object format, and GitHub says existing repositories continue to use SHA-1. The change only affects new repositories, and only when Git 3.0 flips the default.

**What version of Git do I need for SHA-256 repositories?**
Git 2.30 or later, which shipped in December 2020. Anything older cannot read a SHA-256 repository at all, so check the Git version on your machines and in CI before you create one.

**When does SHA-256 become the default?**
With Git 3.0, which the maintainers have targeted for spring 2027. Until then SHA-1 stays the default for new repositories, and you have to ask for SHA-256 explicitly.
