# Guided install: Claude Code mod and usage

Installs the Busybits mod for Claude Code, which gives you live 5-hour and weekly usage, a line in the terminal when another
session needs you, and (through its plugins) answering permissions, sending messages and the task board from the office.

## Before you start

Busybits itself should be installed ([[Guided Install Basic]]). The mod needs **Claude Code 2.1.287 or newer**. Older Claude
Code can only use the legacy statusline tap, which exists in a clone of the repository (the prompt handles that).

## The prompt

```text
Install the Busybits mod and live usage for Claude Code on this machine. Follow these rules strictly:

RULES
- Use only the commands below. Do not invent flags.
- Never print or paste secrets (tokens, passwords, or the contents of any settings.json or the env file).
- Ask me before editing any file outside ~/.busybits, ~/.habblaud and ~/.config/habblaud, and before restarting any service.
  Wait for my yes. (The installer edits Claude Code settings only through `claude plugin`, with a backup.)
- If a command fails, show me the one error line and stop.

STEPS
1. Check Claude Code: run `claude --version`. If `claude` is missing, stop and tell me to install Claude Code first.
2. If the version is 2.1.287 or newer, go to step 3. If it is older, stop and explain: the mod needs 2.1.287+, so either
   update Claude Code (`claude update` or your usual way) and rerun this prompt, or use the legacy statusline tap, which
   needs a clone of the Busybits repo and `npm run usage:install` (ask me for the clone path before doing that).
3. Show what setup would do for Claude Code without changing anything: `npx busybits setup --dry-run`.
4. Ask me: "Install the mod with all plugins (usage, permissions, messages, tasks)?" Wait for my yes.
5. Run `npx busybits setup`. (Add `--no-pi --no-codex` only if I told you I want Claude Code alone.)
6. Verify and report what you saw:
   - `npx busybits status`: for each Claude Code account it lists the marketplace and the plugins as installed and enabled.
   - `curl -s http://127.0.0.1:4747/api/health` shows `"ok":true` and, under `accounts`, each account with a usage status.
7. Tell me what to do next: in any Claude Code session that was open before the install, run /reload-plugins (or reopen it).
   The usage numbers appear in the Busybits top bar after that account's next reply. In a session, `/plugin` shows the
   loaded mods.
8. Summarize what is installed and how to undo it: `busybits uninstall`.
```

## What you get after

- Live usage per account in the top bar, and the `/busybits` command in Claude Code.
- **Approve and deny** buttons for permission requests and answers to agent questions ([[Terminal and Chat View]]).
- A message box per agent, and the [[Task Board]] as tools for agents.

To keep the plugins that act on your sessions off, see the caveat in [[Security and Privacy]].
