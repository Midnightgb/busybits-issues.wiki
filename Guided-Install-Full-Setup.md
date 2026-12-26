# Guided install: full setup, everything on

The whole thing, in order: Busybits on your main machine as an always-on service, every agent tool connected, the terminal
in the browser, the phone (both access and alerts), a second machine as a satellite, the task board, and the extras. This is
the maintainer's own setup written down as a path you can follow top to bottom. It does not replace the single-topic prompt
pages; it strings them together and tells you what to do after each one.

Each step links the page with the copy-paste prompt for it. Open that page, run its prompt in your agent, come back and do the
next step. Where a value is yours, it is in `<ANGLE BRACKETS>`: replace it (never paste a real hostname, IP or password into a
chat).

## Before you begin

- **One main machine** ("central") and, optionally, a second. Linux (Ubuntu or WSL 2 daily) or macOS; Windows runs inside WSL
  or as a satellite ([[Multiple Machines]]).
- **Node.js 24 or newer** on every machine (`node --version`). Older or missing: `nvm install 24 && nvm use 24`.
- **git**, and **[Tailscale](https://tailscale.com)** up on every machine you want to reach from your phone or pair together.
- At least one agent tool (Claude Code, Codex, Antigravity/`agy`, Gentle Shell/Pi, …).

The end state: the office at <http://localhost:4747> on the central, running on boot; your agents arriving with your names;
your phone approving requests and buzzing when you are needed; a satellite feeding its agents into the same office; and the
board holding the work you hand out.

## The prompt

Paste this into your AI coding agent to walk through the entire setup in order. The step-by-step sections below explain
what each step does and why.

```text
Set up Busybits in full on this machine (always-on service, Claude Code mod, other agent tools, browser terminal, phone access, phone alerts, optional satellite, and task board). Follow these rules strictly:

RULES
- Use only the commands below. Do not invent flags or environment variables.
- Never print or paste secrets (passwords, hashes, tokens, pairing or link codes, API keys, ntfy topics, or the contents of ~/.config/habblaud/env, ~/.habblaud/satellite/link.json, or any settings.json, auth.json, or config.toml). Never ask me to paste a password, token, pairing code, or ntfy topic into this chat.
- Ask me before creating or changing any service (systemd user unit or macOS LaunchAgent), before editing ~/.config/habblaud/env or any file outside ~/.busybits, ~/.habblaud and ~/.config/habblaud, before starting a long-running process, and before anything that opens a network port. Wait for my yes each time.
- Never run `sudo`, `npm run remote:setup`, or `busybits pair` yourself: hand me the exact command to run in my own interactive terminal and wait for me to say it finished.
- If a command fails, show me the one error line and stop. Do not try workarounds.

STEPS
1. Platform and Node check: run `uname -s` and `node --version`.
   - If Windows is the platform, stop: Windows is not supported natively. Tell me to use WSL or the satellite install (https://github.com/Midnightgb/busybits-issues/wiki/Multiple-Machines).
   - Node must be 24 or newer. If it is older or missing, stop and tell me how to get it with nvm (`nvm install 24 && nvm use 24`); do not install it yourself.
2. Busybits as an always-on service:
   - Run `npx busybits setup --dry-run` and summarize what it would do in three lines.
   - Ask me: "Install Busybits as an always-on user service (starts with your login, and `--linger` on Linux keeps it running with nobody logged in), or only run it by hand?" Wait.
   - If I said service: on Linux run `npx busybits setup --service --linger`; on macOS run `npx busybits setup --service`.
   - If I said by hand: run `npx busybits setup`, then ask before starting it in the background with `nohup npx busybits start > /tmp/busybits.log 2>&1 &` and tell me it will stop when this terminal's session ends.
   - Verify: `curl -s http://127.0.0.1:4747/api/health` returns `"ok":true` and a `version`, `npx busybits status` shows the install/service state, and on Linux with the service `systemctl --user is-active busybits` prints `active`.
3. Claude Code mod and plugins (optional):
   - Ask me: "Do you use Claude Code?" If no, skip to step 4.
   - Run `claude --version`. It needs 2.1.287 or newer. If it is older, stop and explain: either update Claude Code (`claude update` or my usual way) and rerun, or use the legacy statusline tap in a clone (`npm run usage:install`, asking me for the clone path first).
   - `npx busybits setup` already installs the Claude Code mod and plugins (usage, permissions, messages, tasks) when `claude` is on PATH. Verify `npx busybits status` lists each account's marketplace and plugins as installed and enabled, and `curl -s http://127.0.0.1:4747/api/health` shows `accounts` with a usage status. Tell me to run `/reload-plugins` in any Claude Code session that was already open.
4. More agent tools (optional):
   - Note that `busybits setup` already installed Codex hooks and the Gentle Shell / Pi extension for tools that are present (and Antigravity/`agy` is read by file stats).
   - Ask me which of Grok, Cursor and OpenCode I use. Only run the sub-steps for those I choose:
     - Grok: run `ls -d ~/.grok* "$GROK_HOME" 2>/dev/null`. Ask: "Also install the optional live hook so status changes are instant?" If yes, run `npx busybits setup --grok`.
     - Cursor: check `ls -d ~/.cursor/projects`. If elsewhere, ask me for the folder and (after asking) set `HABBLAUD_CURSOR_DIRS=<folder>` in ~/.config/habblaud/env, replacing any existing line.
     - OpenCode: ask if `opencode serve --port 4096` is already running or if I want you to start `opencode serve --port 4096` in the background. After asking, set `HABBLAUD_OPENCODE_URL=http://127.0.0.1:4096` in ~/.config/habblaud/env (replacing any existing line). If password-protected, tell me to add HABBLAUD_OPENCODE_PASSWORD myself; never ask for it.
   - If you changed ~/.config/habblaud/env, ask before restarting (`systemctl --user restart busybits` on Linux, `launchctl kickstart -k gui/$UID/com.busybits.server` on macOS). Check `curl -s http://127.0.0.1:4747/api/health` and show only the `sources` part.
5. Browser terminal and herdr:
   - Explain that on a local desktop the interactive terminal and New agent are on by default (`HABBLAUD_PTY` controls both; `HABBLAUD_PTY=0` turns them off) and need `node-pty` and `claude` on PATH.
   - Check if `herdr` is on PATH; if it lives somewhere else and I want to use it, note I can set `HABBLAUD_HERDR_BIN` in ~/.config/habblaud/env.
6. Phone access (optional):
   - Ask me: "Set up phone access with login and HTTPS?" If no, skip to step 7.
   - Ask me for the path of a clone of the Busybits repository (the setup script is not in the npm package). If I have none, tell me to clone it first and skip this step.
   - Tell me to run this in MY OWN interactive terminal inside the clone (because it asks for a password) and wait for me to say it finished:
       npm run remote:setup
     (optional flags: `--user <name>`, `--name <name>`, `--no-service`; `--off` turns it off). Do not run it yourself and do not ask for the password.
   - Ask which features the phone may use (`permissions` is default; others: `messages`, `spawn`, `terminal`, `wallet` — warn that `wallet` lets the phone spend my coins (casino, purchases, chip-ins); warn that `terminal` exposes agent commands and output to anyone with the password). If I want more than `permissions`, ask before editing ~/.config/habblaud/env and set `HABBLAUD_REMOTE_ALLOW=<comma-separated list>`, replacing any existing line.
   - Ask me: "Also publish the remote port over Tailscale for access away from home?" If yes:
     - Run `tailscale status` to check Tailscale is up.
     - Remind me to point it at the remote port (443 when free, or the port `remote:setup` chose — never at 4747), and ask before adding `<computer>.<tailnet>.ts.net` to `HABBLAUD_ALLOWED_HOSTS` in ~/.config/habblaud/env (replacing any existing line).
     - Hand me the exact command to run in MY OWN terminal (because `tailscale serve` needs root the first time) and wait for me to say it finished:
         sudo tailscale serve --bg --https=443 https+insecure://127.0.0.1:443
       (or first `sudo tailscale set --operator=$USER` and then `tailscale serve --bg --https=443 https+insecure://127.0.0.1:443`). Never run `sudo` yourself.
   - Ask before restarting (`systemctl --user restart busybits` on Linux, `launchctl kickstart -k gui/$UID/com.busybits.server` on macOS).
   - Verify `ss -ltn | grep -E ':(4748|443)[[:space:]]'` shows the remote port listening, and tell me to open https://<name>.local (or https://<computer>.<tailnet>.ts.net) on my phone and confirm the login loads.
7. Phone alerts via ntfy (optional):
   - Ask me: "Set up phone push alerts via ntfy?" If no, skip to step 8.
   - Do not use any API or file to configure ntfy, and never ask me to paste a topic or token here. Tell me to do this myself in the Busybits UI and wait for me to confirm:
     a. Install the ntfy app on my phone.
     b. Open http://localhost:4747 and go to Settings > Phone alerts (ntfy).
     c. Set the server (default https://ntfy.sh), press "Suggest" for a long random topic, choose the events (needs you, error, finished, reminders, leader, weekly), and optionally set "Open link" to my base URL (e.g. https://<computer>.<tailnet>.ts.net).
     d. Subscribe to that exact same topic in the ntfy app (copy it from Settings, never into this chat).
     e. Press "Send test" in Settings and tell me when the phone buzzed.
8. Second machine as a satellite (optional):
   - Ask me: "Do you have a second machine to add as a satellite?" If no, skip to step 9.
   - Ask before editing ~/.config/habblaud/env on this central machine, add `HABBLAUD_SATELLITES=1` (replacing any existing line), and ask before restarting (`systemctl --user restart busybits` on Linux, `launchctl kickstart -k gui/$UID/com.busybits.server` on macOS).
   - Tell me (once) that Settings > Machines on the central also shows each machine's last-seen time and an Unpair button (it removes the machine at once; it must be paired again to come back). Do not press it for me.
   - Tell me to open Settings > Machines > Generate pairing code on the central, and on the satellite (with Node 24, Tailscale up and Busybits installed) run in MY OWN terminal (never paste the pairing code into any chat):
       busybits pair --label <LABEL>
     and follow https://github.com/Midnightgb/busybits-issues/wiki/Guided-Install-Satellite to set HABBLAUD_CENTRAL_URL and HABBLAUD_MACHINE_LABEL and restart the satellite.
9. Task board check:
   - Run `busybits task list` to confirm the task board works.
   - Remind me that `/rename <name>` in an agent session makes it a leader for cards with `--owner "<name>"`, and `busybits task add "..." --owner "<name>" --status todo` adds a card.
10. Newer features worth knowing (no commands; tell me where to look and do not change anything):
   - Coins, achievements and the shop: the **Money** drawer of the top bar (always showing my balance) opens Economy (Summary, Rooms and Spending), Purchases and goals, the Casino cashier, Rooms for sale and Achievements (in the Classic interface: the coin and trophy buttons of the top bar); paid clothes, masks, pets, desk items and themes are bought where I pick them, with a Buy button.
   - Rooms and objects for the whole office (a gym, a big TV, the casino) are shared goals ("vaquinhas"): the agents chip in on their own, I can chip in too, and "Complete" pays what is missing. If I later link a building server whose account keeps the wallet, my coins move into the account one time, the goals become pools on the building, "Buy now" appears, and the casino plays on the building when it runs one. Read https://github.com/Midnightgb/busybits-issues/wiki/How-the-Economy-Works for the map.
   - The agents have their own wallets and personalities; in an agent's details there are Purchases and Reset personality (owner only).
   - Every Monday the weekly report freezes last week (hours, MVP agent, coins, one section per linked machine) and notifies me through the bell, ntfy and browser push.
   - The bell next to the trophy holds short notes from my leaders (`busybits notify`), and after an update the What's new window opens by itself with photos of the newest changes, each with a Show me button (again later: Work drawer, What's new).
11. Final verification and next steps:
   - Run and report a compact table with what you observed for each:
     - Health: `curl -s http://127.0.0.1:4747/api/health` (`"ok":true` and `sources`)
     - Status: `npx busybits status`
     - Service active (Linux + service): `systemctl --user is-active busybits`
     - Remote port (if enabled): `ss -ltn | grep -E ':(4748|443)[[:space:]]'` and my confirmation that the remote URL answers
     - ntfy test (if enabled): my confirmation that "Send test" buzzed
     - Task board: `busybits task list`
   - End with a short "next steps for you" summary: open http://localhost:4747, name leaders with `/rename <name>`, try sending a message or approving a permission from the phone, set a reminder on a card you own, look at the trophy and coin buttons, and update later with `busybits update`.
```

## What the agent will do

Checks Node and your platform, asks before each optional part, installs Busybits as an always-on user service, verifies Claude Code and any extra agent tools, hands you the interactive commands (`npm run remote:setup`, `sudo tailscale serve ...`, `busybits pair ...`) to run in your own terminal so passwords and pairing codes stay out of the chat, guides you through ntfy in Settings, and finishes with a verification table.

## 1. Busybits on the central, always on

Install it as a **user** service (no sudo) so it starts with your login, and keep it running even with nobody logged in on
Linux:

```bash
npx busybits setup --service --linger
```

`--linger` is Linux only; on macOS the LaunchAgent already starts at login. Guided prompt, with the Node check and the
service question: **[[Guided Install Basic]]**. Verify:

```bash
curl -s http://127.0.0.1:4747/api/health      # "ok":true and a version
npx busybits status                           # install and service state
systemctl --user is-active busybits           # Linux + service: prints active
```

Open <http://localhost:4747>. The **Getting started** panel shows the real state of the first steps ([[Getting Started]]).

## 2. Claude Code mod and plugins

`busybits setup` already installs the Claude Code mod when `claude` is on your PATH. It carries the three plugins that make the
office act on your sessions: **messages** (send a message to an agent), **permissions** (approve or deny requests and answer
questions from the office) and **tasks** (the board as tools for agents). Needs **Claude Code 2.1.287 or newer**.

Guided prompt, with the version check and `/reload-plugins` for sessions that were already open:
**[[Guided Install Claude Code]]**. After it, `busybits status` lists each account's marketplace and plugins as installed and
enabled.

## 3. More agent tools

The maintainer runs several. `busybits setup` also installs, for the tools that are present, the **Codex** hooks and the
**Gentle Shell / Pi** extension (skip any with `--no-codex`, `--no-pi`, `--no-claude`). **Antigravity** (`agy`) is read by file
stats — nothing to install. **Grok, Cursor and OpenCode** are on by default and need little or nothing; the prompt enables what
you choose and checks each shows up: **[[Guided Install More Agents]]**. Details per tool: [[Agents and Sources]].

## 4. The terminal in the browser (and herdr)

On the local desktop (not Docker, not a satellite), the interactive terminal and **New agent** are **on by default**
(`HABBLAUD_PTY` controls both; `HABBLAUD_PTY=0` turns them off). From an agent's details you can open its terminal, take over,
or start a new session. **New agent** (the **+** button or `N`) opens the tool you pick — Claude Code in the background, a new
graphical terminal window, or a **herdr** tab or split. Busybits talks to a running herdr through its default-session socket;
point it at another binary with `HABBLAUD_HERDR_BIN`. A session Busybits opened in a herdr pane can be **resumed** into the
same pane, and ending it (the session's close / End) also closes the herdr pane Busybits created for it.

It needs `node-pty` and `claude` on the PATH; at start-up Busybits runs a test terminal and, if it fails, leaves the terminal
off with a one-line reason while New agent keeps working. More: [[Terminal and Chat View]].

## 5. Your phone: access

Open the office on your phone with a login and HTTPS (the recommended option), so you can approve requests away from the
keyboard. The setup script asks you to choose a password, so run it in **your own interactive terminal** inside a clone of the
repository, with Node on the PATH (an `ssh` session does not load nvm):

```bash
npm run remote:setup
```

Useful flags: `--user <name>`, `--name <name>` (the address becomes `<name>.local`), `--no-service`, and `--off` to turn it
off. It writes a second port with username, password hash and HTTPS, sets `HABBLAUD_REMOTE_BIND=0.0.0.0` and adds
`<name>.local` to `HABBLAUD_ALLOWED_HOSTS`; the main port stays local. Restart the service afterwards. Full prompt, both
options and the certificate steps on the phone: **[[Guided Install Phone Access]]**.

**What the phone may do** is set by `HABBLAUD_REMOTE_ALLOW` (default `permissions`). To match the maintainer's, list what you
actually want, comma-separated:

```text
HABBLAUD_REMOTE_ALLOW=permissions,messages,spawn,terminal
```

- `permissions` — approve or deny requests and answer the agent's questions (the default).
- `messages` — send messages (and images) to agents.
- `spawn` — **New agent** from the phone.
- `terminal` — the live terminal view and deliveries. **Risk:** this exposes what the agents are doing (commands, output) to
  anyone who has the password, so add it only if you want it. (The *interactive* terminal still never runs from the phone.)

Other values: `demo`, `wallet` (spend your coins: casino, purchases, chip-ins; off by default), or `none` for view-only. With a login and any control feature (`permissions`, `messages` or `terminal`), you can also arrange rooms and mark sessions pending from another computer through the remote address. See [What works from the remote port](Phone-and-Remote-Access#what-works-from-the-remote-port) and [[Phone and Remote Access]].

**Away from home (Tailscale).** With Tailscale on the computer and the phone, publish the remote (login) port to your own
devices only, with a valid certificate at `https://<computer>.<tailnet>.ts.net`:

```bash
tailscale serve --bg --https=443 https+insecure://127.0.0.1:443
```

Point it at the **remote** port (443 when that was free, otherwise the one `remote:setup` chose), **never at 4747** (which has
no login), and add the `*.ts.net` name to `HABBLAUD_ALLOWED_HOSTS`. `tailscale serve` needs root the first time: run it with
`sudo`, or once grant your user the right with `sudo tailscale set --operator=$USER` and then run it without `sudo`.

## 6. Your phone: alerts

A push when an agent **needs you** or **stopped with an error**, without opening the office. It is configured in **Settings ›
Phone alerts (ntfy)** (there is no command), so follow the prompt and it checks what it can: **[[Guided Install Phone Alerts]]**.

In Settings: set the server (default `https://ntfy.sh`), press **Suggest** for a long random topic, subscribe to that same
topic in the ntfy app, and choose the events — **needs you**, **error**, **finished** (a main agent finished its turn) and
**reminders** (a timer on a card you own, text `Reminder: T-12 <title>`), **leader** (notes from your leaders) and **weekly** (the weekly report). Each has its own switch. Set **Open link** to a base
URL (for example your `https://<computer>.<tailnet>.ts.net`) so every alert gains a **Click** button that opens Busybits
focused on the agent (`?agent=…`) or, for a reminder, on the card (`?card=…`). Press **Send test** and confirm the phone
buzzed. What is and is not sent, and the limits: [[Notifications]].

## 7. A second machine as a satellite

Make a second box send its agents into the central's office. On the **central**, set `HABBLAUD_SATELLITES=1` and open
**Settings › Machines › Generate pairing code**; on the **satellite**, with Node 24, Tailscale up and Busybits installed, pair
it in your own terminal (never paste the code into a chat). Full prompt: **[[Guided Install Satellite]]** (central side in
[[Multiple Machines]]).

Once paired, **Settings › Machines** shows each machine's last-seen time and an **Unpair** button that removes it at once.

Gotchas worth knowing up front:

- **The service must run the build you update.** If you installed from a git checkout, the running service must point at that
  checkout; after you update it, check the process list so the service is really running the new build, not an old copy.
- **A satellite's terminal and New agent are off until you opt in.** Pairing asks "allow the central to open terminals and
  start agents on this machine?" (Enter = yes) and writes `HABBLAUD_PTY=1`; a piped, non-interactive pairing stays off unless
  you pass `--pty`.
- **Each machine has its own phone settings.** If you also open a satellite directly from your phone, its access and alerts are
  configured on that machine, not inherited from the central.

## 8. The task board

Hand work to your agents on a kanban inside the office ([[Task Board]]). Every card has an **owner**; `owner` means you. A
session becomes a **leader** while its title equals an owner name, which you set with `/rename`:

```text
/rename projects leader
```

```bash
busybits task add "Wire the checkout webhook" --goal Payments --owner "projects leader" --status todo --repo shop --ref "PR 41"
```

A **reminder** you set on a card you own fires through [[Notifications]] — so, with step 6 done, it reaches your phone.

## 9. The extras

- **Coins, achievements and the weekly report** need nothing to install: see [[How the Economy Works]], [[Achievements and Economy]], [[Shared Goals and Pools]], [[Casino]] and [[Weekly Report]]. With
  step 6 done, the weekly report and your leaders' notes also reach your phone (the **weekly** and **leader** switches).

- **Windows tray launcher with autostart**, and messages/permissions for Windows agents: **[[Guided Install Windows Tray]]**.
- **Team roster** — fixed names and roles instead of generated ones: **[[Guided Install Team Roster]]**.
- **Join a shared building** so teammates see that your agents are working (never what on): **[[Guided Install Join a Building]]**. If the building's account keeps the wallet, it also moves your coins and achievements into the account (see [[How the Economy Works]]).

## Next steps for you (first day)

1. **Open the office** at <http://localhost:4747> and leave it open; start Claude Code (or any tool) in a project and watch the
   character arrive by elevator.
2. **Name your leaders** with `/rename <name>` in each session you want to own cards (step 8).
3. **Send a message** to an agent from its box in the office (needs the messages plugin, step 2).
4. **Approve a permission from the phone**: trigger a request, then approve or deny it from `https://<name>.local` or your
   `*.ts.net` address (steps 5–6).
5. **Create a card with a reminder** (`busybits task add …`, then set the timer on the card) and confirm the reminder reaches
   your phone.
6. **Set up presentation mode before you share your screen**: mark the agents and rooms you do not want visible, then toggle
   presentation mode on; the marked items disappear from the office at once while the agents keep running. Whatever else would say their
   name goes too: awards, the frames of former agents, the history, and the tasks and pull requests of a hidden project.

## Check it is all on

| Feature | Look for in the office | Or on the command line |
| --- | --- | --- |
| Server running | The office loads at <http://localhost:4747> | `curl -s http://127.0.0.1:4747/api/health` → `"ok":true` |
| Always-on service (Linux) | — | `systemctl --user is-active busybits` → `active` |
| Install and extensions | **Getting started** panel steps turn green | `npx busybits status` |
| Claude Code plugins | Live usage in the top bar; Approve/Deny on a request | `npx busybits status` lists the plugins enabled |
| More agents | Each tool's character arrives with its tag | `curl -s http://127.0.0.1:4747/api/health` (the `sources` part) |
| Terminal / New agent | An agent's **Open terminal**; the **+** / `N` button | the terminal panel opens (off ⇒ one-line reason) |
| Phone access | `https://<name>.local` (or `*.ts.net`) asks to log in | `ss -ltn \| grep -E ':(4748\|443)[[:space:]]'` listening |
| Phone alerts | **Settings › Phone alerts** · **Send test** buzzes | — |
| Satellite | **Settings › Machines** lists it online; its chip on agents | `grep -c '^HABBLAUD_CENTRAL_URL=' ~/.config/habblaud/env` → 1 (on the satellite) |
| Task board | Your cards under your owner; leaders named | `busybits task list` |

## Keep it updated

```bash
busybits update              # to the latest version (verified sha512)
busybits update --rollback   # back to the previous one
```

The service looks up Node at each start, so switching Node versions is safe; after an update the service restarts itself. From
a **clone** (what the maintainer runs for development): `git pull`, `npm install`, `npm run build`, then restart the service
(`systemctl --user restart busybits`, or `launchctl kickstart -k gui/$UID/com.busybits.server` on macOS) so it runs the build
you just made. On Windows, update with `npm i -g busybits` and run `busybits setup` again ([[Guided Install Windows Tray]]).

## If something goes wrong

Each step's page has its own troubleshooting; the common ones (port 4747 busy, Node too old, pairing code expired, a satellite
showing offline) are in [[Troubleshooting and FAQ]].
