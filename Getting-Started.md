# Getting started

Busybits runs on your computer, reads the files your agent tools already write, and draws the office in your browser.
Nothing leaves your machine.

![The Getting started panel that opens the first time: four steps with the real state of each one](images/getting-started.png)

## What you need

- **Linux** (Ubuntu and WSL 2 are used daily) or **macOS** (supported, less tested). On Windows, Busybits runs inside WSL,
  or as a satellite of a central office: see [[Multiple Machines]].
- **Node.js 24 or newer** and npm (Node 24 is what Busybits is developed with).
- At least one agent tool, such as [Claude Code](https://code.claude.com). Busybits works without one (use the demo), but
  the office is empty until a session opens.

## Install with npm

No clone, no build:

```bash
npx busybits setup --service
```

Or keep the command around:

```bash
npm i -g busybits
busybits setup --service
```

`busybits setup` installs the packaged version under `~/.busybits` and then installs, **only for tools that are present**:
the Busybits mod for Claude Code, the Pi extension for Gentle Shell and Pi, and the Codex hooks. With `--service` it also
installs an always-on **user** service (no sudo): `busybits.service` on Linux, `com.busybits.server` on macOS.

Open <http://localhost:4747>, then open Claude Code (or any supported tool) in a project: a character arrives by elevator.

**Setup options:** `--service`, `--port <n>`, `--linger` / `--no-linger` (Linux), `--no-claude`, `--no-pi`, `--no-codex`,
`--grok` (the optional Grok hook), `--dry-run` (shows what it would do, changes nothing) and `--ignore-node`.

| Command | What it does |
| --- | --- |
| `busybits doctor` | Guided diagnosis: checks Node, server, accounts, plugins, hooks, pty, pairing and clock |
| `busybits status` | Shows the install, the extensions and the service state |
| `busybits start` | Runs the server in the foreground |
| `busybits update` | Updates to the latest version (see [Updating](#updating)) |
| `busybits update --rollback` | Goes back to the previous version |
| `busybits uninstall` | Removes extensions and services (`--purge` also deletes the data) |
| `busybits pair` | Pairs this machine as a satellite of a central Busybits ([[Multiple Machines]]) |
| `busybits task ...` | Manages the [[Task Board]] |
| `busybits post ...` | Leaves an item on your desk ([[The Office]]) |
| `busybits building ...` | Links to a building server ([[Buildings and Teammates]]) |
| `busybits audit` | Shows what the phone, paired machines and teammates did ([[Security and Privacy]]) |

## First run

The first time the office opens, a **Getting started** panel shows the real state of four steps, each with the command
that fixes it:

1. An agent tool was found (Claude Code, Codex, Antigravity or Gentle Shell).
2. The Busybits mod is installed (`busybits setup`).
3. The first session was seen.
4. Optional: another machine is paired.

The steps turn green by themselves. **See an example office** turns on [demo mode](#try-it-without-any-session) so you can
look around with made-up agents. The panel hides itself once the first three steps are done and never blocks the office
(`Esc` closes it). Reopen it from **Help › Getting started** or **Settings › Getting started**.

When the office is set up, **Take the tour** in that panel hands you over to the person at the reception desk: she shows
you the office on foot in five stops, and it works before your first agent has arrived. See
[[The Office#your-first-day-a-tour-with-the-receptionist]].

## Install the Claude Code mod

`busybits setup` already does this when `claude` is on your PATH. The mod (a plugin that runs inside Claude Code) gives you:

- each account's **5-hour and weekly usage**, live, in the top bar;
- a line in the terminal when **another session needs you**;
- the `/busybits` command, and texts in your language;
- with the `busybits-permissions` plugin, **approving or denying permission requests and answering questions from the
  office** ([[Terminal and Chat View]]);
- with the `busybits-messages` plugin, **sending messages** to the agent from the office;
- with the `busybits-tasks` plugin, the [[Task Board]] as tools for agents.

It needs **Claude Code 2.1.287 or newer** (`claude --version`). Sessions that were open before the install load it with
`/reload-plugins`. To see what is installed: `busybits status`. To leave something out: `busybits setup --no-claude`.

## Try it without any session

Add `?mock=1` to the address (<http://localhost:4747/?mock=1>) to simulate everything in the browser, or use **View demo**
(when the office is empty) or **Settings › Demo mode** to add made-up agents next to the real ones. `HABBLAUD_DEMO=1`
starts with demo mode on. Demo mode also shows a made-up game layer (coins, achievements, a gym and a casino, a standup board and a CI plaque) that you can look at but not spend: it is never written to your wallet or reported to your account, and your own wallet returns when demo mode ends. Parameters: `&speed=3` speeds time up and `&sessions=6` changes the number of simulated sessions.

## The interface: Office or Classic

The interface is made of the same things as the office: a walnut front desk on top, a felt board for the agent list, a paper strip for the activity, a file on a clipboard for the details. The tools of the top bar sit in four labelled drawers (Office, Work, Money, Me); open one to see each tool with its name, what it does and its shortcut. Your balance is always visible on the Money drawer. If you prefer the dark panels from before, choose **Settings, Appearance, Interface, Classic**. Adding `?skin=classic` or `?skin=office` to the address shows one look for that page load only, which is handy to compare them.

## Where things live

- `~/.busybits` (`BUSYBITS_HOME` changes it): the installed versions, the command shims and the plugin marketplace.
- `~/.habblaud`: your data (character names, timeline, stats, attachments, layouts). `HABBLAUD_DATA_DIR` moves it.
- `~/.config/habblaud/env`: your settings, one `KEY=VALUE` per line ([[Settings Reference]]).
- An existing clone install is taken over in place and keeps its pairing and TLS state. The old `habblaud.service` and
  `com.habblaud.server` are replaced by the `busybits` ones.

## Good to know

- **Codex:** after the first takeover, re-approve the Busybits hooks in Codex with `/hooks`.
- **Linux terminal takeover:** `node-pty` compiles only when build tools (a C/C++ compiler, `make` and Python) exist. Without
  them everything still works, takeover stays off (the app says why in one line) and **New agent** keeps working.
- **Node and the service:** the packaged service looks up Node at each start, so switching Node versions is safe.
- **Windows:** `busybits setup` installs the agent extensions (Claude Code plugins, Codex hooks, Pi extension; no service) and `busybits setup --windows-tray` adds a tray launcher ([[Guided Install Windows Tray]]); `busybits update` does not run natively on Windows (use `npm i -g busybits`, then `busybits setup`); see [[Multiple Machines]].
- **Keep it running with nobody logged in (Linux):** `busybits setup --service --linger`.

## Updating

The version shows in the top bar and in **Settings › About**. On a packaged install Busybits checks npm every 6 hours (a
green **New version** badge appears); clone and Docker installs do not check unless `HABBLAUD_UPDATE_CHECK=1`.

```bash
busybits update              # to the latest version
busybits update --check      # show the current and latest version, and whether the release has a sha512 and provenance
busybits update --to 1.2.0   # to an exact version
busybits update --global     # also refresh the global busybits command
busybits update --rollback   # back to the previous version
```

- **It verifies what it installs.** It reads the registry metadata for the exact version, requires its sha512 `dist.integrity`,
  downloads that exact version with `npm pack`, compares the hash and installs that very tarball. It never installs
  `latest` blindly. If anything fails, nothing is switched, the service is not restarted and the command exits with 1.
- **Provenance is reported, not enforced:** the sha512 check is what gates the update.
- If the new version fails its setup or does not answer `/api/health` within 30 seconds, it rolls back by itself.
- It refuses to start while another update runs (lock file `~/.busybits/update.lock`; delete it if none is really running).
- Windows: not available (see [[Multiple Machines]]).

**From a clone or Docker:** `git pull`, `npm install`, then `npm run docker:up` (or `npm run build && npm start`, and
`npm run mod:install`).

## What's new after an update

After an update, the **What's new** window opens by itself: up to five photos of the newest changes pinned on a cork board, the first one
large, each with one sentence. **Show me** closes the window and takes you to the thing: a drawer opens, the camera flies there, or your
character runs to the ping-pong table or out of the door (the first key or tap takes over). A strip of paper below them says how many
more changes there are and opens a list (Added, Changed, Fixed); press a line to read the whole note and how to try it.

- **Got it** marks everything as seen. Any other way out (Esc, the cross, **Show me**) marks only the photos that were on your screen.
  What you have seen is remembered on the server, so the computer and the phone agree and nothing comes twice.
- It opens at most once per page load, and never on a first install, in presentation mode, during a replay, on a page opened from an
  alert, or on a device that may only look.
- To see it again: **Work › What's new** in the top bar (on a phone, behind the three dots), the command palette, or the leaders' bell.

**Settings › About › See what changed** opens the notes of the version you are running ([[Changelog]]).

## Desktop app (early)

There is also an installable desktop app (Electron) for Linux, Windows and macOS. It is **separate from the npm package**: it
attaches to the Busybits already running on the machine (it reads `server.json` and `/api/health`) or starts its own, and opens the
office in its own window. Closing the window leaves it in the tray, whose menu has **Open office**, a status line, **Settings...** (the
office's own Settings in the app window), **Pair with another machine...** ([[Multiple Machines]]), **Start at login** (off by
default) and **Quit**. It shows an OS notification when an agent needs you or a job failed ([[Notifications]]). Only a server the app
started is stopped when it quits, and a second launch focuses the window.

The builds are **unsigned**: Windows SmartScreen says "Windows protected your PC" (More info, then Run anyway) and macOS Gatekeeper
says the app cannot be opened (right-click, Open). Installers and how to build them: the Desktop app section of the repository README.

## Uninstalling

```bash
busybits uninstall --dry-run   # show what would be removed
busybits uninstall             # remove the service, the Pi extension, the Codex hooks and the mod
busybits uninstall --purge     # also delete the Busybits data
npm rm -g busybits             # only if you installed it globally
```

From a clone: `npm run mod:uninstall`, `npm run codex:uninstall`, `npm run docker:down`, and delete the project folder
**after** running `mod:uninstall` (or Claude Code complains about the missing marketplace).

## From a clone (development and Docker)

Everything here needs a clone of the repository: the npm package does not ship `scripts/`, `docker-compose.yml` or the
`npm run ...` commands. See [[Contributing]] for the developer workflow.

```bash
git clone https://github.com/marmottajr/habblaud.git
cd habblaud
npm run setup                  # checks Node, installs, builds, writes the env file, installs the mod; safe to rerun
npm run setup -- --service     # also installs the always-on user service
npm run setup:status           # what is ready and what is missing
npm run setup:uninstall        # removes the service, the Pi extension and the mod
```

Docker (keeps it always on, mounts only what it needs, read-only): `npm run docker:up`, `npm run docker:logs`,
`npm run docker:down`. Without Docker: `npm run build && npm start`, or `npm run dev` for hot reload.

Coming from **CodeTown** (before 0.3.2)? An npm install is not affected. From a clone, after `git pull`, run `npm install`,
`npm run mod:install` and `npm run docker:up` once; the `CODETOWN_*` variables became `HABBLAUD_*`.

## Next steps

- Turn on everything in one ordered path (the maintainer's own setup): [[Guided Install Full Setup]].
- Let an agent do the setup for you: [[Guided Installs]].
- Learn what you are looking at: [[The Office]].
- Connect more tools: [[Agents and Sources]].
- Coins, the shop, shared goals, the casino and the agents' economy: [[How the Economy Works]], then [[Achievements and Economy]], [[Shared Goals and Pools]] and [[Casino]].
