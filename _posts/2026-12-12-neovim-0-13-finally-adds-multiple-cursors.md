---
title: "Neovim 0.13 Finally Adds Multiple Cursors"
date: 2026-12-12 13:48:00 +0700
categories: [Dev Tools]
tags: [neovim, text-editor, multicursor, ssh, lua, vim-pack]
description: "Neovim 0.13 ships native multiple cursors, :detach! sessions that survive dropped SSH, vim.async, and dir.lua replacing netrw. Here is what to try first."
author: priya
image:
  path: /assets/img/posts/neovim-0-13-lead.svg
  alt: "Neovim 0.13 :connect menu listing local and SSH sessions (Screenshot: Neovim project)"
og_image: /assets/og/neovim-0-13-finally-adds-multiple-cursors.png
faq:
  - q: "How do I use multiple cursors in Neovim 0.13?"
    a: "Press Q or Ctrl-click to place cursors, then edit in normal, visual, or insert mode and the action applies at every cursor. zq places cursors at all targets of a motion, CTRL-L clears them, and gQ restores the last set."
  - q: "What happened to Q replaying my last macro?"
    a: "In 0.13, Q adds a multicursor instead of replaying the last recorded register. The release notes include a short Lua mapping that restores the old behavior if your workflow depends on it."
  - q: "How does :detach! work over SSH?"
    a: "Run :detach! to mark your UI as detachable. If the terminal closes or the SSH connection drops, Neovim keeps running with your buffers intact, and :connect reattaches you to the same session, much like tmux."
  - q: "What replaced netrw in Neovim 0.13?"
    a: "A small Lua directory browser called dir.lua. Opening a directory with nvim . or :edit path/to/dir/ shows the listing in a buffer with filetype=directory, and plugins can hook the DirReadPost event to sort or filter it."
---

Neovim 0.13 is out, and yes, the headline is real: multiple cursors are finally built in, no plugin required. Press `Q`, drop a few cursors, and your edits land in every spot at once. Vim users have wanted this in core for years, and I will admit I checked the announcement twice before believing it.

But here is my actual take after reading the full release notes: multicursor is the feature you will demo to coworkers, while `:detach!` is the one that changes how you work. Neovim 0.13 quietly turns the editor from a process you lose when your SSH connection drops into a session you reconnect to. Maintainer Justin M. Keyes calls it the first release that feels like a finished product against the project's original 2014 plans, with roughly twice the changes of 0.12 in half the calendar time. For once, the marketing line undersells it.

## Multiple cursors, done the Neovim way

The keys are simple enough to learn in a minute:

| Key | What it does |
| --- | --- |
| `Q` or Ctrl-click | Place or toggle a cursor |
| `zq` | Place cursors at every target of a motion |
| `]C` | Jump between cursors |
| `q=` | Toggle follow mode |
| `CTRL-L` | Clear all cursors |
| `gQ` | Restore the last cursor set |

What makes this more than a copy of the VS Code feature is how it is built. Every user action in 0.13 emits a structured CmdAtom event, so your edit cascades to each cursor as a semantic step rather than a replayed stream of bytes, which is how macros and most multicursor plugins have always worked. The project describes cursors as "super marks," and that framing is accurate: each cursor is just an extmark in the `nvim.multicursor` namespace, which means plugins can add or remove cursors through the API instead of fighting over your key mappings. People are already posting their own multicursor extensions built on it.

![Now add more cursors meme from the Neovim 0.13 announcement](/assets/img/posts/neovim-0-13-multicursor-meme.svg){: width="350" }
*The official announcement's own summary of the feature (Image: Neovim project)*

There is one casualty, and it will bite exactly the people who read release notes. `Q` used to replay your last recorded macro. Now it adds a cursor. If that replay is burned into your muscle memory, the 0.13 notes ship a short Lua snippet to restore it:

```lua
vim.keymap.set('n', 'Q', function()
  local reg = vim.fn.reg_recorded()
  return reg == '' and '' or ('@' .. reg)
end, { expr = true })
```

I would give the new binding a week before remapping it away. Follow mode alone, where edits mirror at every cursor and toggles with `q=`, is the kind of thing that feels like a gimmick until the first time you rename a variable in nine places without a search-and-replace incantation.

## :connect and :detach! are the real upgrade

`:connect` arrived in 0.12, but 0.13 is where it becomes ergonomic. Run it with no arguments and you get a menu of known Neovim servers and remote SSH hosts, the screenshot at the top of this article. It also accepts `ssh://` URIs directly, so `:connect ssh://yourserver` attaches you to a Neovim running over there. The default statusline now shows the hostname in SSH sessions, a small touch that prevents the classic "wait, which machine am I editing on" mistake.

The companion command is `:detach!`. Run it once and your UI is marked detachable: close the terminal, lose the network, let your laptop sleep on a train, and Neovim keeps running on the remote host with buffers and undo history intact. Later, `:connect` drops you back in. That is tmux behavior without tmux, and for anyone who edits on a dev server it removes a whole category of lost-work anxiety. If you are setting up remote editing anyway, it is worth pairing with [post-quantum protection for your Git and SSH traffic](/posts/give-git-and-ssh-post-quantum-protection-today/) while you are in the config.

Two details worth knowing before you rely on it. The old `:connect!` bang variant was removed, so scripts using it need updating. And remote clients now reject server-to-client API calls by default, accepting only UI events, which limits what an untrusted server can do to your terminal. That is the right default for a feature that encourages connecting to more machines. `:restart` also grew up: it now saves and restores your session, window layout and buffers included, with `:restart!` keeping the old no-restore behavior and `ZR` as the short form. Upgrading Neovim mid-session stops being a small act of bravery.

## vim.async, dir.lua, and the plugin plumbing

For plugin authors, `vim.async` might matter more than either headline. It brings coroutine-based structured concurrency to Lua: tasks are started, awaited, and cancelled inside a defined scope instead of running loose. Functions are not "flavored" the way JavaScript async functions are, so any function can await inside a task context, and cancellation is built in with no AbortController-style plumbing. It works with `vim.system()` and `vim.net.request()`, and cancelling a task that is waiting on an external process stops that process too. If you have ever written nested callbacks for job control in a plugin, you already know why a standard answer in core is overdue.

Then there is the change old-timers will feel in their fingers: netrw is gone, replaced by a tiny Lua script the project calls dir.lua. Open a directory with `nvim .` or `:edit path/to/dir/` and the listing appears in a normal buffer with `filetype=directory`. A `DirReadPost` event fires after each listing renders, so plugins can sort or decorate it, and the built-in zip archive browser is itself a dir.lua extension, which tells you how much more flexible the new foundation is. The legacy zip plugin is still one `:packadd old-zip` away if you need it.

![The dir.lua directory browser in Neovim 0.13 with file icons](/assets/img/posts/neovim-0-13-dir-lua.svg){: width="350" }
*dir.lua listing a directory, icons and all (Screenshot: Neovim project)*

The built-in `vim.pack` plugin manager also gets more serious. It now supports the packspec format, so plugins can declare dependencies in a `pkg.json` manifest, and there are proper `:packupdate` and `:packdel` commands plus a `'packlockfile'` option controlling where the lockfile lives. Commit that lockfile to your config repo and a second machine installs the same plugin revisions, which is the reproducibility story `vim.pack` needed to compete with lazy.nvim for people who sync configs across machines.

## Speed, WASM, and the breaking list

The performance numbers in the release notes are the project's own measurements, with no test hardware specified, so treat them as directional. Still, they are not shy: `:sort` up to 10x faster on large buffers, `:global` up to 20x, a 100 MB single-line file opening in 90 ms instead of 530 ms, and Tree-sitter highlighting on files with many embedded languages improving 50 to 100 percent. The `'autoread'` option now uses filesystem watchers, so external changes show up immediately instead of waiting for a focus change or `:checktime`. Anyone running an AI agent that edits files alongside them will feel that one daily.

There is also an experimental WebAssembly build, a Google Summer of Code 2026 project, that runs Neovim in a browser via `zig build -Dtarget=wasm32-emscripten`. The project labels it very experimental and lists WASM again as a 0.14 topic, so file it under "fun to try on a Friday," not "new workflow."

Budget an hour for the upgrade, not an evening, but do read the breaking list first. Beyond the `Q` change: Ex mode is now built on the redesigned command-line window, `nvim -ll` was dropped in favor of `-l`, the `BufModifiedSet` event is gone, and `stdpath("log")` moved under the state directory. Several statusline, diagnostics, and LSP defaults shifted too. My routine for a release this size is simple: back up the config, upgrade, run `:checkhealth`, then skim `:help news-0.13` with the editor open. If your distro package has not caught up yet, the project publishes its own builds on GitHub.

We have covered plenty of editors bolting on features this year. Neovim 0.13 is the opposite move: a small set of deep changes, multicursor and detachable sessions and structured async, that make the existing model feel complete. That is rarer, and it is why this release deserves your weekend config time.

## Frequently asked questions

**How do I use multiple cursors in Neovim 0.13?**

Press Q or Ctrl-click to place cursors, then edit in normal, visual, or insert mode and the action applies at every cursor. zq places cursors at all targets of a motion, CTRL-L clears them, and gQ restores the last set.

**What happened to Q replaying my last macro?**

In 0.13, Q adds a multicursor instead of replaying the last recorded register. The release notes include a short Lua mapping that restores the old behavior if your workflow depends on it.

**How does :detach! work over SSH?**

Run :detach! to mark your UI as detachable. If the terminal closes or the SSH connection drops, Neovim keeps running with your buffers intact, and :connect reattaches you to the same session, much like tmux.

**What replaced netrw in Neovim 0.13?**

A small Lua directory browser called dir.lua. Opening a directory with nvim . or :edit path/to/dir/ shows the listing in a buffer with filetype=directory, and plugins can hook the DirReadPost event to sort or filter it.
