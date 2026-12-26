# Settings reference

Everything works with no configuration. This page lists every setting: the file where environment variables live, every
variable, the settings panel, the command line, and the files Busybits keeps.

![Settings: appearance, names and bubbles, movement, day and night cycle, FPS limit and more](images/settings.png)

## Where environment variables live

One `KEY=VALUE` per line in `~/.config/habblaud/env` (`HABBLAUD_ENV_FILE` or `XDG_CONFIG_HOME` move it). `busybits setup`
writes the block between its `# >>> habblaud setup` marks; put your own lines **outside** it (a key you set outside wins over
the same key inside). What is already in the environment wins over the file. A change applies when the service restarts:

```bash
systemctl --user restart busybits                  # Linux
launchctl kickstart -k gui/$UID/com.busybits.server # macOS
```

Each `HABBLAUD_X` also accepts the alias `BUSYBITS_X` in Node mode (when both are set, `HABBLAUD_X` wins). In Docker, variables
go in `.env` next to `docker-compose.yml`. To avoid duplicate keys, define this helper once in your shell:

```bash
set_env() { mkdir -p ~/.config/habblaud && touch ~/.config/habblaud/env && sed -i "/^$1=/d" ~/.config/habblaud/env && echo "$1=$2" >> ~/.config/habblaud/env; }
set_env HABBLAUD_PORT 4848 && systemctl --user restart busybits     # example
sed -i '/^HABBLAUD_PORT=/d' ~/.config/habblaud/env                    # back to the default
```

(On macOS use `sed -i ''` instead of `sed -i`.)

### Which port the plugins and the CLI use

The server records the port it **really** listens on (and its pid) in `server.json` inside the data folder
(`~/.habblaud/server.json`, owner only, removed when it stops; not written in Docker or by a dev server). Everything that is not
the server finds it in the same order: `HABBLAUD_PORT` in the process environment, then `server.json` (while that server is
running), then `HABBLAUD_PORT` in the env file above, then `4747`. So a port set only in the env file (for example by the
Windows tray or `busybits setup --port 4750`) reaches the Claude Code plugins, the Codex, Grok and Pi hooks and the
`busybits` commands with nothing exported in your shell. They look once at the start, and again when Busybits stops answering. No
network scan. `busybits status` shows which Busybits answers there (`/api/health` says `app: busybits` and the id of the data
folder), so another program, or another user's Busybits, on the port is reported instead of taken for yours. The Codex and
Grok hook files (`codex-hook.json`, `grok-hook.json`) only pin a port when you pass `--port` (or have `HABBLAUD_PORT` in the
environment) at install; run `busybits setup` again to drop an old pin.

## Core

| Variable | Default | What for |
| --- | --- | --- |
| `HABBLAUD_PORT` | `4747` | HTTP port (in Docker, the port published on the host) |
| `HABBLAUD_HOST` | `127.0.0.1` | Interface in Node mode. Anything other than `127.0.0.1` or `localhost` turns off the terminal, answering, messages and New agent |
| `HABBLAUD_BIND` | `127.0.0.1` | Docker only: where the port is published. `0.0.0.0` opens it to the network (and turns off everything that acts on sessions) |
| `HABBLAUD_ALLOWED_HOSTS` | none | Extra names accepted in the address (for example `my-mac.local`), besides `localhost` and IPs |
| `HABBLAUD_FRAME_ANCESTORS` | none (nothing may embed Busybits) | Origins allowed to embed the office in an iframe, comma-separated (for example `http://localhost:5173,vscode-webview://*`). Not for the phone port. See [[Security and Privacy]] |
| `HABBLAUD_DATA_DIR` | `~/.habblaud` (Docker `/data`) | Where Busybits keeps its own data |
| `HABBLAUD_USAGE_DIR` | `~/.habblaud/usage` | Where the mod (or statusline tap) writes usage |
| `HABBLAUD_ATTACHMENTS_DIR` | `~/.habblaud/attachments` | Root folder for message and New agent attachments |
| `HABBLAUD_TIMELINE` | on | `0` turns off timelapse recording (days already recorded stay) |
| `HABBLAUD_REST` | on | `0` turns off **rest**: with no live agents and nobody looking for 1 minute, the pollers back off (see [[The Office]]) |
| `HABBLAUD_DEMO` | off | `1` starts with demo mode on |
| `HABBLAUD_DEMO_SESSIONS` | `4` | Developer knob for load tests: how many agents demo mode keeps open |
| `HABBLAUD_DEMO_HOLD` | off | Developer knob for profiling, with demo mode: `1` keeps the crowd fixed (nobody leaves), so runs are comparable (`scripts/profile-office.mjs`) |
| `HABBLAUD_ECONOMY_BACKEND` | `auto` | `local` keeps the coin wallet on this computer and never touches a building-server account ([[Achievements and Economy]]) |
| `HABBLAUD_V8_TUNING` | on | `0` gives back V8's default memory settings (the server uses about 90 MB less with the tuning) |
| `HABBLAUD_WEEKLY_TZ` | server time zone | IANA zone (e.g. `America/Bogota`) that sets the weekly report's Monday-to-Monday week; invalid values are ignored |
| `HABBLAUD_LANG` | system language, else `en` | Language of server-built texts: `pt-BR`, `en`, `es`, `fr` |
| `HABBLAUD_UPDATE_CHECK` | packaged on; clone and Docker off | `1` checks the npm registry every 6 hours, `0` turns it off |
| `HABBLAUD_ACCOUNTS` | none | JSON to customize account name, letter or color by folder name, for example `[{"id":".claude-conta2","name":"Work","short":"W","color":"#5cc97b"}]` |
| `HABBLAUD_ENV_FILE` | `~/.config/habblaud/env` | The env file read at start-up |
| `BUSYBITS_HOME` | `~/.busybits` | Where the packaged install lives (also read by the CLI) |
| `HABBLAUD_IN_DOCKER` | auto (`/.dockerenv`) | `1` skips process checks (PIDs belong to the host) |

## Terminal, messages and New agent

| Variable | Default | What for |
| --- | --- | --- |
| `HABBLAUD_TERMINAL` | on (local access only) | `0` turns off the terminal, answering, sending messages and the character editor |
| `HABBLAUD_PTY` | on locally; off in Docker and on satellites | The interactive terminal and **New agent**. `0` turns both off. `1` turns them on in Docker (New agent through `npm run codex:bridge`) and on a satellite. Pairing a satellite asks whether to allow the central to open terminals and start agents there, with **yes** suggested (Enter = yes); a yes writes `HABBLAUD_PTY=1`, a non-interactive pairing uses `--pty`/`--no-pty` (`-Pty`/`-NoPty` on Windows), and an already-set value is left alone |
| `HABBLAUD_MENSAGENS` | on (with the terminal) | `0` turns off only messages from the office |
| `HABBLAUD_CLAUDE_BIN` | `claude` from PATH, then login shell and usual folders | Claude Code executable for the interactive terminal and New agent |
| `HABBLAUD_HERDR_BIN` | `herdr` from PATH | herdr executable for New agent tabs and splits |
| `HABBLAUD_GH_BIN` | `gh` from PATH, then login shell and usual folders | GitHub CLI executable that reads your pull requests |
| `HABBLAUD_PERMISSION_TIMEOUT` | `300` | In Claude Code's environment (the hook): seconds to wait for an office answer, 5 to 86400 |
| `HABBLAUD_HOOK_DEBUG` | off | `1` makes the permission hook report on stderr what it did |
| `HABBLAUD_WHISPER_BIN` | `whisper-cli` | whisper.cpp binary for voice dictation |
| `HABBLAUD_FFMPEG_BIN` | `ffmpeg` | ffmpeg binary for dictation |
| `HABBLAUD_WHISPER_MODEL` | auto (`ggml-small.bin` or `ggml-base.bin`) | Model in `~/.local/share/whisper/` |
| `HABBLAUD_DICTATION_LANGS` | `pt,en` | Languages dictation accepts, comma-separated |

## Agent sources

| Variable | Default | What for |
| --- | --- | --- |
| `HABBLAUD_CLAUDE_DIRS` | automatic | Claude Code account folders, comma-separated (replaces detection) |
| `HABBLAUD_CODEX` / `HABBLAUD_CODEX_DIRS` / `HABBLAUD_CODEX_BIN` | on / automatic / `codex` | Codex on or off (`0`), its folders, the binary for `codex queue` |
| `HABBLAUD_GENTLE_SHELL` / `HABBLAUD_GENTLE_SHELL_DIRS` | on / `~/.gentle-shell/agent` | Gentle Shell on or off and its `agent/` folders |
| `HABBLAUD_PI` | on | `0` turns the `habblaud-pi` extension off for a session |
| `HABBLAUD_AGY` / `HABBLAUD_AGY_BIN` / `HABBLAUD_AGYS_BIN` | on / from PATH / from PATH | Antigravity on or off, and the `agy` and `agys` executables |
| `HABBLAUD_GROK` / `HABBLAUD_GROK_DIRS` | on / `GROK_HOME` and `~/.grok*` | Grok on or off and its folders |
| `HABBLAUD_CURSOR` / `HABBLAUD_CURSOR_DIRS` | on / `~/.cursor` | Cursor on or off and its folders (each needs `projects/`) |
| `HABBLAUD_OPENCODE` / `HABBLAUD_OPENCODE_URL` / `HABBLAUD_OPENCODE_PASSWORD` | on / OpenCode's `service.json` / none | OpenCode on or off, its local service URL (must be this computer), and the service password (memory only) |
| `HABBLAUD_AGENT_HUB` | `auto` | `auto` reads Agent Hub when its data folder exists; `on` forces; `off` disables |

## Phone login (written by `npm run remote:setup`)

| Variable | Default | What for |
| --- | --- | --- |
| `HABBLAUD_REMOTE_USER` | none | Username for the remote port; with the hash it turns the port on |
| `HABBLAUD_REMOTE_PASSWORD_HASH` | none | scrypt hash of the password (plain `HABBLAUD_REMOTE_PASSWORD` is rejected) |
| `HABBLAUD_REMOTE_ALLOW` | `permissions` | `permissions`, `messages`, `terminal`, `spawn`, `demo`, `wallet` (comma-separated; `wallet` lets the phone spend your coins and is off by default) or `none` |
| `HABBLAUD_REMOTE_PORT` | `4748` (or `443`) | Remote port (in Docker, the published port) |
| `HABBLAUD_REMOTE_HOST` | `0.0.0.0` | Node mode: interface the remote port listens on |
| `HABBLAUD_REMOTE_NAME` | `habblaud` | mDNS name for `<name>.local` (setup writes `busybits`) |
| `HABBLAUD_REMOTE_DOMAIN` | none | Your own domain, added to the certificate and to allowed hosts |
| `HABBLAUD_REMOTE_TLS_DIR` | `~/.habblaud/remote-tls/server` | Folder with the server certificate (never the CA key) |
| `HABBLAUD_REMOTE_INSECURE_HTTP` | off | `1` forces plain HTTP on the remote port (insecure) |
| `HABBLAUD_REMOTE_BIND` / `HABBLAUD_REMOTE_HTTP_PORT` | `127.0.0.1` / none | Docker only: published interface and the port-80 redirect |

## Multiple machines

| Variable | Default | What for |
| --- | --- | --- |
| `HABBLAUD_SATELLITES` | off | `1` turns the **central** on (Tailscale-only listener). Not in Docker |
| `HABBLAUD_CENTRAL_PORT` | `4749` | The central listener's port |
| `HABBLAUD_CENTRAL_BIND` | Tailscale address | A specific IP (loopback or Tailscale); `0.0.0.0` and names are refused |
| `HABBLAUD_CENTRAL_NAME` | computer name | Name in the certificate and pairing text |
| `HABBLAUD_CENTRAL_RATE_LIMIT` | `250` | Requests per second per paired machine; `0` turns it off |
| `HABBLAUD_CENTRAL_URL` | none | `https://<central>:4749`: turns **satellite** mode on (printed by `busybits pair`) |
| `HABBLAUD_MACHINE_LABEL` | `Windows`, `WSL`, `macOS` or `Linux` | How this machine appears in the central office |

## Habblaud World (removed)

`HABBLAUD_WORLD`, `BUSYBITS_WORLD`, `HABBLAUD_WORLD_URL` and `HABBLAUD_WORLD_DEV` are ignored: the server logs one warning at startup if any is set. The old `world.json` and `world-last-uplink.json` in the data folder are no longer read and can be deleted by hand.

## Settings panel (the gear)

| Setting | Notes |
| --- | --- |
| Appearance › Office theme | Automatic, None, Christmas, Halloween ([[The Office]]) |
| Appearance › Outdoors | Automatic, Spring, Summer, Autumn, Winter: the season outside the building, also in wallpaper mode, on postcards and on the floors of shared buildings ([[The Office]]) |
| Character names, Activity bubbles, Movement | Always/Automatic/On pointing; All/Important/None; Calm/Normal/Lively |
| Day/night cycle, FPS limit, Battery saver, Pause when hidden | See [[The Office]] |
| Sounds, browser notifications | Off by default ([[Notifications]]) |
| Push notifications (browser) | [[Notifications]] |
| Phone alerts (ntfy) | [[Notifications]] |
| Daily summary (switch and hour) | One push a day with counts only, off by default ([[Notifications]]) |
| Language | Pin the interface language for this browser |
| Agents and sources › Team | The agents you pinned to a fixed name and role: edit or delete them (pin an agent from its details card; [[Floor Editor and My Office]]) |
| Characters › Default style, My avatar | Appearance for new agents, your own character and traits |
| My avatar › Pet | A cat or a dog (a miniature pinscher) in your office (off by default): kind, coat, name and name tag; teammates see it on your floor |
| Machines | Pairing codes, last seen, **Unpair** (Desvincular) ([[Multiple Machines]]) |
| Top bar › Money drawer (Economy, Achievements) and Work drawer (Leader notes); in Classic: the coin, trophy and bell buttons | Economy window, achievements, leaders' notes ([[Achievements and Economy]], [[Notifications]]) |
| Phone access | Sign out ([[Phone and Remote Access]]) |
| Buildings | Linked buildings ([[Buildings and Teammates]]) |
| Activity log | What others did on your office; filters and download ([[Security and Privacy]]) |
| Storage | Disk used, **Delete attachments now**, **Delete history older than today**, retention (below) |
| Demo mode, Getting started, About | Version, **Check now**, **Update now** |

**Storage:** shows disk use per category (timelapse history, attachments, stats, the rest) on this computer and on every paired
machine. The two delete buttons show the size they will free and ask for a second click; they only remove regular files strictly
inside the attachments or history folder and never follow symbolic links. Retention for attachments and for history is 1, 3, 7
(the default), 30 days, or never. Only this computer can delete.

## Command line

`busybits --help` lists everything; the commands:

| Command | What it does |
| --- | --- |
| `busybits setup [--service] [--port <n>] [--linger \| --no-linger] [--no-claude] [--no-pi] [--no-codex] [--grok] [--dry-run] [--ignore-node]` | Installs or updates the extensions and (with `--service`) the user service |
| `busybits doctor [--json]` | Guided diagnosis: checks Node, server, accounts, plugins, hooks, pty, pairing and clock |
| `busybits start` | Runs the server in the foreground |
| `busybits status` | Shows the install and service state |
| `busybits update [--check] [--rollback] [--to <version>] [--global]` | Updates, with verification |
| `busybits uninstall [--purge] [--dry-run]` | Removes extensions and services |
| `busybits pair [--pairing <text>] [--label <name>] [--pty \| --no-pty] [--codex-wait]` | Pairs this machine as a satellite |
| `busybits post --title <text> [--body] [--link] [--key] [--source]` | Leaves an item on your desk |
| `busybits task <add\|list\|show\|move\|done\|assign\|note\|edit\|comment\|ask\|reply\|nudge\|timer\|import\|export>` | The [[Task Board]] |
| `busybits notify "<text>" --kind <fyi\|review\|decision> [--task <id>] [--choice <text>]` | Leaves you a note in the bell ([[Notifications]]) |
| `busybits mcp` | Serves the board as MCP tools (stdio) |
| `busybits building <add\|list\|remove>` | Links to a building server |
| `busybits audit [--since <period>] [--json]` | Shows actions by anyone but you |
| `busybits --version` | Shows the version |

## Files Busybits keeps (data folder, `~/.habblaud`)

`names.json` (pinned characters), `rooms.json` (room names), `favorites.json` (custom rooms), `floor-layout.json` (arranged
rooms), `team.json` (your roster, if you made one), `finished.json` (marks you have seen), `recap.json` (when you were away and what was merged meanwhile, for [[The Office]]: 7 days at most), `pending.json` (sessions you marked as pending), `timeline/`, `stats/`,
`attachments/`, `usage/`, `audit/audit.log`, `ntfy.json`, `push.json`, `pulse.json` (daily summary switch, hour and last day), `look-salt` (a random secret that never leaves the machine),
`economy.json` and `economy-wallets.json` (coins), `personas.json` (agents' traits), `weekly/` (weekly reports), `leader-notes.json`, `buildings/`, `satellite/link.json`, `remote-tls/`, `central-tls/`, `world.json`, `updates.json`. Secrets are stored with
owner-only permissions (files `0600`, folders `0700`).
