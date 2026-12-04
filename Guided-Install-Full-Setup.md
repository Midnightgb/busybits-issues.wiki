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

Other values: `demo`, or `none` for view-only. With a login and any control feature (`permissions`, `messages` or `terminal`), you can also arrange rooms and mark sessions pending from another computer through the remote address. See [What works from the remote port](Phone-and-Remote-Access#what-works-from-the-remote-port) and [[Phone and Remote Access]].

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
**reminders** (a timer on a card you own, text `Reminder: T-12 <title>`). Each has its own switch. Set **Open link** to a base
URL (for example your `https://<computer>.<tailnet>.ts.net`) so every alert gains a **Click** button that opens Busybits
focused on the agent (`?agent=…`) or, for a reminder, on the card (`?card=…`). Press **Send test** and confirm the phone
buzzed. What is and is not sent, and the limits: [[Notifications]].

## 7. A second machine as a satellite

Make a second box send its agents into the central's office. On the **central**, set `HABBLAUD_SATELLITES=1` and open
**Settings › Machines › Generate pairing code**; on the **satellite**, with Node 24, Tailscale up and Busybits installed, pair
it in your own terminal (never paste the code into a chat). Full prompt: **[[Guided Install Satellite]]** (central side in
[[Multiple Machines]]).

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

- **Windows tray launcher with autostart**, and messages/permissions for Windows agents: **[[Guided Install Windows Tray]]**.
- **Team roster** — fixed names and roles instead of generated ones: **[[Guided Install Team Roster]]**.
- **Join a shared building** so teammates see that your agents are working (never what on): **[[Guided Install Join a Building]]**.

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
   presentation mode on; the marked items disappear from the office while the agents keep running.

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
