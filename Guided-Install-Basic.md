# Guided install: Busybits with npm

Installs Busybits on this machine from npm, optionally as an always-on user service, and checks it is running.

## What you get

The office at <http://localhost:4747>, with the Claude Code mod, the Pi extension and the Codex hooks installed for the tools
that are present (see [[Getting Started]]). The coin economy (your wallet, the agents' wallets, shared goals and the casino) needs no
setup: it starts with a local wallet on this computer ([[How the Economy Works]]).

## The prompt

```text
Install Busybits on this machine with npm and start it. Follow these rules strictly:

RULES
- Use only the commands below. Do not invent flags.
- Never print or paste secrets (tokens, passwords, pairing or link codes, or the contents of ~/.config/habblaud/env).
- Ask me before creating or changing any service (systemd user unit or macOS LaunchAgent) and before editing any file
  outside ~/.busybits, ~/.habblaud and ~/.config/habblaud. Wait for my yes.
- If a command fails, show me the one error line and stop. Do not try workarounds.

STEPS
1. Check the platform and Node: run `uname -s` and `node --version`. Node must be 24 or newer. If it is
   older or missing, stop and tell me how to get it with nvm (`nvm install 24 && nvm use 24`); do not install it yourself.
2. Show me what would happen, changing nothing: `npx busybits setup --dry-run`. Summarize it in three lines.
3. Ask me: "Install Busybits as an always-on user service (it restarts with your login), or only run it by hand?" Wait.
4. If I said service: run `npx busybits setup --service`.
   If I said by hand: run `npx busybits setup`, then start it in the background with `nohup npx busybits start > /tmp/busybits.log 2>&1 &`
   and tell me it will stop when this terminal's session ends.
   If Windows is the platform, stop: Windows is not supported natively. Tell me to use WSL or the satellite install
   (https://github.com/Midnightgb/busybits-issues/wiki/Multiple-Machines).
5. Verify, and report what you saw for each:
   - `curl -s http://127.0.0.1:4747/api/health` returns JSON with `"ok":true` and a `version`.
   - `npx busybits status` shows the Node check passed and, if I chose the service, the service as installed.
   - On Linux with the service: `systemctl --user is-active busybits` prints `active`.
6. Tell me to open http://localhost:4747, and that opening Claude Code (or another supported agent) in any project will make a
   character arrive. Add one line: the coin button next to the trophy opens the Economy window;
   my coins stay on this computer until I link a building account. Add one more line: the person at the reception desk
   gives a tour on foot in five stops (walk to the desk and press E, or Help, Getting started, Take the tour). If an agent session was already open before the install, tell me to run /reload-plugins in it.
7. Finish with a short summary: what was installed, what is running, the URL, and the commands to check status
   (`busybits status`), update (`busybits update`) and remove (`busybits uninstall`).
```

## What the agent will do

Checks Node, shows a dry run, asks about the service, runs `busybits setup` (with `--service` if you agreed), and verifies
with `/api/health` and `busybits status`. Nothing leaves your computer.

## If something goes wrong

See [[Troubleshooting and FAQ]]. Typical: port 4747 busy (change it with `--port <n>` on setup), or Node too old.
