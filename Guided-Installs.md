# Guided installs

Copy-paste **prompts** for an AI coding agent (Claude Code, Codex, or any agent that can run shell commands). You paste one
into the agent, and it runs the exact commands, checks the result and reports back. You do not need to know the commands.

## How to use

1. Open your coding agent in a terminal on the machine you want to set up.
2. Open the page for what you want (list below) and click the copy button on the prompt block.
3. Replace anything in `<ANGLE BRACKETS>` with your own value, then paste the prompt into the agent.
4. Answer when it asks for permission. It will stop and ask before it touches a service or edits anything outside Busybits'
   own folders.

## What every prompt guarantees

Each prompt carries the same safety rules, so a pasted prompt is safe on its own:

- It uses **only commands that exist** in the real Busybits CLI (checked against `busybits --help`).
- It **never prints or pastes a secret**: pairing codes, link codes, passwords, access tokens and the contents of your
  environment file stay out of the chat. Where a secret must be typed, you type it yourself in your own terminal.
- It **asks before changing a system or user service** (systemd, launchd, Task Scheduler) or any file outside
  `~/.busybits`, `~/.habblaud` and `~/.config/habblaud`.
- It **ends with a check** (for example `curl http://127.0.0.1:4747/api/health`) and tells you what it saw, or stops and shows
  the one error line when something fails.

## Pick one

| I want to... | Prompt page |
| --- | --- |
| Set up everything, in order, like the maintainer's own office | [[Guided Install Full Setup]] |
| Install Busybits on this machine with npm and start it | [[Guided Install Basic]] |
| Add the Claude Code mod (live usage, answering from the office) | [[Guided Install Claude Code]] |
| Turn on Grok, Cursor or OpenCode | [[Guided Install More Agents]] |
| Add this WSL, Windows or other machine as a satellite of my central office | [[Guided Install Satellite]] |
| Open the office on my phone | [[Guided Install Phone Access]] |
| Get phone alerts with ntfy | [[Guided Install Phone Alerts]] |
| Set up a team roster (fixed names and roles) | [[Guided Install Team Roster]] |
| Join a shared building | [[Guided Install Join a Building]] |
| Windows tray launcher with autostart, and messages and permissions for Windows agents | [[Guided Install Windows Tray]] |

New here? Start with [[Guided Install Basic]], then add what you need — or use the single end-to-end prompt in [[Guided Install Full Setup]] to turn on everything in one ordered path.

## Before you begin

- You need **Node.js 24 or newer**. The agent checks it for you.
- Some features are not in the npm package yet and need a clone of the repository (the phone login setup, the Windows
  satellite scripts). The prompt says so and asks you for the clone's path.
- Looking for what a feature does rather than how to install it? Go to [[Home]].
