# Agents and sources

Busybits has one **source** per tool. Each reads the files or local service the tool already exposes and turns sessions into
characters. All sources are on by default; each has an environment variable that turns it off ([[Settings Reference]]).

![Several tools in one office: each project room shows its agents with their tool tag](images/agents.png)

| Tool | Appears as | Live status | Answer permissions | Send messages | New agent |
| --- | --- | --- | --- | --- | --- |
| Claude Code | Account chip (letter) | Yes | Yes (mod) | Yes (mod) | Yes |
| Codex | **CODEX** tag | Yes with hooks | Yes with hooks | Yes | Yes |
| Gentle Shell (Pi) | Gentle Shell | Yes | No (shows "needs you") | Yes (extension) | Yes |
| Antigravity (`agy`) | **Antigravity** | Yes | No | Yes | Yes |
| Grok | **Grok** | Yes | No | No | No |
| Cursor | **Cursor** | Approximate | No | No | No |
| OpenCode | **OpenCode** | Yes | No | No | No |
| Agent Hub jobs | **Agent Hub** room | Yes | No | No | No |

"Read-only" tools show up and can be read in the drawer's terminal, but cannot receive anything from the office.

## Claude Code

The main source. Each Claude Code config folder is an account (`~/.claude` and any `~/.claude*` with `projects/` or
`sessions/`, plus `CLAUDE_CONFIG_DIR`); copies named `.backup`, `.bak`, `.retired`, `.old`, `.orig` or ending in a timestamp
are skipped. To give each account its letter Busybits reads **only** the `alias x='... claude ...'` lines of your shell files:

```bash
alias c='claude'
alias d='CLAUDE_CONFIG_DIR=~/.claude-conta2 claude'
```

becomes **Account C** and **Account D** (shortcuts up to 3 letters; accounts without one get A, B...).

**Usage (5-hour and weekly)** comes from the Busybits mod (`busybits setup`, Claude Code 2.1.287 or newer): it stores only
the percentages and reset times in `~/.habblaud/usage/<account>.json`; they arrive after each account's next reply. On older
Claude Code, a statusline tap does the same (clone only: `npm run usage:install`). Numbers older than 30 minutes show as
**outdated**; a window that already reset shows **—** until new numbers arrive.

**Will it last?** Under the bars of an account's card, one sentence says whether the quota lasts until it starts again, the
answer first: "Runs out at 16:50: 50 min before the reset", with the pace it rests on (the last hour's once there are 30
minutes of readings, before that the average of the window). **The week is counted in whole days**, because a running average
of its first days does not know about the nights and free days to come: at first it only says how much was used ("34% of the
week used in 2 days"), later one of three things, never a time: it lasts, it **will be tight** ("Tight week: 62% used, 3 days
to go", when ordinary days to the end would come to about 105% or more, or 90% is used), or it runs out on a named day, only
when it does so even leaving room for two free days. The week takes the line from the five hours when it is tight or runs out. The small signal
beside it says the same without colour (arm up: it lasts; arm level: it runs out before the reset; arm level with a notch cut
into its tip: it will be tight). Old readings give no forecast, and after a reset the card says "Started again at ..., no reading since" until new
numbers arrive. The days are remembered in memory only, so after a restart the estimate of the week is coarser.

**Answering from the office:** with the permissions plugin, a permission request makes the character raise a hand and the
details show **Approve**, **Approve and don't ask again**, **Deny** (with a reason) or **Answer in terminal**; agent
questions work too. Whichever answer comes first wins. See [[Terminal and Chat View]].

**Sending messages:** the office queue keeps each Claude Code message ordered and acknowledges delivery after it enters the
session queue. If Claude Code later drops that queued prompt because the session stopped, Busybits changes it from delivered
to failed and offers **Resend** or **Type in session** as usual.

**Claude Desktop questions:** a session running in the Claude Desktop app asks through its next-steps box. Busybits keeps
that agent **waiting** with the question and one button per option; a button sends the option's message like any message
(an app action such as opening a PR sends only its label; the action itself runs in Claude Desktop). It needs the plugin in
that session and local access.

## Codex

Codex sessions (CLI or app) show up like Claude Code's, with the **CODEX** tag and a hollow account chip. Busybits finds
`~/.codex` (`CODEX_HOME` or `~/.codex*`) by itself and reads the conversations without installing anything.

- **Without hooks**, Codex shows up with a delay and never says "waiting on you". **With hooks** (`busybits setup`, then
  **approve them in `/hooks` inside Codex**) the activity is live and an approval request makes the character raise a hand.
- **Approving from the office:** the request waits up to 25 seconds (configurable) for your answer; Codex only shows its own
  dialog after the office answers or the time runs out. No "always allow", no interrupt, and Codex's questions cannot be
  answered from outside.
- **Messages** go through `codex queue` and are picked up when Codex finishes its current step (up to about 10 seconds).
- **Usage** comes from Codex's own files and refreshes only while a session runs.
- A new CLI session appears with its **first message** (that is when Codex records the folder). ChatGPT cloud conversations
  do not show up. `HABBLAUD_CODEX=0` turns Codex off.

## Gentle Shell (Pi)

Sessions of Gentle Shell (built on Pi) show up with character, room, activity, tasks, model, tokens and cost. Busybits reads
`~/.gentle-shell/agent` (or `HABBLAUD_GENTLE_SHELL_DIRS`) and never writes there, except for the optional extension.

- **Messages and "needs you"** need the `habblaud-pi` extension, installed by `busybits setup` (it adds one entry to
  `settings.json` after a backup; reopen the session or `/reload` in Pi). Pi gives extensions no way to answer another
  extension's dialog, so there are no Approve/Deny buttons: the answer stays in the terminal.
- Subagents appear while their task runs and deliver when they finish.
- The extension is local only: it talks to `127.0.0.1:<port>` and respects the same locks as the other plugins (`HABBLAUD_MENSAGENS=0` turns messages off; `HABBLAUD_PI=0` turns the extension off for one session).
- Not supported yet: answering permissions, session history and plan usage. `HABBLAUD_GENTLE_SHELL=0` turns it off.

## Antigravity (agy)

Sessions of the Antigravity CLI show up read-only with an account chip (letter **A**). The sessions come from file stats and
`history.jsonl`, never the sign-in files.

- **Terminal:** the drawer's terminal shows the conversation (your prompts, the answers and the tool calls), read from a
  **copy** of the conversation database. Busybits never opens or changes the original, which `agy` keeps open. The copy lives
  in a private folder of Busybits' data dir (`agy-mirror`, mode 0700, refused if it is not ours) and is deleted after each
  read. Needs Node 22.13+ (built-in `node:sqlite`). A conversation in an unknown format, or over 128 MB, keeps the terminal off
  and the drawer says so.
- **Messages:** The office composer can send messages to Antigravity sessions based on where the session lives:
  - **In herdr:** Delivered directly to the pane via `herdr pane send-text` and `herdr pane send-keys <pane> enter` when the pane is idle (kept queued while busy, with a bounded wait of up to 10 minutes before failing).
  - **In Busybits' interactive terminal (PTY):** Written directly to the session's PTY.
  - **Not open anywhere:** Executed headlessly via `agy -p --conversation <id> <text>` (or `agys run <profile> -- ...`), with the session folder as cwd.
  - **Open in an unknown external terminal:** Remains read-only; the composer indicates to open the session from Busybits (New agent) or in herdr.

- **Accounts:** the default folder `~/.gemini/antigravity-cli` and one account per `agys` profile
  (`~/.agys/profiles/<name>`). Usage comes from each profile's offline `quota_cache.json`; only Claude and GPT models are
  metered (Gemini is free).
- **New agent** opens `agy` in a terminal window or in herdr, in the folder you choose, with your request as the first message
  (and `--model` if you typed one). Busybits never passes a permission-skipping flag.
- `HABBLAUD_AGY=0` turns it off; `HABBLAUD_AGY_BIN` and `HABBLAUD_AGYS_BIN` point to the executables when the service cannot
  find them.

## Grok (xAI Grok CLI)

Sessions of the Grok Build CLI show up read-only with a **Grok** tag. Busybits reads only `active_sessions.json`, each
session's `updates.jsonl` and `summary.json`, and the tail of `logs/unified.jsonl`; never `auth.json`, `config.toml` or the
memory.

- **Accounts:** one per Grok folder (`GROK_HOME` and `~/.grok*`; `HABBLAUD_GROK_DIRS` lists them).
- **Usage:** the weekly credit usage Grok logs (no 5-hour window).
- **Optional live hook:** `busybits setup --grok` writes a file of its own, `<GROK_HOME>/hooks/habblaud.json`, that only
  observes: status changes become instant and "waiting for permission" appears. `busybits uninstall` removes it.
- `HABBLAUD_GROK=0` turns it off.

## Cursor (IDE and `cursor-agent`)

Every conversation of the Cursor agent shows up read-only with a **Cursor** tag, read from
`~/.cursor/projects/<project>/agent-transcripts/`. Busybits installs nothing into Cursor and never opens its settings or
credentials.

- Open means written in the last 10 minutes; working means written in the last 20 seconds with the turn still open. Cursor
  keeps no list of open sessions, so these windows are all Busybits has.
- No usage (Cursor keeps no quota on disk). `HABBLAUD_CURSOR_DIRS` lists folders; `HABBLAUD_CURSOR=0` turns it off.
- Cursor's transcript format is not a documented contract: unknown lines are ignored.

## OpenCode

Sessions of OpenCode show up read-only with an **OpenCode** tag, the title, model, tokens and cost it reports, and subagent
sessions next to their parent. Busybits reads OpenCode through **its own local HTTP service**, so you start that yourself:

```bash
opencode serve --port 4096
```

and set `HABBLAUD_OPENCODE_URL=http://127.0.0.1:4096` in the env file (plus `HABBLAUD_OPENCODE_PASSWORD` if you started it
with `OPENCODE_SERVER_PASSWORD`). Without the variable Busybits looks for `service.json` in
`~/.local/state/opencode/`. Until a service is found nothing is shown and nothing is an error; it keeps looking every 15
seconds.

- **Safety:** the address must be this computer (`127.0.0.1`, `localhost` or `::1`). Busybits only issues GET requests, never
  starts OpenCode and never reads its database or credentials. The password stays in memory.
- A session stays in the office while it runs or for 2 hours after its last update.
- OpenCode jobs launched through Agent Hub show under Agent Hub and are not shown twice.
- No usage. OpenCode's service API is experimental: unknown fields are ignored. `HABBLAUD_OPENCODE=0` turns it off.

## Agent Hub

Jobs launched through Agent Hub appear as read-only agents for `agy`, `opencode`, `copilot` and `codex` in a shared "Agent
Hub" room that exists while jobs are active. Running jobs show as working, queued as waiting, succeeded as done, failed or
cancelled as failed. Accounts are grouped by CLI ("Agent Hub · agy"...). The drawer shows the tail of `stdout.log` while a
job runs and `response.txt` after it finishes. Busybits never starts, cancels or edits jobs.

It reads the mirror `${XDG_DATA_HOME:-~/.local/share}/agent-hub/runs/<jobId>/`. `HABBLAUD_AGENT_HUB` is `auto` (on when that
folder exists), `on` or `off`.

## Limits

- Presence rules differ per tool (see above): Cursor and OpenCode use time windows, not live process checks.
- Read-only tools cannot receive messages, permission answers or New agent through Busybits.
- Where a tool exposes no quota, the account card says "usage: unknown".

Next: [[Terminal and Chat View]], [[Guided Install More Agents]].
