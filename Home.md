# Clayo

Every Claude Code and Codex session in one Windows window, plus an island that tells you which one needs you.

[![Clayo](images/poster.jpg)](images/poster.jpg)

Clayo is a Windows desktop app (WPF, .NET 10). Your sessions are listed on the left, grouped by folder, with branches nested under the session they came from. On the right is a real terminal: the Claude Code or Codex TUI itself, running under ConPTY and drawn by xterm.js in WebView2. A small island at the top of the screen tells you when a session needs you, has finished, or when you are near a usage limit.

![The Clayo window: sessions on the left, a branched session in the terminal on the right](images/hero.png)

## Who it's for

You run several coding agent sessions at once on Windows, in several folders, and you lose track of which one is waiting on you. Clayo keeps them in one window and keeps them running when you close it.

## What you get

See [[Features]] for every feature with a short demo.

- **The real Claude Code and Codex.** Slash commands, plan mode and permission prompts included, each session tagged **CC** or **CX**. See [[Sessions and Branching]].
- **Sessions by folder, branches as a tree.** "Branch from here" copies a conversation into a new session and shows it indented under its parent.
- **The island.** Needs you, finished, near a limit. It never takes focus, and you can drop a file or folder on it, or send it a screenshot. See [[The Island]].
- **Your usage in sight.** Model, branch and diff, context used and effort in the pane header, your 5-hour and 7-day limits in the sidebar footer. See [[Status Bar and Limits]].
- **Ask before publishing.** Sessions Clayo starts ask you before they push, tag, release or merge. See [Settings › Security](Settings#security).
- **Pages.** `/page` makes a report, dashboard, diagram or deck beside the terminal, to present, export or share. See [[Pages]].
- **Type `clayo` in Explorer**, start at login, close to hide, and one-click updates. See [[Install]].

## Pages in this wiki

| Page | What's in it |
|---|---|
| [[Features]] | Every feature with a short demo, newest first |
| [[Install]] | Install, first run, updating, uninstalling |
| [[Sessions and Branching]] | The sidebar, new / open / branch, attaching files, keyboard and mouse |
| [[The Island]] | Notices, peeking, glow colours, dropping files, screenshots |
| [[Status Bar and Limits]] | Pane header fields, footer limits, themes, warning near a limit |
| [[Pages]] | `/page`, the Pages view, export and sharing |
| [[Settings]] | Every setting, its default, where it is stored |
| [[Troubleshooting]] | Known rough edges and fixes |
| [[How It Works]] | Module map, the byte bridge, where Clayo keeps its files |
| [[Building and Checks]] | Building from source and running the self-checks |
| [[Contributing]] | Branches, pull requests, reporting security issues |
| [[Roadmap]] | What's coming and what's parked |

## Not affiliated with Anthropic or OpenAI

Clayo is an independent project. It reads `~/.claude` and `~/.codex`, never writes to either. Clayo keeps its own files under `%LOCALAPPDATA%\Clayo` (see [How It Works](How-It-Works#where-clayo-keeps-its-files)).
