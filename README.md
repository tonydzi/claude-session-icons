# claude-session-icons

Adds a small category icon to the front of every Claude Desktop session title, so a long sidebar is easy to scan.

**Who it's for:** people who run many Claude Desktop (Code tab) sessions and lose track of them.
**What you get:** titles like `⚙️ Nightly debt sweeper` or `💰 Article draft`, one icon per kind of work, picked by keyword rules you can edit.

## Quick start
1. Have Claude Desktop installed and used at least once (every command, including `groups`, reads its config and exits with `CONFIG-NOT-FOUND` otherwise). Install Python 3 (no packages needed) and clone the repo: `git clone https://github.com/tonydzi/claude-session-icons`
2. See the icon alphabet: `python session_groups.py groups`
3. Ask Claude to apply the plan. The script only prints a rename plan. Claude renames each session with the app's own `set_session_title` tool, using `SKILL.md`.

**Done when:** `python session_groups.py plan --limit 5` prints JSON with a `new_title` that starts with an icon, and the renamed sessions show the icon in your sidebar. The plan lists only sessions that have no icon yet, so after everything is renamed it prints `[]`: that is success, not a failure.

### Install as a Claude Code plugin
```
/plugin marketplace add tonydzi/claude-session-icons
/plugin install session-icons@session-icons
```
Or with the skills CLI: `npx skills add tonydzi/claude-session-icons`

> Want an AI agent to do it for you? Paste this to Claude Code / Codex / Cursor:
> "Read the 'For AI agents' section of https://github.com/tonydzi/claude-session-icons and set it up for me."

## For AI agents

### Preconditions
- Python 3 (checked with 3.12), standard library only. Windows, macOS or Linux.
- Claude Desktop installed (Code tab). The engine reads the app's own session files. `CLAUDE_DESKTOP_DIR` overrides the folder.
- Renaming needs the `set_session_title` MCP tool inside a Claude Desktop session. A headless `claude -p` run can only print the plan.
- Ask the human: whether to change the icon alphabet and keyword rules (`RULES`, `FINAL`, `ICON` at the top of `session_groups.py`) before renaming.

### Install
```
git clone https://github.com/tonydzi/claude-session-icons
cd claude-session-icons
```
`SKILL.md` is the agent skill. Copy it into your agent's skills folder only if the human asks. Ask the human where that folder is.

### Configure
- Optional env var `CLAUDE_DESKTOP_DIR`: app data folder (defaults: `%APPDATA%/Claude` on Windows, `~/Library/Application Support/Claude` on macOS, `~/.config/Claude` on Linux).
- Edit `RULES`, `FINAL`, `ICON` at the top of `session_groups.py` for your own categories.

### Verify
```
python _test_session_groups.py
```
Expected: last line `OK 17/17`, exit code 0 (real run 2026-11-13: yes). It does not read the app folder, so it passes even if Claude Desktop is missing. To prove the app folder is found, run `python session_groups.py groups`: it prints the icon list, or `CONFIG-NOT-FOUND` (set `CLAUDE_DESKTOP_DIR`).
Optional: `python claude_desktop_gate_probe.py` exits 0 if the app's `ccd_sidebar` gate is ON, 1 if OFF or absent, 2 if its cache is unreadable.

### Uninstall / rollback
Delete the cloned folder. The script never edits app files. To undo renames, set the old titles back with `set_session_title` (the plan output lists each old `title`).

### Rules for the agent
- Do not edit the app's JSON files by hand. The running app rewrites them from memory and your change is lost.
- Never guess a category. If the rules cannot classify a title, leave `❓`.
- Keep user markers such as `!!!` or `+++` at the front of a title. The icon goes after them.
- Rename in batches (about 20 per turn). Skip "Session not found" silently.
- Plan output contains private session titles. Do not paste it into public places.

## Details

Put a one-character category icon at the front of every Claude Desktop session title, so a sidebar of 900 sessions becomes readable at a glance.

```
⚙️ Nightly debt sweeper
💰 Article: control-plane casebook
🔬 DR fan-out 2026-08-28
🧠 Root cause: memory index loses lines
❓ 3D game
```

## Why this exists

Claude Desktop ships sidebar groups, and the app has internal MCP tools to move sessions between them (`ccd_sidebar.move_sessions`, `create_group`, `set_pinned`). On our account those tools never appear: they sit behind a server feature gate that is simply absent from the feature payload the app downloads. The request to open them is [anthropics/claude-code#92621](https://github.com/anthropics/claude-code/issues/92621) (filed by @jaredfowkes); our measurement of the missing gate is in that thread (the comment by tonydzi).

Until the gate opens, the only writable handle on a session from inside a session is its **title**. So the category lives there, as an icon. One character instead of a `[Category]` word that ate 8-10 characters of a name that was already too long for the sidebar column.

If the gate ever opens for you, `claude_desktop_gate_probe.py` says so with exit code 0, and you should move sessions properly instead of using this.

## What is in here

| file | what it does |
|---|---|
| `session_groups.py` | the engine, 0 LLM calls, 0 network. Reads the app's own session files, guesses a category from the title by keyword rules, and prints a rename plan as JSON |
| `_test_session_groups.py` | 17 regression cases, no network, no disk |
| `claude_desktop_gate_probe.py` | reads the app's cached feature payload and reports whether a given gate id is ON, OFF or absent |
| `SKILL.md` | the agent-facing skill: when to tag, how to batch renames, where the boundaries are |

## Usage

```bash
python session_groups.py groups                 # the icon alphabet
python session_groups.py plan  --limit 60       # sessions with no icon yet -> JSON plan
python session_groups.py retag --limit 100 --all  # migrate old [Word] tags -> icons
python session_groups.py table --limit 500      # CSV of everything, for a spreadsheet review
```

The engine in `session_groups.py` never renames anything itself. It prints `{sid, title, group, new_title}` and the agent applies each one with the app's own `set_session_title` MCP tool. That split is deliberate: a script that edits the app's JSON files directly does not work, because the running app keeps the session registry in memory and rewrites those files from it. We tried; the write vanished.

## Adapt before you run it

The category list, the keyword rules and the icons are ours. Yours will differ. Everything you need to change is at the top of `session_groups.py`: `RULES`, `FINAL`, `ICON`. The rest is mechanical.

Two behaviours worth keeping:

- **Never guess.** A title the rules cannot classify gets `❓`, not a plausible-looking wrong icon. A wrong icon is worse than no icon, because you stop reading the name.
- **Do not eat the user's own markers.** Titles starting with `!!!` or `+++` carry a human priority signal. The icon goes after them, not instead of them.

## Where it runs

Windows, macOS and Linux paths are handled; `CLAUDE_DESKTOP_DIR` overrides. Built for one person's fleet of six machines, so expect fleet-shaped assumptions in `SKILL.md`. The engine itself has none.

## Measurement, not a claim

On the machine this was built for, measured 2026-09-10: 900 session files on disk, 563 old word-tags migrated to icons, 196 sessions that had no category at all. Ten sessions returned "Session not found" from the app while their JSON sat on disk; those live in a second account scope and are skipped rather than repaired.

Licensed MIT, see [LICENSE](LICENSE); if you cite this work, use the metadata in [CITATION.cff](CITATION.cff).

---

<!--ecosystem-map:start-->

## 🧩 One piece of a working system

This repository is one piece lifted out of a live operation: one engineer running a fleet of
machines, built with Claude as implementation collaborator; the machines reach consensus with
each other and wake the human only for money or the irreversible. It was extracted after it
survived production, not written as a demo — and it runs on its own: nothing here phones home
to the rest.

**See how the whole thing fits together → [SYSTEM.md](https://github.com/tonydzi/tonydzi/blob/main/SYSTEM.md)**

<!--ecosystem-map:end-->

## AI contributors

This project is built by a human + AI team, and the git log says so: Claude writes most of
the code, Codex and Grok review it, Gemini feeds the research. Each is credited on a commit
**only if its output changed that commit's content** — no decorative credits. Lab-wide
policy, one source for every repo: [AI-CONTRIBUTORS.md](https://github.com/tonydzi/.github/blob/main/AI-CONTRIBUTORS.md).

<!-- READ-WITH-AI:START (generated by read_with_ai.py - do not hand-edit) -->

### READ THIS WITH AI

One click and an agent reads the repo, pulls out the patterns and helps you apply them to your own work.

<a href="https://chatgpt.com/codex?prompt=Read%20this%20repo%3A%20https%3A%2F%2Fgithub.com%2Ftonydzi%2Fclaude-session-icons%20%28%E2%80%9Cclaude-session-icons%E2%80%9D%20-%20One-character%20category%20icons%20in%20Claude%20Desktop%20session%20titles%2C%20because%20the%20sidebar%20group%20API%20is%20gated%20off%29.%20Work%20out%20what%20problem%20it%20actually%20solves%2C%20pull%20out%20the%20reusable%20patterns%20and%20help%20me%20apply%20them%20to%20my%20own%20setup.%20Start%20by%20asking%20what%20I%20am%20working%20on."><img alt="Codex - open" src="https://img.shields.io/badge/Codex-open-000000?style=for-the-badge&logo=openai&logoColor=white"></a> <a href="https://chatgpt.com/?q=Read%20this%20repo%3A%20https%3A%2F%2Fgithub.com%2Ftonydzi%2Fclaude-session-icons%20%28%E2%80%9Cclaude-session-icons%E2%80%9D%20-%20One-character%20category%20icons%20in%20Claude%20Desktop%20session%20titles%2C%20because%20the%20sidebar%20group%20API%20is%20gated%20off%29.%20Work%20out%20what%20problem%20it%20actually%20solves%2C%20pull%20out%20the%20reusable%20patterns%20and%20help%20me%20apply%20them%20to%20my%20own%20setup.%20Start%20by%20asking%20what%20I%20am%20working%20on."><img alt="ChatGPT - open" src="https://img.shields.io/badge/ChatGPT-open-10a37f?style=for-the-badge&logo=openai&logoColor=white"></a> <a href="https://claude.ai/new?q=Read%20this%20repo%3A%20https%3A%2F%2Fgithub.com%2Ftonydzi%2Fclaude-session-icons%20%28%E2%80%9Cclaude-session-icons%E2%80%9D%20-%20One-character%20category%20icons%20in%20Claude%20Desktop%20session%20titles%2C%20because%20the%20sidebar%20group%20API%20is%20gated%20off%29.%20Work%20out%20what%20problem%20it%20actually%20solves%2C%20pull%20out%20the%20reusable%20patterns%20and%20help%20me%20apply%20them%20to%20my%20own%20setup.%20Start%20by%20asking%20what%20I%20am%20working%20on."><img alt="Claude - open" src="https://img.shields.io/badge/Claude-open-d97757?style=for-the-badge&logo=anthropic&logoColor=white"></a>

<details>
<summary>Copy the prompt (works in any agent: Gemini, Grok, a local model, your own CLI)</summary>

```text
Read this repo: https://github.com/tonydzi/claude-session-icons (“claude-session-icons” - One-character category icons in Claude Desktop session titles, because the sidebar group API is gated off). Work out what problem it actually solves, pull out the reusable patterns and help me apply them to my own setup. Start by asking what I am working on.
```

</details>

<sub>— TonyDzi, Palo Alto AI Research Lab · second brain, agent coordination, persistent memory: github.com/tonydzi</sub>

<!-- READ-WITH-AI:END -->
