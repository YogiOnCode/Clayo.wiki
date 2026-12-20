# Features

Everything Clayo does, newest first, each with a short demo. The details are on the page linked
under each one.

## Voice input

*1.3.0*

Speak a prompt instead of typing it. **Ctrl+Alt+V** from any app, or the microphone in a
session's header: the island shows your words as you say them, and they land in the
session's prompt, not sent. Speech is turned into text on your PC; nothing you say is sent
anywhere or kept. Turn it on in **Settings › Voice** and download the speech model once.

![Ctrl+Alt+V: the island listens, and the words land in the session's prompt](images/voice.gif)

Details: [Claude Code and Codex › Voice](https://github.com/YogiOnCode/Clayo/blob/main/docs/AGENTS.md#voice).

## Public links sign in to Clayo Pages

*1.2.0*

The first time you share a page as a public link, Clayo shows a code: paste it on GitHub and
approve **Clayo Pages**, which can reach your gists and nothing else. Your `gh` or Git login is
never used. **Settings › Pages › Public links › Disconnect** signs out.

![Share › Create public link, the code, approving Clayo Pages on GitHub, and the link copied](images/pages-signin.gif)

Details: [Pages › Share](Pages).

## Pages

*1.1.0*

Type `/page` in a pane and the session makes a report, dashboard, diagram or slide deck, shown
beside the terminal. Present it full screen, export PDF or PNG, save it as one file that opens
offline, or share a public link. The **Pages** view at the bottom of the sidebar holds every
page from every session.

![/page makes a dashboard beside the terminal, then Present and Share › public link](images/pages.gif)

Details: [[Pages]].

## The island glows blue when a session needs you

*1.1.0*

While a permission prompt waits for your answer, the session's light and the island stay blue
until you answer it.

Details: [[The Island]].

## Ask before publishing

*1.0.6*

**Settings › Security › Ask before publishing** makes every session Clayo starts stop and ask
before it pushes, tags, releases, merges or changes the repo on GitHub. Tick what you want
asked, for Claude Code and Codex. Your own allow / ask / deny rules show beside them.

![Settings › Security: tick what to ask about, and a pane asking before a push](images/security.gif)

Details: [Settings › Security](Settings#security).

## Docs and images beside the terminal

*1.0.5*

A `.md` a session writes in its folder opens rendered beside the terminal, or over it, and
follows its edits. Images pasted into the prompt show as an icon in the pane header: hover for
thumbnails, click for full size.

Details: [[Sessions and Branching]].

## Send a screenshot to a session

*1.0.4*

Win+Shift+S, then **Ctrl+Alt+S**. The island asks which session the screenshot is for, and the
image lands in that session's prompt, unsent. Works with Claude Code and Codex.

![Ctrl+Alt+S: the island asks which session, and the screenshot lands in its prompt](images/screenshot.gif)

Details: [[The Island]], [[Settings]].

## Updates itself

*1.0.1*

When a new release is out, **Update to …** shows above **New session**. One click: Clayo
updates and opens again, once no session is working. Settings › General shows your version and
what's new.

Details: [[Install]].

## Your usage, always in sight

*1.0.0*

Every pane shows its model, context used, effort, and git branch with diff. The sidebar footer
keeps your 5-hour and 7-day limits with the time to reset, as Numbers, Bars, Rings or Chips.
Near a limit, the island warns you once.

![Context, model and limits in the pane header and sidebar, switching themes](images/usage.gif)

Details: [[Status Bar and Limits]].

## The island

*1.0.0*

A small pill drops from the top of the screen when a session needs you or has finished, even
in another app. It never takes focus. Click it to jump to that session; drop a file or folder
on it to open it in Clayo.

![The island drops in when a session needs you, then turns green when one is finished](images/island.gif)

Details: [[The Island]].

## Sessions, branches, Claude Code and Codex

*1.0.0*

The real `claude` and `codex` in real terminals, one window. Sessions grouped by folder,
tagged **CC** or **CX**. **Branch from here** forks a conversation into a new session under
its parent. Type `clayo` in any Explorer address bar to open a session there.

![Sessions on the left, a branch nested under its parent, the real terminal on the right](images/sessions.gif)

Details: [[Sessions and Branching]].
