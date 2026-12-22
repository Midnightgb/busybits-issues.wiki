# Multiple machines

Run Busybits on several computers (say a Mac, a Windows PC and WSL) and see every agent in **one** office. One machine is the
**central** (the office you open); the others are **satellites** that send their agents to it. Both modes are off by default
and are not available in Docker. With one machine nothing changes.

![A paired machine that went offline: the office shows a notice and keeps the last known state](images/machines.png)

## Turn it on

**Requirements:** [Tailscale](https://tailscale.com) on every machine, and Node 24 on the satellites.

**1. Turn the central on.** Add `HABBLAUD_SATELLITES=1` to `~/.config/habblaud/env` and restart Busybits. It starts a second
listener on the machine's **Tailscale address only**, port `4749` (`HABBLAUD_CENTRAL_PORT`), with its own CA in
`~/.habblaud/central-tls`. Without a Tailscale address it does not listen (and says so in the log).

**2. Pair each satellite.** On the central open **Settings › Machines › Generate pairing code**. The text
(`busybits-pair:1:...`) is shown **once**, is valid for 10 minutes and works for one machine. On the satellite, paste it
through standard input (it stays out of `ps` and your shell history):

```bash
echo "busybits-pair:1:https://..." | busybits pair --label Mac --codex-wait
```

`busybits pair` with nothing piped asks for it with a masked prompt. `--pairing <text>` also works but is visible in the
process list: CI only. The command checks the central's CA fingerprint **before** sending the code, saves the token and the
CA to `~/.habblaud/satellite/link.json` (owner only) and prints two variables: `HABBLAUD_CENTRAL_URL` and
`HABBLAUD_MACHINE_LABEL`. Put them in `~/.config/habblaud/env` and **restart the satellite's Busybits**. With `--codex-wait`
the Codex hooks wait 120 seconds for your answer instead of 25 (changing this asks you to approve the hooks again in `/hooks`).

**From the desktop app.** The tray menu of the [[desktop app|Getting Started]] has **Pair with another machine...**: paste the pairing text, name the machine and press **Pair**. It runs the same pairing (the central's CA is checked against the fingerprint before the code is sent) and adds `HABBLAUD_CENTRAL_URL` and `HABBLAUD_MACHINE_LABEL` to your user env file unless they are already there. Quit the app from the tray and open it again for the link to start.

## Unpair a machine

**Settings › Machines** lists every paired machine with its state and **when it was last seen** ("never connected" if it never reached
the central). The **Unpair** button on a row (**Desvincular** in Portuguese) asks "Unpair <name>? It will stop showing in the office and
must be paired again to come back." on the row; once you confirm, the machine disappears from the list and the office and **its token
stops working at once**. To bring it back, generate a new pairing code and pair it again. Nothing is touched on the machine itself: its
data stays there. Like pairing, it only works on the computer running the central, never through the phone's remote port.

## WSL

Pair as above, then add `HABBLAUD_CENTRAL_URL=<printed url>` and `HABBLAUD_MACHINE_LABEL=WSL` to
`~/.config/habblaud/env` (the file `busybits.service` already reads) and run `systemctl --user restart busybits.service`.

**A WSL that goes quiet.** Windows shuts the WSL VM down silently when idle, and the central marks the machine offline after
about 30 seconds. The office shows "<machine> went offline" (after 60 s) and "<machine> is back", the machine chip shows how
long ago it was last seen, and anything aimed at it fails with "<machine> is offline (last seen X ago)". To wake it, open a
WSL terminal. To keep it up (Busybits changes nothing for you), leave a process running (for example a Windows scheduled task
at logon that runs `wsl.exe -d <distro> --exec sleep infinity`) or set `vmIdleTimeout` in the `[wsl2]` section of
`%UserProfile%\.wslconfig` and run `wsl --shutdown` once.

## Windows

On Windows `busybits update` does not run natively, and `busybits setup`, `status` and `uninstall` only handle the agent
extensions (see below), not a service. To run the satellite as a Task Scheduler task, use the satellite installer, from a clone of
the repository (the `.ps1` scripts are not in the npm package). In PowerShell, in the checkout, with Node 24:

```powershell
"busybits-pair:1:https://..." | .\scripts\windows\install-satellite.ps1 -Label Windows
```

It installs and builds, pairs (piping, or a masked prompt when nothing is piped), writes the env file and registers a Task
Scheduler task at logon (no admin rights) that restarts the satellite after a crash (5 s, backing off to 60 s) and logs each
restart to `%USERPROFILE%\.habblaud\satellite-restarts.log`. Start it with `Start-ScheduledTask -TaskName 'Busybits
satellite'`. `-DryRun` prints every step and changes nothing; `scripts\windows\uninstall-satellite.ps1` removes the task.
Options: `-Label`, `-Port`, `-DryRun` (and `-Pairing` for CI only).

**A custom port on Windows.** If the server listens on a port other than `4747` (for example `HABBLAUD_PORT=4750` in
`%USERPROFILE%\.config\habblaud\env`, the file the server and the tray read), the plugins and hooks installed by `busybits
setup` find it on their own: the server writes the port it is on to `%USERPROFILE%\.habblaud\server.json`, and they fall back to
the env file. Nothing has to be exported in the Claude Code environment. Sessions already open keep the port they started
with until Busybits stops answering. Plugins from an older version only look at `HABBLAUD_PORT` in the environment and at
`4747`: run `busybits setup` and `/reload-plugins` in the open sessions, and `busybits status` tells you when that applies. See "Which port the
plugins and the CLI use" in [[Settings Reference]].

**Messages and permissions on Windows agents.** A paired Windows machine shows its Claude Code sessions in the central office,
but you can only message them and answer their permission requests once the Claude Code plugins are installed on that
machine. With an npm install (`npm i -g busybits`, no clone) run, in PowerShell on the Windows machine:

```powershell
busybits setup        # Claude Code plugins, Codex hooks and Pi extension (--no-claude, --no-codex, --no-pi to skip one)
busybits status       # confirms which are installed
```

Then open new Claude Code sessions. `busybits setup --windows-tray` does the same and also adds the tray launcher
([[Guided Install Windows Tray]]), which can start the server with Windows (`--autostart`).

## What works on a remote machine

- Live agents in their rooms, messages (with images), permission requests, agent details, terminal and transcript view,
  session history, deliveries, day stats, the timelapse and usage meters.
- **Taking over a terminal and ending a session** work on a satellite that runs with `HABBLAUD_PTY=1` (a paired machine does
  not get the local default). Pairing asks about this: it offers to let the central open terminals and start agents on the
  machine, with **yes** as the suggested answer (Enter = yes), and a yes writes `HABBLAUD_PTY=1` for you; a non-interactive
  pairing uses `--pty` / `--no-pty` (`-Pty` / `-NoPty` on Windows) and otherwise stays off. When a satellite reports the
  terminal off, the agent's terminal header in the office says so and names the fix (*Terminal is off on <machine>: run
  `busybits setup` there, or set HABBLAUD_PTY=1*) instead of just hiding the **End** and **Take over** buttons. Ending a
  session that the satellite opened in herdr (New agent or Resume) also closes the herdr pane the satellite created for it,
  and the tab with it when it was the only pane: the central relays only the agent id and the satellite closes its own pane,
  with the same guards as on the central (only panes Busybits created, never one opened by hand, never on a natural finish or
  offline; a herdr that cannot be reached only logs a warning and the end still succeeds).
- **New agent on another machine:** once a machine is paired, the New agent dialog starts with a **Machine** selector (hidden
  when nothing is paired). The dialog then shows **that machine's** projects, installed tools, models and destinations. The
  satellite checks everything again and runs its **own** New agent code. It needs `HABBLAUD_PTY=1` on the satellite and New
  agent on at the central. **Attach** works too (images and allowed documents, up to 8 files, 15 MB each, 32 MB in total).
  You can also **browse that machine's folders** instead of only typing the path: the central asks the satellite for one
  folder's subdirectories over the same authenticated read channel (`GET /api/spawn/folders/browse`, in `READ_ALLOW`), with
  the same limits as the local browser (directories only, no file contents, bounded, hidden folders marked) and the same
  owner-only gate. The central validates and bounds the satellite's answer before showing it; a malformed answer is dropped.

## Limits and behavior

- A machine shows as **offline** after 30 s without news and is **hidden** after 10 min; its agents leave the list meanwhile.
- A message to an offline machine fails (at once if the central already shows it offline, otherwise after up to 60 s) and keeps
  the text you typed.
- At most 4 buffered reads and 4 remote terminals run per machine at a time. Merged lists can be **partial** for a moment when
  a machine is slow; the page says so.
- The timelapse records remote agents only while the central is up.
- The [[Weekly Report]] is built by the central and adds up its own days and every linked machine's; its **By machine** section shows
  each machine's hours, tokens and cost.
- A satellite running in **demo mode** keeps its demo agents, rooms, accounts and feed to itself: they never show on the central and
  never unlock achievements.
- With a building-server account that supports the wallet, your coins follow the account, so the same coins show on every machine you
  link ([[Achievements and Economy]]).
- Error messages from a satellite arrive in that satellite's language.

## Security

- The central listens only on its Tailscale address, over TLS with its own CA (never the phone's CA). The satellite **pins**
  that CA at pairing.
- Tokens are stored **hashed** on the central. **Settings › Machines › Unpair** takes effect at once; re-pair to bring a
  machine back.
- Generating codes and unpairing are local-only: they never work through the phone's remote port.
- Pairing attempts share **one** lockout across the whole tailnet (5 wrong codes, then a wait of up to 300 s), so anyone on
  your tailnet can delay a pairing but cannot pair without a valid code.
- Whoever can use New agent on the central can start an agent on every machine that opted in: pair only machines you control.

## Deploying to your own machines (from a clone)

With a central plus paired machines, `npm run deploy` updates all of them from `main` over ssh (build, restart the user
service, check `/api/health`, then push). Copy `deploy.config.example.json` to `deploy.config.json` (gitignored), then
`npm run deploy -- --dry-run`, `npm run deploy` or `npm run deploy -- --only laptop --no-push`. It refuses unless you are on
`main` with a clean tree.

Step by step with an AI agent: [[Guided Install Satellite]].
