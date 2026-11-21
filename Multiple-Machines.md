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

`busybits setup`, `update` and `uninstall` refuse to run natively on Windows. Use the satellite installer, from a clone of
the repository (the `.ps1` scripts are not in the npm package). In PowerShell, in the checkout, with Node 24:

```powershell
"busybits-pair:1:https://..." | .\scripts\windows\install-satellite.ps1 -Label Windows
```

It installs and builds, pairs (piping, or a masked prompt when nothing is piped), writes the env file and registers a Task
Scheduler task at logon (no admin rights) that restarts the satellite after a crash (5 s, backing off to 60 s) and logs each
restart to `%USERPROFILE%\.habblaud\satellite-restarts.log`. Start it with `Start-ScheduledTask -TaskName 'Busybits
satellite'`. `-DryRun` prints every step and changes nothing; `scripts\windows\uninstall-satellite.ps1` removes the task.
Options: `-Label`, `-Port`, `-DryRun` (and `-Pairing` for CI only).

A **tray launcher with autostart** for Windows is **coming soon** (in development, not released yet).

## What works on a remote machine

- Live agents in their rooms, messages (with images), permission requests, agent details, terminal and transcript view,
  session history, deliveries, day stats, the timelapse and usage meters.
- **Taking over a terminal and ending a session** work on a satellite that runs with `HABBLAUD_PTY=1` (a paired machine does
  not get the local default).
- **New agent on another machine:** once a machine is paired, the New agent dialog starts with a **Machine** selector (hidden
  when nothing is paired). The dialog then shows **that machine's** projects, installed tools, models and destinations. The
  satellite checks everything again and runs its **own** New agent code. It needs `HABBLAUD_PTY=1` on the satellite and New
  agent on at the central. **Attach** works too (images and allowed documents, up to 8 files, 15 MB each, 32 MB in total).
  Not yet: the folder picker has no browse button for another machine; type the path.

## Limits and behavior

- A machine shows as **offline** after 30 s without news and is **hidden** after 10 min; its agents leave the list meanwhile.
- A message to an offline machine fails (at once if the central already shows it offline, otherwise after up to 60 s) and keeps
  the text you typed.
- At most 4 buffered reads and 4 remote terminals run per machine at a time. Merged lists can be **partial** for a moment when
  a machine is slow; the page says so.
- The timelapse records remote agents only while the central is up.
- Error messages from a satellite arrive in that satellite's language.

## Security

- The central listens only on its Tailscale address, over TLS with its own CA (never the phone's CA). The satellite **pins**
  that CA at pairing.
- Tokens are stored **hashed** on the central. **Settings › Machines › Revoke** takes effect at once; re-pair to bring a
  machine back.
- Generating codes and revoking are local-only: they never work through the phone's remote port.
- Pairing attempts share **one** lockout across the whole tailnet (5 wrong codes, then a wait of up to 300 s), so anyone on
  your tailnet can delay a pairing but cannot pair without a valid code.
- Whoever can use New agent on the central can start an agent on every machine that opted in: pair only machines you control.

## Deploying to your own machines (from a clone)

With a central plus paired machines, `npm run deploy` updates all of them from `main` over ssh (build, restart the user
service, check `/api/health`, then push). Copy `deploy.config.example.json` to `deploy.config.json` (gitignored), then
`npm run deploy -- --dry-run`, `npm run deploy` or `npm run deploy -- --only laptop --no-push`. It refuses unless you are on
`main` with a clean tree.

Step by step with an AI agent: [[Guided Install Satellite]].
