# Task board

A kanban inside Busybits for the work you hand to your agents. Every task has an **owner**, and the owner is a named
session (a "leader"). Agents read and update their own tasks with the `busybits task` command; each leader is told only
about its own tasks; you see the whole board in the office.

![The task board: Backlog, To do, Doing, To validate and Done columns, with a card conversation open](images/task-board.png)

**Columns:** Backlog, To do, Doing, **To validate** and Done. A card has a title, a goal (the topic: a short label up to 60
characters), an owner, a project (the repository), a reference (PR or ticket), a note and its history. **To validate** is the
column that waits for you: the agent says it finished and writes **how to validate** (the exact steps for you to check). A
card without them shows an **Ask for status** button.

## Turn it on

Nothing to turn on: open the board with the board button in the top bar (or `B`). To let agents use it, run
`busybits setup` once: it installs the `busybits-tasks` plugin for Claude Code (hooks, a skill and MCP tools), the
extension for Gentle Shell and Pi, and the hook for Codex. The board dialog's **Connect agents** tab shows, per machine and
tool, whether the integration is connected, outdated or missing, with the command to run.

## Owners and leaders

An owner is a free name, compared ignoring case and outer spaces. Two values are special: `owner` is you, and an empty owner
means unassigned. **A session is a leader while its title equals an owner name.** You set the title with `/rename`:

```text
/rename projects leader
```

From then on that session receives the tasks owned by `projects leader`. A session you did not rename receives nothing, but
can still use `busybits task` (and `busybits task list` then shows everyone's open tasks).

When a leader's session closes, its cards get a muted **No active session** badge; the **Orphaned (N)** button filters
them and **Reassign to...** moves one to a live leader. `busybits task list --orphaned` does the same.

## Using it

```bash
busybits task add "Wire the checkout webhook" --goal Payments --owner "projects leader" --status todo --repo shop --ref "PR 41"
busybits task list                      # your tasks if this session is a leader, else everyone's open tasks
busybits task list --mine               # only this session's tasks
busybits task show T-12                 # fields and history
busybits task move T-12 review          # or: validate
busybits task move T-12 todo --reason "Missing tests"   # a reason is required from review back to todo or doing
busybits task move T-12 review --validate "Open Billing, export March, check the total"
busybits task comment T-12 "March, please"
busybits task nudge T-12 "Any news?"    # wake the owner session now (only by a person's action)
busybits task done T-12 --ref "PR 41"
busybits task assign T-12 "sync leader"  # "nobody" clears the owner
busybits task note T-12 "Waiting for the QA run"
busybits task export > tasks.json
busybits task import tasks.json
```

Exit codes: 0 success, 1 Busybits unreachable or refused, 2 usage error. In Claude Code the command finds its session by
itself; elsewhere pass `--session <id> --account <name>`.

## Comments, unanswered comments and sorting

Open a card to see its **Conversation**. Write in the box and press **Send**; your comment goes to whoever holds the card
now (its agent owner, or the agent that requested it when you hold the card; cards show **Requested by X**) as a message
in its session, or in its next digest when it is offline, and it answers with `busybits task comment`. The toolbar button and each card count the **agent comments you have not answered**
yet (those after your last comment; Done cards are not counted). When something waits for you, the top-bar board button
opens the board already filtered to those cards (**Unanswered**). **Sort** the cards by recent activity (the default),
newest, oldest first or id; the choice is remembered in this browser. The **Project** filter next to the owner lists the
repositories on the open cards (with counts, plus **No project**) and combines with the other filters; repos that differ
only by case, trailing slash or path are grouped under one name, and the choice is remembered in this browser. The agent
does not have to set it: `task add` fills `--repo` from the folder it runs in (git top-level, else folder name; nothing in
your home folder). Drag cards between columns, or focus one and use
`Alt` plus the arrow keys.

## Ask and reply

An agent blocked on something another leader owns can ask that card's owner through the card's comments:

```bash
busybits task ask T-12 "Which database should the webhook use?"
busybits task reply T-12 "Postgres"      # the owner answers (--to c-7 picks another question)
```

You see every question on the card, the owner reads it in its next digest, and it **never wakes an idle agent**. Limits: 3
open questions per card and 1 per minute per asker. The MCP tools `task_ask` and `task_reply` do the same.

## Timers

Give a card a timer, "in 30 minutes move it to Doing and tell its agent to start", without confirming anything yourself:
open the card, **Details**, **Timer**, and set the time (`30m`, `2h`, `1h30m` or `at 15:00`), the column (default Doing) and
a mini-prompt of up to 2000 characters. From a terminal or an agent: `busybits task timer T-12 30m --to doing --prompt "..."`
(`--cancel` removes it; the MCP tool is `task_timer`).

The card shows a countdown chip. When it ends, the card moves the same way a manual move does and the mini-prompt reaches the
owner's open session as a message, with the task id and title, and the agent starts without asking. If the owner has no open
session, the card still moves and shows **prompt pending: agent offline**; the prompt is delivered when the session opens (for
up to 24 hours, or cancel the timer). **A card you own** has no session, so its timer instead sends **you** a phone and browser
reminder (`Reminder: T-12 <title>`) through [[Notifications]] and finishes at once; the **Reminders** switch in the ntfy
settings turns it off, and on a card you own the **Move to** column defaults to the current one (a reminder that does not move
it). A prompt is never delivered twice, and a timer that ran out while Busybits was off fires once on start. The history
records when the timer was set, fired, delivered or cancelled.

**A session can set a reminder on your cards.** An agent session may arm a timer on a card you own, so a session can ask
Busybits to remind you about one of your own cards. That timer is reminder-only: it never moves the card (the **Move to**
column is forced to the card's current one, and a different target is refused) and its prompt is the note that reaches your
phone, which reads `Reminder from <leader>: T-12 <title> — <note>` so you know which session set it. The note never reaches
any agent session. A session can cancel or replace a reminder a session set, but a timer **you** set stays yours — a session
cannot touch it. On its own leader's cards an agent's timer rules are unchanged, and it still cannot touch another leader's card.

## Import from GitHub

```bash
busybits task import --github acme/shop --label bug --limit 20 --goal Payments --owner "projects leader"
```

Copies the repository's open issues into the Backlog with **your own `gh` login**; it never writes to GitHub and has no MCP
tool (it reaches outside your machine, which is a person's decision). Running it again duplicates nothing: each issue is at
most one card (by number), a changed title updates the title, and a closed issue only adds a line to the note. `--limit` is
1 to 200 (default 30).

## MCP tools

Claude Code sessions with the `busybits-tasks` plugin get the board as typed tools, served by `busybits mcp` (a stdio MCP
server that needs `busybits` on the PATH, as after `npm i -g busybits`):

| Tool | Same as |
| --- | --- |
| `tasks_list` | `busybits task list` |
| `task_show` | `busybits task show` |
| `task_add` | `busybits task add` |
| `task_move` | `busybits task move` |
| `task_comment` | `busybits task comment` |
| `task_note` | `busybits task note` |
| `task_assign` | `busybits task assign` |
| `task_done` | `busybits task done` |
| `task_ask` | `busybits task ask` |
| `task_reply` | `busybits task reply` |
| `task_timer` | `busybits task timer` |

## How agents are told

Notices are **context added to a turn that already exists**; nothing is ever sent as a new prompt. A leader gets its open
tasks at session start (at most 20 lines) and, on later turns, only what someone else changed since. A leader is never told
about its own changes, a board with no tasks says nothing, and if Busybits is down the hooks stay silent.

## Limits

- 2000 open tasks and 5000 activity events; Done cards older than 90 days move to an archive that `export` still includes.
- Comments are plain text up to 2000 characters; a card keeps its last 200.
- A nudge is refused when the task has no owner, the owner is you, no session with that name is open, or it was nudged less
  than a minute ago.

Full reference: `busybits task --help`.
