# Roadmap

What's planned, and what's parked. Nothing on this page is in a release yet. What has shipped is on [[Features]].

## Coming

**Continue in another agent.** Start a session in Claude Code and carry on in Codex, or the other way round, without explaining it all again. One click: Clayo writes down where the work stands, opens the other agent in the same folder, and the new session sits under the old one.

**Local models.** Run a Claude Code or Codex session on a model on your own PC. Clayo says which models will run well on it, downloads the one you pick, and starts sessions on it. The sidebar, the island and everything else work the same.

**Clayo on Mac.** One codebase for Windows and macOS, both built and tested on every pull request. The Windows app keeps shipping as it is until the new one matches it.

**"Hey Clayo".** Say it and the island drops down and says hi. Off by default; nothing is recorded, saved or sent.

## Ideas still on the list

- **Remote Control.** Start every pane with `--remote-control "<name>"`, so you can continue a session from claude.ai/code or the Claude app while your PC stays on.
- **Exact events from Claude Code hooks.** Today the needs-you and finished states are read from the terminal output (see [Sessions and Branching](Sessions-and-Branching#status-lights)). Hooks would report them exactly.

## Parked

These exist only as design prototypes. They don't work in Clayo, and may never ship as drawn.

- **Island chat.** Dropping a file on the island to chat about it in the island itself, instead of opening a session. Today a drop opens a full session (see [[The Island]]).
- **Allow and Deny from the island.** Answering a permission prompt without opening Clayo. It depends on the hooks above.
- **A composer in the island.** Typing a prompt into the island.
