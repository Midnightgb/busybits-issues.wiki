# Guided install: more agent tools (Grok, Cursor, OpenCode)

All sources are on by default and need nothing installed except where noted below. This prompt checks what is on the machine,
enables what you choose and verifies each one shows up.

| Tool | What the prompt does |
| --- | --- |
| Grok | Optionally installs the live hook (`busybits setup --grok`) |
| Cursor | Checks Cursor's data folder exists; nothing to install |
| OpenCode | Starts nothing without asking; sets the service address in the env file |

## The prompt

```text
Enable the Grok, Cursor and OpenCode sources of Busybits on this machine. Follow these rules strictly:

RULES
- Use only the commands below. Do not invent flags or environment variables.
- Never print or paste secrets (tokens, passwords, API keys, auth.json or config.toml contents, or the whole env file). Do not
  open any tool's credentials or settings files.
- Ask me before: starting a long-running process, creating or restarting a service, or editing any file outside ~/.busybits,
  ~/.habblaud and ~/.config/habblaud. Wait for my yes each time.
- If a command fails, show me the one error line and stop.

STEPS
1. Confirm Busybits is running: `curl -s http://127.0.0.1:4747/api/health` must return JSON with "ok":true. If not, stop and
   tell me to install it first (https://github.com/Midnightgb/busybits-issues/wiki/Guided-Install-Basic).
2. Ask me which of Grok, Cursor and OpenCode I use. Only do the steps for those.
3. Grok (only if I use it):
   - Check the folder exists, listing names only: `ls -d ~/.grok* "$GROK_HOME" 2>/dev/null`.
   - Busybits already reads it. Ask me: "Also install the optional live hook so status changes are instant?" If yes run
     `npx busybits setup --grok`. It writes only <GROK_HOME>/hooks/habblaud.json with a backup of any older Busybits file.
4. Cursor (only if I use it):
   - Check `ls -d ~/.cursor/projects` exists. Busybits already reads `~/.cursor/projects/*/agent-transcripts/`. Nothing to install.
     If the folder is somewhere else, ask me for it and add `HABBLAUD_CURSOR_DIRS=<folder>` to ~/.config/habblaud/env,
     replacing any existing HABBLAUD_CURSOR_DIRS line instead of adding a duplicate.
5. OpenCode (only if I use it):
   - Busybits reads OpenCode through its local service, which must be running. Ask me: "Is `opencode serve --port 4096` (or
     `opencode --port 4096`) already running? If not, may I start `opencode serve --port 4096` in the background?" Wait.
   - Add `HABBLAUD_OPENCODE_URL=http://127.0.0.1:4096` to ~/.config/habblaud/env (replace an existing line, never duplicate).
     If I protected the service with a password, tell me to add HABBLAUD_OPENCODE_PASSWORD to that file myself; do not ask me
     to paste the password here.
6. If you changed the env file, ask me before restarting, then restart: `systemctl --user restart busybits` on Linux, or
   `launchctl kickstart -k gui/$UID/com.busybits.server` on macOS. If Busybits runs by hand, tell me to restart it.
7. Verify, and report what you saw:
   - `curl -s http://127.0.0.1:4747/api/health` and show only the `sources` part.
   - Tell me to open a session of each tool in a project; its character should arrive in that project's room with the tool's
     tag (Grok, Cursor or OpenCode). OpenCode keeps looking every 15 seconds until the service is found.
8. Summarize what changed and how to turn each source off: HABBLAUD_GROK=0, HABBLAUD_CURSOR=0, HABBLAUD_OPENCODE=0.
```

## Notes

These three sources are **read-only**: they show up and can be read in the terminal view, but cannot receive messages,
permission answers or New agent through Busybits. Details per tool: [[Agents and Sources]].
