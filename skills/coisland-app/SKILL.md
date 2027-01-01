---
name: coisland-app
description: Operate the whole CoIsland app for the owner from its command line: list, start, open, write to, stop and archive agent sessions; list, check now, pause, resume and delete monitors; read and filter alerts; list and test connectors; read Agent Guard and make it check again; bring a page of the window forward. Use when the owner asks "start a Claude session on my api repo", "stop that session", "archive the old sessions", "check the deploy monitor now", "pause the big orders monitor", "is my GitHub connector working", "what does Agent Guard say", "open the Inbox" or anything else to do in CoIsland.
license: MIT
metadata:
  coisland-version: "0.7.0"
---

# Operate CoIsland

CoIsland is a desktop app that watches the owner's tools with monitors, raises alerts on the island at
the edge of their screen and in its Inbox, runs their coding agents' sessions (Claude Code, Codex,
Cortex Code, Grok Build, Mistral Vibe) and guards how those agents are set up (Agent Guard). Its
command line does all of it: reads straight from CoIsland's files, and hands every change to the
running app, which applies it as its own buttons do and answers.

The command line: `/Applications/CoIsland.app/Contents/MacOS/CoIsland` (below: `CoIsland`). Call it
by that full path, one plain command per line: no variables, no `&&`, `;` or pipes. Add `--json` to
any command to read exactly one JSON document.

## 0. Before anything

```sh
defaults read /Applications/CoIsland.app/Contents/Info CFBundleShortVersionString
```

The commands below need **0.7.0 or later**; `--check`, `--connectors`, `--alerts` and `--alert` work
from 0.3.0. On an older version, or exit code 64 with "Unknown option", tell the owner to update
CoIsland (menu bar icon › Check for Updates) and stop.

## Rules

1. **Ask before you change anything** the owner did not ask for. Reading is always fine.
2. **Destructive verbs need `--confirm`**, and the owner's yes first: deleting a monitor, stopping or
   archiving a session. Name what you will remove, wait for the yes, then run it.
3. **Never handle a secret.** Connectors and their tokens are added by the owner in CoIsland's own
   form (`open "coisland://connectors/add?provider=<id>"`). No command prints a secret.
4. **What only the app does needs it running**: sessions, pages, a connector's test, a
   delete, a check now, Agent Guard's check. When the command says CoIsland is not running, ask the
   owner to open it, then run the command again.
5. **A session CoIsland keeps from the owner's keys cannot order the window** (Ilo's threads, an agent
   a monitor started, a session `--session new` started): sessions, pages and deletes are refused with
   "The session this runs in cannot…". Do not try another way: tell the owner what to do.
6. **Exit codes:** 0 done · 1 failed, nothing changed (report the message) · 2 the app took the request
   but did not confirm in time: read the state again before you retry · 64 the command was wrong or
   CoIsland is too old.

## Agent sessions

```
CoIsland --sessions --json
CoIsland --sessions --all --json
CoIsland --session new claude "Find why the checkout tests fail and propose a fix" /Users/me/code/shop --json
CoIsland --session <session id> open --json
CoIsland --session <session id> send "Run the tests again and show me the diff" --json
CoIsland --session <session id> stop --confirm --json
CoIsland --session <session id> archive --confirm --json
```

- `--sessions` lists the sessions CoIsland keeps, newest first: `id`, `harness`, `title`, `folder`,
  `created`, `ended`, `archived`, `readOnly`, and the `alert` or `monitor` it was started on.
  `--all` adds the archived ones.
- `new` starts a session of `claude`, `codex`, `cortex`, `cursor` (Grok Build) or `vibe` on the
  prompt, in the project folder given (an absolute path), or in CoIsland's own folder without one. It
  opens on the Agents page and answers its `session` id.
- A session started from the command line **always asks before every change**, never in its CLI's
  auto mode, whatever CoIsland's default is: the owner approves each edit and command on the island
  or in the Inbox. Tell them so when you start one. A prompt cannot start with `-`.
- `send` writes the words to a running session, as if typed. When it waits on a question or is not
  running, the command says so: `open` it so the owner answers.
- `stop` ends the session's process; `archive` puts it away (it stays readable with `--all`).

## Monitors

```
CoIsland --monitors --json
CoIsland --monitor failed-deploys.sql check --json
CoIsland --monitor failed-deploys.sql pause --json
CoIsland --monitor failed-deploys.sql resume --json
CoIsland --monitor failed-deploys.sql delete --confirm --json
CoIsland --check <watches>/failed-deploys.sql --json
```

- `--monitors` reads every watch file's header: `file`, `name`, `kind`, `connector`, `every`, `alert`,
  `paused`, or the `problem` that keeps it from running.
- `check` makes the running app check it now: its result lands in CoIsland's history and can alert.
  `--check <file>` is different: a dry run that alerts nothing, for a file you just wrote.
- `pause` and `resume` set the file's `-- paused:` line; the app picks the change up within a second.
- `delete` moves the file to the Trash (it can be put back). Confirm with the owner first.
- Writing and editing monitors: the `coisland-monitors` skill.

## Alerts

```
CoIsland --alerts --open --json
CoIsland --alerts status=new since=24h --json
CoIsland --alerts monitor=failed-deploys.sql --json
CoIsland --alert <alert id> ack|resolve|reopen --json
CoIsland --alert <alert id> note "what was found and done" --json
CoIsland --alert <alert id> snooze 2h --json
CoIsland --mute 1h --json
```

Filters combine: `status=new|acknowledged|resolved`, `monitor=<file or name>`, `since=30m|24h|7d`.
Reading, summarising and triaging alerts: the `coisland-alerts` skill.

## Connectors

```
CoIsland --connectors --json
CoIsland --connectors test <connector name> --json
open "coisland://connectors/add?provider=github"
```

`--connectors` gives each connector's `name`, `provider` and whether it is its provider's `default`.
`test` signs in with it exactly as the Test button does and says whether it works; nothing is saved.
A connector is added only by the owner, in the form the `open` line brings up.

## Agent Guard

```
CoIsland --guard --json
CoIsland --guard check --json
```

`--guard` says whether Agent Guard is `on`, lists its monitors and its `openAlerts` (in the alerts'
shape). `check` makes it read the agents' setup again now. Agent Guard runs on macOS and Linux.

## The window

```
CoIsland --page home|inbox|monitors|alerts|agents|security|dashboards|connectors|settings --json
```

Brings that page of CoIsland's window to the front: use it to show the owner what you just did.

## Everything at once

`CoIsland --report --json` gathers versions, connectors, monitors and recent failed checks: the
`coisland-support` skill reads it to report a problem.
