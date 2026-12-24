# Troubleshooting and FAQ

> Commands here are for a packaged (npm) install. From a clone, the same steps are `npm run setup`, `npm run mod:install`,
> `npm run codex:install`, `npm run pi:install`, `npm run mod:status`, `npm run satellite:pair` and `npm start`. Docker, the
> Codex bridge and the phone login setup exist only in a clone.

**First check, always:**

```bash
busybits doctor
busybits status
curl -s http://127.0.0.1:4747/api/health
journalctl --user -u busybits -n 80      # the service log on Linux
```

## Guided diagnosis (`busybits doctor`)

`busybits doctor` runs a guided diagnosis of the entire Busybits installation. It inspects nine essential components and outputs a single line per check (`OK`, `WARN`, or `ERROR`) with a concise reason and the exact fix command:

1. **Node**: checks the running Node version against engine requirements (Node 24 or newer).
2. **Server**: checks if Busybits is reachable on its resolved port (`server.json` or `HABBLAUD_PORT`) and responds to `/api/health`.
3. **Accounts**: discovers configured accounts for Claude Code, Codex, Grok, agy, and Cursor.
4. **Claude Code plugins**: verifies that the Busybits plugins (`busybits-mod`, `busybits-permissions`, `busybits-messages`, `busybits-tasks`) are installed, enabled, and up-to-date with this package's version.
5. **Codex / Grok hooks**: checks that the event hooks in Codex (`hooks.json`) and Grok are present and properly configured.
6. **node-pty**: verifies that the native interactive pseudo-terminal addon is loadable.
7. **Satellite pairing**: checks if satellite pairing is configured (`link.json`) and verifies reachability of the central server.
8. **Clock skew**: when paired as a satellite, compares local machine time against the central server's HTTP `Date` header (issues a `WARN` if skew exceeds 60 seconds).
9. **GitHub CLI (`gh`)**: verifies that `gh` is installed on the system and authenticated (`gh auth status`; issues a `WARN` only).

Use `--json` to output machine-readable JSON:

```bash
busybits doctor --json
```

It exits with code 0 when all checks pass or only warnings are reported, and code 1 when any error is detected.


`/api/health` shows the version, whether the terminal, answering and messages are on, each source and each account's usage state.

## The office is empty

Only **open** sessions show up. Check one is running and the account was detected at `http://localhost:4747/api/health`. If
your account folders are elsewhere, set `HABBLAUD_CLAUDE_DIRS=/path/account1,/path/account2` in the env file
([[Settings Reference]]). For other tools see [[Agents and Sources]] (Cursor and OpenCode, for example, have their own rules).

A session of Antigravity, Cursor, Gentle Shell, Agent Hub or OpenCode can take up to 10 to 15 seconds to appear when the server
was resting (no live agents and nobody looking): those tools have no file event that wakes it. Opening the office wakes it at
once. `/api/health` shows `rest.resting`; `HABBLAUD_REST=0` turns rest off ([[The Office]]).

## Usage shows "no data" or "outdated"

Run `busybits setup` and check with `busybits status`. Numbers arrive after the next reply in an open session of that account;
in a session opened before the install run `/reload-plugins`. A **—** instead of a percentage means the window has
reset since the last collection. On Claude Code older than 2.1.287 the statusline tap exists only in a clone
(`npm run usage:install`).

## The mod does not load in a session

`busybits status` shows the Claude Code version (the mod needs 2.1.287 or newer) and, per account, whether the plugins are
installed and enabled. In a session opened before the install run `/reload-plugins`; `/plugin` shows the loaded mods. Mods do
not run with `"disableAllHooks": true` in the account's `settings.json` or with `claude --safe-mode`.

## "Port 4747 is already in use"

Another Busybits is running (often the service itself, or a `busybits start` in a terminal). Stop it
(`systemctl --user stop busybits`, or Ctrl+C) or change the port: `set_env HABBLAUD_PORT 4848 && systemctl --user restart
busybits` (the helper is in [[Settings Reference]]).

## My agents do not reach Busybits (no messages, no permission answers)

When Busybits listens on a port other than 4747 (`HABBLAUD_PORT` in the env file) and a plugin of an older version still looks
at 4747, the session registers with whatever answers there. Run `busybits status`: it shows the port Busybits is on and
whether something that is not Busybits holds the other one. Then `busybits setup` (updates the plugins) and run `/reload-plugins` in the open sessions.
Plugins of this version find the port by themselves; see "Which port the plugins and the CLI use" in [[Settings Reference]].

## It does not open on my phone

Check `HABBLAUD_HOST=0.0.0.0` is in the env file and you restarted, that the phone is on the same Wi-Fi and that the firewall
allows port 4747. By IP it works at once; to use a name add `HABBLAUD_ALLOWED_HOSTS`. See [[Phone and Remote Access]].

## The terminal does not open

The terminal exists only with Busybits reachable only from this computer. Check the env file has no `HABBLAUD_HOST=0.0.0.0`,
`HABBLAUD_TERMINAL=0` or `HABBLAUD_PTY=0`, and open it through `http://localhost:4747` (an IP or a name from
`HABBLAUD_ALLOWED_HOSTS` is refused). The service log says whether the terminal is on and, if not, why. On Linux without build
tools `node-pty` may be missing: the app says so in one line and **New agent** still works.

## The permission request or question does not show up in the office

`busybits status` says, per account, whether the `busybits-permissions` plugin is installed and enabled (and whether an old
hook was left alongside, which would make two answer). The request is only diverted with some Busybits page open through
`http://localhost` and with the terminal on. Sessions opened before the install load the plugin with `/reload-plugins`. For
agent questions the plugin must be 0.6.0 or newer: run `busybits setup` after updating.

## Codex does not show up (or shows up late)

The service log says how many Codex accounts were found; if none, set `HABBLAUD_CODEX_DIRS`. Without hooks Codex shows up
through its files, written only after each step: run `busybits setup`, **approve the hooks in `/hooks` inside Codex**, and check
with `busybits status`. A freshly opened CLI session appears with its **first message**.

## The message box does not show up (or stays queued)

The box shows only for main agents whose session has the `busybits-messages` plugin connected: `busybits status`, then
`/reload-plugins` in sessions opened before the install. Messages follow the terminal's safeguard and
`HABBLAUD_MENSAGENS=0` turns them off. A message that stays queued and fails with "the session didn't fetch the message" means
the session stopped asking Busybits (it closed, or the plugin was turned off).

## A machine shows offline

Windows shuts an idle WSL down: open a WSL terminal, or see the keep-awake tips in [[Multiple Machines]]. Otherwise check
`busybits status` on that machine and that Tailscale is up on both. **Settings › Machines** shows when each machine was last seen
("never connected" if it never reached the central). A machine you no longer want: press **Unpair** on its row; it must be paired again
to come back ([[Multiple Machines]]).

## My coins or achievements look wrong

- **Coins differ between machines:** with a building-server account that supports the wallet, the account is the wallet; otherwise each
  computer has its own (`economy.json`). `HABBLAUD_ECONOMY_BACKEND=local` forces the local one ([[Achievements and Economy]]).
- **The "New" dot on a badge keeps showing or is gone:** which badges you have seen is remembered in this browser only.
- **I cannot buy a room or its furniture:** they are shared goals, not shop items. Start a collection and chip in; with a building account that runs pools there is also **Buy now** ([[Shared Goals and Pools]]).
- **A chip-in, a pool operation or a casino play says it is confirming or pending:** the building did not answer. Nothing is sent again by itself; press **Verificar** to ask again or **Descartar** to drop it ([[Shared Goals and Pools]], [[Casino]]).
- **Chip in says it does not work with the building account yet:** the building does not take spending yet. Nothing is wrong on your side; the local pool and Swap still work.

## The weekly report is missing a machine

The central waits up to 5 minutes after a start for every linked machine, and holds a week up to 24 hours for an offline one; after
that the page names the missing machine ([[Weekly Report]]).

## In Docker

- A closed session stays in the office: Claude Code was force-quit without deleting its own entry (Docker cannot check the
  process). With Node (`npm start`) Busybits checks processes and this does not happen.
- An account outside `/Users` does not show: Docker Desktop shares only some Mac folders; add it in *Settings › Resources ›
  File sharing*.
- Start from scratch: `npm run docker:down`, `docker volume rm habblaud_habblaud-data` (deletes the saved names), then
  `npm run docker:up`.

## FAQ

**Does Busybits send my code or conversations anywhere?** No. See [[Security and Privacy]].

**Does it work without Claude Code?** Yes, for the other tools ([[Agents and Sources]]), or in demo mode.

**Can I use it on Windows?** Through WSL, or as a satellite of a central office ([[Multiple Machines]]).

**Do the agents change because of the social life or the coins?** No; it is only a show ([[Social Life]], [[Achievements and Economy]]).

**How do I update or go back?** `busybits update` and `busybits update --rollback` ([[Getting Started]]).

**Where do I report a bug?** [busybits-issues](https://github.com/Midnightgb/busybits-issues/issues): include your version and
OS and redact paths, chat text and tokens first.

**Disclaimer:** Busybits is independent and not affiliated with, sponsored or endorsed by Anthropic. "Claude" and "Claude Code"
are trademarks of Anthropic. It reads local files in formats that are not documented and may change: after a tool update,
Busybits may stop working fully or partially until adjusted.
