# Guided install: add this machine as a satellite

Makes this machine (a second Linux box, WSL, or a Mac) send its agents to **one central office** on another machine. For a
Windows machine without WSL, see the note at the end.

## Before you start

- The **central** machine has Busybits running, `HABBLAUD_SATELLITES=1` in its env file, and [Tailscale](https://tailscale.com)
  up ([[Multiple Machines]] explains the central side).
- On the central, open **Settings › Machines › Generate pairing code**. The code is valid for 10 minutes and works once.
  **Do not paste it into the chat.** The prompt makes you type it yourself in your own terminal.
- This machine has Tailscale up, Node 24 and Busybits installed ([[Guided Install Basic]]).

## The prompt

Replace `<LABEL>` with the name this machine should have in the office (for example `WSL` or `Mac`) and `<CENTRAL NAME>` with
the central's Tailscale name (only used to check it is reachable).

```text
Add this machine as a Busybits satellite of my central office. Label for this machine: <LABEL>. The central's Tailscale name
is <CENTRAL NAME>. Follow these rules strictly:

RULES
- Use only the commands below. Do not invent flags.
- NEVER ask me to paste the pairing code or the pairing text (it starts with "busybits-pair:1:") into this chat, and never print
  it, log it, put it in a command argument, or write it to a file. I will type it myself in my own terminal.
- Never print the contents of ~/.config/habblaud/env or ~/.habblaud/satellite/link.json.
- Ask me before restarting any service and before editing any file outside ~/.busybits, ~/.habblaud and ~/.config/habblaud.
  Wait for my yes.
- If a command fails, show me the one error line and stop.

STEPS
1. Check prerequisites and report each: `node --version` (needs 24), `tailscale status` (this machine must be connected) and
   `npx busybits status` (Busybits installed). If any fails, stop and tell me what to fix.
2. Check the central is reachable over Tailscale: `tailscale ping -c 1 <CENTRAL NAME>`. If it fails, stop and tell me.
3. Tell me to open Settings > Machines > Generate pairing code on the central, and then to run this in MY OWN terminal on this
   machine, not through you (in Claude Code I can type the line below with a leading "!"):
       busybits pair --label <LABEL>
   and paste the code at the masked prompt (nothing is shown as I type). Say I can also run it as
   `echo "<pairing text>" | busybits pair --label <LABEL>` but that puts the code in my shell history unless my shell ignores
   commands that start with a space. Then wait until I tell you it finished. Do not run `busybits pair` yourself.
4. The command prints two variables, HABBLAUD_CENTRAL_URL and HABBLAUD_MACHINE_LABEL. Ask me to tell you the HABBLAUD_CENTRAL_URL
   value it printed (the URL is not secret; do not ask for anything else). Then add both lines to ~/.config/habblaud/env,
   replacing any existing line with the same key (never duplicate):
       sed -i '/^HABBLAUD_CENTRAL_URL=/d;/^HABBLAUD_MACHINE_LABEL=/d' ~/.config/habblaud/env
       printf 'HABBLAUD_CENTRAL_URL=%s\nHABBLAUD_MACHINE_LABEL=%s\n' '<URL I gave you>' '<LABEL>' >> ~/.config/habblaud/env
   (create the file first with `mkdir -p ~/.config/habblaud && touch ~/.config/habblaud/env` if it does not exist; on macOS use
   `sed -i ''`).
5. Ask me before restarting. Then restart this machine's Busybits: `systemctl --user restart busybits` (Linux/WSL) or
   `launchctl kickstart -k gui/$UID/com.busybits.server` (macOS). If it runs by hand, tell me to stop and start it again.
6. Verify and report what you saw:
   - `curl -s http://127.0.0.1:4747/api/health` returns "ok":true.
   - `grep -c '^HABBLAUD_CENTRAL_URL=' ~/.config/habblaud/env` prints 1 (count only, do not print the line).
   - Tell me to look at the central: Settings > Machines should list <LABEL> as online with a last-seen time (it says "never connected" if it never reached the central), and this machine's agents should appear
     in the central office with the <LABEL> chip.
7. Remind me of the limits that matter: a machine shows offline after about 30 seconds without news, a WSL that Windows put to
   sleep shows offline until I open a WSL terminal, and New agent and takeover on a satellite need HABBLAUD_PTY=1 in this
   machine's env file. Pairing asks about this: `busybits pair` (and `install-satellite.ps1`) now ask *allow the central to
   open terminals and start agents on this machine?* with **yes** suggested (Enter = yes), which writes `HABBLAUD_PTY=1` for
   you; answering no leaves it off. A piped, non-interactive pairing does not ask — pass `--pty` / `--no-pty` (`-Pty` /
   `-NoPty` on Windows) to decide, and without a flag it stays off. If HABBLAUD_PTY is already set, pairing leaves it alone.
   Do not turn it on unless I ask.
8. Tell me how to undo it later, from the central only: Settings > Machines > Unpair on that machine's row (confirm the question on the row). Its token stops working at once, it disappears from the office, and it must be paired again to come back; nothing is changed on this machine. Do not do it for me.
```

## Undoing it

On the central, **Settings › Machines › Unpair** (Desvincular) on the machine's row removes it at once; pair it again to bring it back.
See [[Multiple Machines]].

## Windows without WSL

The satellite installer is a PowerShell script in a clone of the repository (it is not in the npm package). Run it yourself,
with the pairing text piped or typed at the masked prompt:

```powershell
"busybits-pair:1:https://..." | .\scripts\windows\install-satellite.ps1 -Label Windows
```

A **tray launcher with autostart** is coming soon: [[Guided Install Windows Tray]].

## If something goes wrong

Pairing text expired (10 minutes) or already used: generate a new one. Five wrong codes lock pairing across the tailnet for up
to 300 seconds. More in [[Troubleshooting and FAQ]].
