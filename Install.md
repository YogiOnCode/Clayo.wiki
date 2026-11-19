# Install

## One line

Open PowerShell, paste this and press Enter:

```powershell
irm https://raw.githubusercontent.com/YogiOnCode/Clayo/main/scripts/install.ps1 | iex
```

It runs `scripts/install.ps1`: it downloads the latest release, checks it against the release's SHA-256, puts it in `%LOCALAPPDATA%\Programs\Clayo` and starts it. Every release zip is built on GitHub Actions; to check one yourself, run `gh attestation verify clayo-<version>-win-x64.zip --repo YogiOnCode/Clayo`.

### By hand

1. Download `clayo-<version>-win-x64.zip` from the [latest release](https://github.com/YogiOnCode/Clayo/releases/latest).
2. Unzip it into `%LOCALAPPDATA%\Programs`, so you have `%LOCALAPPDATA%\Programs\Clayo\clayo.exe`. Keep it there: start at login and `clayo` in Explorer point at this folder.
3. Run `clayo.exe`. Clayo isn't signed yet, so Windows may say "Windows protected your PC": click **More info**, then **Run anyway**.

## What you need

| You need | Why |
|---|---|
| Windows 10 or 11, 64-bit | `app.manifest` declares Windows 10/11 only. The glass title bar needs Windows 11 22H2 or later; older builds keep a plain dark title bar. |
| WebView2 runtime | Each terminal pane is a WebView2. It ships with Windows 11 and most Windows 10 PCs. |
| Claude Code or Codex | At least one. The setup window finds them and can install or sign in to the one you're missing. |
| Git (optional) | Only for the branch and diff in the pane header. Without it that field stays empty. |

.NET comes inside the release zip. Clayo uses PowerShell 7 (`pwsh.exe`) if it is on your `PATH`, and Windows PowerShell (`powershell.exe`) otherwise (`SessionLauncher.ResolveShell`).

## First run

The setup window looks for [Claude Code](https://docs.claude.com/en/docs/claude-code) and [Codex](https://github.com/openai/codex).

- Missing one? **Install** runs its own installer in a PowerShell window you can watch (Codex needs [Node.js](https://nodejs.org) first). **Sign in** does the same for signing in, and **Locate…** points Clayo at an install in an unusual folder.
- Choose which ones to use and which one **New session** starts.
- Keep **Start Clayo when I sign in** and **Add clayo to my PATH** ticked, then press **Open Clayo**.

**Settings › Agents** brings the setup window back.

## Start Clayo

- **From Explorer:** type `clayo` in any folder's address bar and press Enter. Explorer runs it with that folder as the working directory, and Clayo opens on a new session there.
- **From a script or prompt:** `clayo C:\path\to\folder`. An explicit folder argument wins over the working directory.
- **From the Start menu or a shortcut:** the window opens with no session started. Clayo ignores the working directory when it is its own folder or `System32`, because nobody chose it (`App.Chosen`).

### One window, always

A second `clayo` hands its folder to the window you already have and exits, and a new session starts there (`SingleInstance.cs`: a mutex plus a named pipe). A launch with no folder just brings the window forward.

Closing the window only hides it. Your sessions keep running. To end Clayo and every session, use **Quit Clayo** from the gear menu at the bottom of the sidebar or from the island's right-click menu.

### Start at login

With **Start Clayo when I sign in** on, Clayo starts hidden at login and the island greets you. Turn it off in [[Settings]] › General, or from the gear or island menu (**Start at login**). See [Settings](Settings#start-at-login).

## Updating

When a new release is out, an **Update to …** button shows above **New session**. Press it: Clayo closes, updates and opens again. A session that is working or asking you something is never cut off: the update waits until none is. Idle sessions close; resume them from the sidebar. Clayo asks GitHub for the latest release when it starts and every 12 hours after. Settings › General shows your version, what's new, and a switch to stop checking.

Or quit Clayo from the gear menu and run the install command again. Either way your settings are kept.

## Uninstalling

1. In **Settings › Agents**, untick **Start Clayo when I sign in** and **Add clayo to my PATH**, and press **Open Clayo**.
2. **Quit Clayo** from the gear menu.
3. Delete `%LOCALAPPDATA%\Programs\Clayo`.
4. Delete Clayo's own files, if you want them gone:
   - `%LOCALAPPDATA%\Clayo` (settings, your session names, branch links, status files, crash log)
   - `%LOCALAPPDATA%\CcxShell\WebView2` (the terminal panes' WebView2 data)

Your Claude Code and Codex sessions are untouched. Clayo never writes to `~/.claude` or `~/.codex`.

If you delete the login Run value by hand instead of using the switch, the next start of a Release Clayo writes it back. The switch leaves a `no-login-start` marker in `%LOCALAPPDATA%\Clayo` to stop that.

## Build from source

You need the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0).

```powershell
git clone https://github.com/YogiOnCode/Clayo.git
cd Clayo
dotnet publish src/Clayo -c Release -r win-x64 --self-contained false -o $env:LOCALAPPDATA\Programs\Clayo
```

Then run `clayo.exe` from there; the setup window takes care of `PATH`. Keep the `Assets\` folder next to `clayo.exe`: the terminal pane loads from it. `.\scripts\publish.ps1` builds the release zip instead. See [[Building and Checks]].

## Running a dev build beside the installed one

A Debug build (`dotnet build`, `dotnet run`) runs next to the installed Clayo instead of handing its folder to it:

| | Release (installed) | Debug |
|---|---|---|
| Single-instance mutex | `Local\CcxShell.SingleInstance` | `Local\CcxShell.SingleInstance.Dev` |
| Handoff pipe | `CcxShell.Handoff` | `CcxShell.Handoff.Dev` |
| Status line settings file | `%LOCALAPPDATA%\Clayo\statusline.json` | `%LOCALAPPDATA%\Clayo\statusline.dev.json` |
| Writes the login Run key | Yes, on every start unless turned off | Never. The switch shows the installed Clayo's state, greyed out: "Only the installed Clayo can change this." |

Both builds share the rest of `%LOCALAPPDATA%\Clayo`: names, branch links, settings and status files.
