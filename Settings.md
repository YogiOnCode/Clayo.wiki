# Settings

Open Settings from the gear at the bottom of the sidebar › **Settings…**, or press **Ctrl+,** (outside a terminal). It takes the terminal side's place; your sessions keep running behind it. Close it with **✕** or **Esc**, or by picking a session.

Settings has the pages **General**, **Status bar**, **Security**, **Island** and **Pages**. **Agents** in the nav opens the setup window.

The UI is `SettingsPane.xaml(.cs)`. Defaults are in `ClayoSettings.cs`.

## General

"How Clayo starts and what the window's close button does."

### Start at login

| | |
|---|---|
| Label | **Start at login** |
| Says | "Clayo starts hidden; the island greets you." |
| Default | On, once the installed (Release) Clayo has run |
| Stored in | Not in `settings.json`: the `Clayo` value under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, set to `"<path to clayo.exe>" --background` |

At login Clayo starts with no window. Only the island is there, and it waves once. The window opens when you click the island or launch `clayo`.

- The same switch is in the gear menu and the island's right-click menu as **Start at login**.
- A Release Clayo rewrites the Run value on every start, so it follows the exe if you publish somewhere new.
- Turning it off removes the value and leaves a marker file, `%LOCALAPPDATA%\Clayo\no-login-start`, so the next start doesn't write it back. Turning it on again deletes the marker.
- In a Debug build the switch shows what the installed Clayo set but can't be changed: "Only the installed Clayo can change this." (`LoginStartup.CanWrite`).

### Close button

Not a switch, a note: "Closing the window keeps sessions running. Quit Clayo from the gear menu or the island to end them."

### Coming later

Shown with a "Later" tag, not working yet:

| Label | Says |
|---|---|
| Agents | "Claude Code and Codex: which ones Clayo can start, and their defaults." |
| Island | "Where it sits, what it announces, how long notices stay." |

## Status bar

"Live session info drawn by Clayo itself, not the terminal. Colours follow how full each limit is." See [[Status Bar and Limits]] for what each field shows.

### Theme

| Label | Choices | Default | Key |
|---|---|---|---|
| **Theme**: "How the numbers are drawn, in the pane header and the sidebar footer." | Numbers, Bars, Rings, Chips | Numbers | `theme` |

### Where it shows

| Label | Says | Default | Key |
|---|---|---|---|
| **Show in the pane header** | "Model, branch, context and effort beside the session title." | On | `statusHeader` |
| **Show limits in the sidebar footer** | "The 5-hour and 7-day limits are account-wide, so they sit above New session. Off moves them into the pane header." | On | `statusFooter` |

### Fields

Ticks, in two groups:

| Group | Label | Default | Key |
|---|---|---|---|
| Per session | Model | On | `statusModel` |
| Per session | Branch and diff | On | `statusBranch` |
| Per session | Context used | On | `statusContext` |
| Per session | Effort | On | `statusEffort` |
| Account | 5-hour limit | On | `statusFiveHour` |
| Account | 7-day limit | On | `statusSevenDay` |

A tick whose every placement is off keeps its state but greys out, and the group says why:

- Per session, with the pane header off: "Pane header is off".
- Account, with the footer off: "Shown in the pane header while the footer is off".
- Account, with both off: "Both placements are off".

### Reserve

| Label | Says | Choices | Default | Key |
|---|---|---|---|---|
| **Warn near a limit** | "Past this much of a limit, the island says so once and the limit turns red. Prompts still go through." | Off, 70%, 80%, 90% | Off | `reserveAt` (0 is off) |
| 5-hour limit | Watch the 5-hour limit | On, off | On | `reserveFiveHour` |
| 7-day limit | Watch the 7-day limit | On, off | On | `reserveSevenDay` |

The two ticks are greyed out while the threshold is Off.

## Security

"What sessions Clayo starts have to ask you before they do it."

**Off by default.** Nothing here changes how a session behaves until you switch a card on.

### Agents

| Row | What it does |
|---|---|
| **Claude Code** | Not a switch. Clayo's ask rules go in the `--settings` file it passes to each Claude pane, so they apply only to sessions Clayo starts. |
| **Also apply to Codex** | Off by default. Codex can't take rules per session, so turning it on writes `<CODEX_HOME>\rules\clayo.rules`, which Codex also reads outside Clayo. It asks once first: "Also ask in Codex?" (Esc cancels). Turning it off deletes the file. |

The box is hidden when only Claude is set up.

### Ask before

One card per kind of action. Each card has a switch, a state (*Off*, *On*, *On · 6 of 8*) and a chevron that shows its rules. Turning a card on starts with every rule ticked. Turning it off keeps your ticks, greyed out, for when you turn it back on. There is one card so far:

**Publishing**: "Pushing, tags, releases, anything that changes GitHub."

| Rule | Covers |
|---|---|
| Push code | `git push` |
| Tags | `git tag`: making or moving a version tag |
| Releases | `gh release`: drafting or publishing one |
| Merge pull requests | `gh pr merge` |
| Repo settings | Renaming, deleting, rulesets |
| Secrets | `gh secret` |
| Workflows | `gh workflow`: running or turning one on or off |
| Other GitHub changes | `gh api` calls that write. Codex can only match the start of a command, so for Codex it asks before every `gh api` call. |

The **CC** and **CX** chips on each row show which agent gets the rule; hover one to see what that agent does.

- Changes apply to sessions you start from then on. Open panes keep the rules they started with.
- A session you start outside Clayo, in another terminal, is not covered, except Codex once Also apply to Codex is on.
- Clayo never writes your own `~/.claude/settings.json` or your other Codex rules files, and never loosens a rule you wrote. Unticking only takes Clayo's own rule away.

### Your own rules

Read-only. These are the `allow`, `ask` and `deny` rules from `~/.claude/settings.json`, and the `prefix_rule` lines from your Codex rules files (all but `clayo.rules`). The section is collapsed to a count per agent. Expand it to see the rules, with **Open file** to edit them in your editor. Where one of yours overlaps a Clayo rule, the row says what happens, for example "Push code still asks first" (in Claude, ask wins over allow). A repo's own `.claude/settings.json` applies too but isn't listed.

## Pages

### Theme

How the pages your agents make look: one of five themes, each light and dark. Every page follows, new or old: beside the terminal, in Present and in a PDF or PNG.

### Public links

Shows whether you're signed in to the **Clayo Pages** GitHub App, which public links use and which can reach your gists and nothing else. **Disconnect** signs out on this PC and opens GitHub, where you can revoke the app. Links already made keep working. See [[Pages]].

## Where settings are stored

Everything on the Status bar and Security pages is saved as you change it, to `%LOCALAPPDATA%\Clayo\settings.json`:

```json
{
  "statusHeader": true,
  "statusFooter": true,
  "statusModel": true,
  "statusBranch": true,
  "statusContext": true,
  "statusEffort": true,
  "statusFiveHour": true,
  "statusSevenDay": true,
  "reserveAt": 0,
  "reserveFiveHour": true,
  "reserveSevenDay": true,
  "theme": "numbers",
  "askGroupsOn": [],
  "askOff": [],
  "alsoForCodex": false
}
```

- Each key is read on its own. A missing key, a value of the wrong type, a `reserveAt` other than 0, 70, 80 or 90, or a theme that isn't one of the four falls back to that key's default. Unknown keys are ignored.
- A missing, unreadable or broken file means all defaults. Settings are never a reason for Clayo not to start.
- The file is written beside itself and swapped in, so a crash mid-write loses nothing.

`askGroupsOn` lists the Security cards that are on, so a card added later starts off. `askOff` lists the rules you unticked, so a rule added to a card starts ticked.

Start at login is the exception: it lives in the Run key, as above.

The sidebar's **Group** and **Sort** choices are not saved. They reset to `Group: Folder` and `Newest` each time Clayo starts.
