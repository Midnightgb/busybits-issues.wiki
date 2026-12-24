# Busybits wiki

**Busybits is a virtual office for your AI coding agents.** Every project you work on becomes a room, and every agent
(Claude Code, Codex, Gentle Shell, Antigravity, Grok, Cursor, OpenCode, Agent Hub jobs) becomes a pixel-art character
that shows, in real time, what it is doing: typing, waiting for you, running a long command, finished, or having a
coffee. Everything runs on your computer.

![The Busybits office: rooms along a hallway, agents at their desks, usage at the top and the activity feed at the bottom](images/office.png)

## Start here

| I want to... | Go to |
| --- | --- |
| Install it and see the office | [[Getting Started]] |
| Set up everything, in order, like the maintainer's own office | [[Guided Install Full Setup]] |
| Let an AI agent install and set things up for me (copy and paste) | [[Guided Installs]] |
| Understand what the characters, marks and colors mean | [[The Office]] |
| Understand how coins, the shop, shared goals and the casino fit together | [[How the Economy Works]] |
| Look up my wallet, shop prices, achievements and the Economy window | [[Achievements and Economy]] |
| Pool coins for a room or an object, chip in, Buy now | [[Shared Goals and Pools]] |
| Play the casino, buy perks | [[Casino]] |
| Read my weekly summary | [[Weekly Report]] |
| Connect Codex, Grok, Cursor, OpenCode and the others | [[Agents and Sources]] |
| Read the conversation, take over a session, send messages | [[Terminal and Chat View]] |
| Hand work to my agents on a kanban board | [[Task Board]] |
| See my open pull requests and the ones waiting for my review | [[Pull Requests]] |
| Read what an agent or a PR changed (file tree, split view, keyboard) | [[Reviewing Changes]] |
| Rearrange my rooms and furniture | [[Floor Editor and My Office]] |
| Share my floor with a team, or see the city | [[Buildings and Teammates]] |
| See agents from several computers in one office | [[Multiple Machines]] |
| Use it from my phone | [[Phone and Remote Access]] |
| Get a push alert when an agent needs me | [[Notifications]] |
| Look up an environment variable or a setting | [[Settings Reference]] |
| Know what is read, what is sent and what is protected | [[Security and Privacy]] |
| Fix something that does not work | [[Troubleshooting and FAQ]] |

## Two ways to read this wiki

- **Pages** explain a feature: what it is, how to turn it on, how to use it and where its limits are.
- **Guided installs** are ready-made prompts. You paste one into your coding agent (Claude Code, Codex, or another) and
  it runs the exact commands, checks the result and tells you what to do next. Start with [[Guided Installs]].

## The short version

```bash
npx busybits setup --service
```

Then open <http://localhost:4747>. Open Claude Code (or any supported agent) in a project and watch the character arrive
by elevator.

## About this wiki

The pages live in the repository under `docs/wiki/` and are reviewed like code; the wiki on GitHub is a synced copy
(see [[Contributing]]). What changed in each version: [[Changelog]].
