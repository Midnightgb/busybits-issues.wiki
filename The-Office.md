# The office

Each project with an open session becomes a **room** along the hallway; each session becomes a **character**. The building
also has a lobby with elevators, a kitchen, restrooms and a lounge. When you close a project's last session, the last
character turns off the lights and leaves, and the room becomes a garden until a new project arrives.

![Overview: rooms with agents at desks, per-account usage at the top, rooms and agents on the left, activity feed at the bottom](images/office.png)

## What each character is doing

| State | What you see |
| --- | --- |
| **Working** | At the desk, typing. A bubble shows the activity: reading, editing, terminal, tests, searching... |
| **Needs you** | Rushes to the desk and raises a hand with a blinking alert: it is waiting for a permission or an answer. |
| **Waiting on shell** | Finished its turn but left a command running (tests, build, deploy). Hourglass over its head, popcorn first; after 3 minutes it crosses its arms, after 10 it gathers cobwebs, after 25 it dozes off. When the command ends it celebrates with confetti (or gets a rain cloud if it failed). |
| **Waiting for background agents** | Finished its turn while background agents still run. The terminal shows each agent's type, task and elapsed time. |
| **Idle** | Wanders: coffee, the water cooler, the lounge, the mirror. With idle coworkers it joins a hangout ([[Social Life]]). After 10 minutes without moving it dozes off. |
| **Tired** (on top of any state) | Context window nearly full, or the account's quota used up. See below. |
| **Finished / failed, not seen yet** (on top of any state) | A green check (or a rain cloud) over the head and a chip in the sidebar, until *you* open the agent. |
| **Subagent done** | Walks to the agent that called it, delivers the result and leaves by elevator. |
| **Session ended** | Leaves; if it was the last one, it turns off the lights on the way out. |

Each character has a **unique Brazilian name** (Marina, Henrique, Luan...) that lasts as long as the session, and a colored
chip with the **account letter**. You can pin a project's character or give your agents fixed names and roles: see
[[Floor Editor and My Office]] (which also covers the declared team roster).

### Tired agents

An agent is **getting tired** from **75%** of its context window (a sweat drop floats over its head) and **tired** from
**90%**, or when its account's 5-hour or weekly quota is at 100%, or a Codex workspace has no credits: it walks about a third
slower and, seated, yawns every ten seconds or so. It recovers by itself when the context drops (`/compact`, `/clear`) or the
quota resets; unknown numbers never count as tired. When a **main agent** becomes tired the office posts one notice
("Marina is overloaded: context 92%"). It is informational: no button, and nothing starts a new session.

The context window it measures against comes from, in this order: the window **you configured** with `/autocompact <tokens>`
(Busybits reads that one key, `autoCompactWindow`, from the project's `.claude/settings.local.json` and
`.claude/settings.json` and the account's `settings.json`; it is capped by the model window the session reported, as Claude
Code does) > the window the session **reported** (the Busybits mod, or the statusline tap from `npm run usage:install`, which wraps
the statusline you already have) > an **estimate** from the model (500k for Claude 5, 1M for `[1m]`, otherwise 200k). The context
meter in the agent details ends with "(reported)", "(auto-compact setting)" or "(estimated)" and its tooltip says how to get the real
window; when it is only an estimate, the tired chip and the hover tip say "(estimated window)". `CLAUDE_CODE_AUTO_COMPACT_WINDOW`
is an environment variable of the session itself and is not visible to Busybits: the reported window is the way to see it.

### Finished and failed marks

A finished turn, a finished job or a failed job or subagent keeps its mark until you open the agent (details or terminal) or
click it. The time you saw it is saved, so a dismissed mark does not come back after a restart. Only your own screen clears
it: a phone looking at the agent does not. A finished job or failed subagent also stays in the office for up to 12 hours
until you see it.

### Pending sessions

Mark a session as pending when you still owe something on it, for example it wrote up a request for the infra team and you
will send it by hand. In the agent's details click **Mark as pending**, add a short note if you like (up to 120 characters,
such as "waiting on infra") and save; **Done** clears it. In the sidebar, the clock button that shows when you point at a row
marks or unmarks without a note. A pending session wears a small clock over the character and on its sidebar row, and the note
shows on hover. **Pending (N)** in the sidebar (or **Pending sessions** in the command palette) lists every marked session,
closed or offline ones included, with the last title and folder and when it was marked; clicking opens the agent or, for a
closed session of this computer, its conversation in the terminal. A pending session stays in the office when it finishes or
closes, until you clear the mark.

The marks are yours alone: they are kept in `pending.json` (private, mode 0600) and survive restarts, are never published to
your building, teammates or a view-only remote viewer, and only this computer or a logged-in remote session (the phone port,
with at least one control feature in `HABBLAUD_REMOTE_ALLOW`) can read or change them. A session on a paired machine is
marked on the central, with nothing to do on the satellite.

### Office party

The confetti button in the top bar (or `Ctrl+K` then *Office party*) calls every present character to one room to celebrate
for a couple of minutes and then go back. It is purely visual: no agent or session changes. On a phone it sits in the top
bar's **More** menu.

![The office party: every character gathered in one room with confetti](images/party.png)

## What you can do on the screen

- **Top bar:** counters (rooms, agents, working, subagents, shells running, need you), per-account usage, the connection and
  the version (which turns into a **New version** badge when one is out).
- **Side panel:** search (multi-word queries match as a full phrase in an agent's title or name first, falling back to every word across agent, room, path and account when none matches), account filter, and the rooms with their agents.
- **Details drawer:** click a character to see its activity, tasks, subagents, timeline and stats (tools, tokens, cost, lines
  changed, model, branch).
- **Feed:** the latest activity across the whole office.
- **Camera:** drag to move, scroll to zoom, double-click a character to follow it.
- **Command palette:** `Ctrl+K` (`Cmd+K` on a Mac) or `/` opens a fuzzy search over agents, rooms, board tasks and actions
  (New agent, Board, Settings, Help, Demo, sounds, timelapse, buildings, Office party). `?` lists the shortcuts; the
  single-key ones never fire inside a text field, the terminal or a dialog.
- **Shortcuts:** `F` follow the selected one, `T` terminal, `L` timelapse, `M` My day, `P` next request, `O` or `0` overview,
  `Esc` clear selection, `[` side panel, `]` feed, arrows or `WASD` move, `+` `-` zoom, `N` new agent, `B` board, `,` settings,
  `G` getting started, `H` help.

## Names, bubbles and movement

In **Settings** you choose how busy the screen looks:

| Setting | Options |
| --- | --- |
| **Character names** (labels) | Always, Automatic, or Only when pointing |
| **Activity bubbles** | All, Important, or None |
| **Movement around the office** | Calm, Normal or Lively |
| **FPS limit** | 60, 30 or 15 (an upper bound: the map slows itself down when nothing moves) |
| **Battery saver** | Automatic (phones and laptops on battery), On or Off: lowers the frame rate and drops blur and big shadows |

## Themes, wallpaper and time of day

- **Office theme** (Settings › Appearance): **Automatic** follows the calendar (Halloween in October, Christmas from November 1
  to December 26, the original look otherwise), or choose None, Christmas or Halloween. The choice is saved in this browser
  and keeps all paths and animations. More themes are in development.
- **Day and night** follows local time: dusk and dawn take a warm tone, streetlights and lit rooms glow at night. In
  **Settings › Day/night cycle** choose automatic, always day or always night. `?hora=21:30` in the address tests a time.
- **Sounds** come off. Turned on in **Settings › Sounds** they are synthesized in the browser and quiet: typing, the elevator
  ding, the bell when someone needs you, the click of a finished task. A master volume and per-category switches exist; with
  the tab hidden only the bell rings.
- **Languages:** the interface is in Portuguese, English, Spanish and French and follows the browser; pin one in
  **Settings › Language**. Texts the server builds follow `HABBLAUD_LANG`.
- **Wallpaper mode:** add `?wallpaper=1` (<http://localhost:4747/?wallpaper=1>) to show the office alone: no panels, sounds,
  notifications or dialogs, and nothing on the page can change anything. A small panel keeps each account's usage and the
  zoom buttons; after 45 seconds without a touch the view returns to the whole office, drawn at 30 frames per second. With
  [Lively Wallpaper](https://github.com/rocksdanister/lively) on Windows: **Add Wallpaper**, paste that address, **OK**.

![Wallpaper mode: only the office, the usage panel and the zoom buttons](images/wallpaper.png)

## Your pet

A cat or a dog can live in **My office**. It is off by default: turn it on in **Settings › My avatar › Pet**, where you pick the kind, the coat (six for the cat, four for the dog, a miniature pinscher: black and tan, stag red, chocolate and tan, blue and tan; each with a live preview), give it a name (up to 20 characters) and choose whether the name tag shows over it. Pets you already had stay as they were: a saved cat is still a cat.

The cat and the dog are free. Five more species and **Clawd** (the Claude Code pet, a small blocky creature that wiggles and hops when you click it) are bought with coins: bunny (300), hamster (350), turtle (400), fox (500), Clawd (500) and parrot (600); a species you have not bought shows locked with its price in the picker ([[Achievements and Economy]]). If the wallet cannot be read, a bought species answers "wallet unavailable, try again" while the cat and the dog keep working.

The pet does what its kind does, slowly: it strolls on the free tiles of your office (the one Busybits generates or the one you arranged in the floor editor), sits and sleeps for long stretches, and sleeps much more when the office is dark. The cat grooms itself; the dog scratches behind its ear and wags its tail. Now and then it comes a few tiles after your avatar (the dog a little more eagerly). **Click it** and it is happy, with small hearts.

It never gets in the way: it does not take part in the agents' life, never stands on the tiles between your chair and the door, and it keeps still more with the battery saver on (less walking, no following) and does not walk at all if your system asks for reduced motion. It is drawn only on your screens, by the page itself, so it costs the server nothing.

Teammates in a building see the pet walking in your office on your floor. What is published is only its kind, its coat and, while the name tag is on, its name; turn the tag off and the name stays on your computer. Demo mode shows an example calico cat called Miso, and the demo building has a black-and-tan pinscher called Pepper.

## Shared zones, bought objects and bought rooms

The office reacts to the agents' economy ([[Achievements and Economy]]):

- In the **kitchen** and the **lounge** the agents pool coins for an object (pro coffee machine, arcade, big TV, sofa). When a goal is funded the object appears in a free spot, the agents that chipped in hold a party of about 5 minutes around it, and you get a notice. In the office editor, the **Move ...** buttons move each bought object to another free slot of its zone.
- When the agents pool coins for a whole **room** (a second lounge or restroom, a nap room, a gym, a game room or a library), it appears empty after the kitchenette and the lounge, with a door onto the corridor and a sign with its name. A cell nobody bought yet stays a garden; your office and the project rooms slide east by whole columns without changing slot.
- Agents wear and use what they bought: coffee and snacks animate at the desk, desk items and accessories are drawn on them, and agents with a style trait restyle now and then (a sparkle bubble).
- **Room door:** click the door of an office to close or open it. With the door closed, the agents inside stay inside and anyone arriving waits for it to open. From the phone this works for the owner signed in on the remote port with a control feature.

The in-app guide **How to read the office** covers these, the phone gestures and how a room from another paired machine shows as "<machine> · <room>" and fades with an "offline" tag before it disappears.

## GitHub in the office

No token and no internet: Busybits reads the calls in the transcripts (`gh pr create`, `gh pr merge`, `git push`,
`gh run watch`, `gh pr checks`, `gh release create` and the GitHub MCP tools) and their results.

| Event | What happens |
| --- | --- |
| PR opened or merged, release published | Confetti, everyone celebrates and a banner says why ("PR #12 merged!") for about 12 seconds |
| Red CI | A rotating beacon in the room corners, a reddish floor and a "!" bubble, until a green CI or for 10 minutes |
| Push | Just the notice and the feed |

Only what happens live livens up the room; whatever was already in the transcripts goes only to the history. With "reduce
motion" on in the system, nothing flashes or spins.

## My day, timelapse and history

- **My day** (`M`): where the day went. How much time the agents worked and, highlighted, how much they spent **waiting on
  you**, with the longest waits, charts by hour, project and account, tokens and cost. Busybits keeps the last 30 days. The
  time is agent time (two agents for an hour count as two hours) and the day follows your browser's time zone. The picker
  also has **This week**, **Last week**, **Last 7 days**, **Last 30 days** and earlier weeks (weeks start on your language's
  first day of the week): the title becomes "My week", **By hour** becomes **By day**, and tiles, projects, waits and accounts
  add up the whole range, with an average per active day. API: `GET /api/stats?day=YYYY-MM-DD[&to=YYYY-MM-DD]` (up to 31 days).
- **Timelapse** (`L`): replays the day at 60x, 180x or 600x, with a draggable timeline, peak markers and **Back to live**.
  The server records the timeline **from the moment it is on** (the past cannot be rebuilt): one-line summaries, no
  conversations, kept for 7 days by default. `HABBLAUD_TIMELINE=0` turns recording off.
- **Session history** (the clock in the top bar): sessions of the last 7 days across all accounts, searchable; an ended
  session opens read-only in the terminal.
- **Performance panel** (the gauge icon): CPU, memory, event-loop delay and workload per machine, plus FPS, frame time and
  frame pacing in the browser. It polls only while open.
- **Covered canvases do not draw:** when windows hide about 85% of the office, it stops drawing and redraws once when it
  shows again.

## Office inbox (your desk)

Agents and scripts can leave something on your desk:

```bash
busybits post --title "ROO7-1234 rejected in QA" --link https://example.com/ROO7-1234 --key ROO7-1234
```

In **My office** the open items show up as a stack of papers with a count; the sending agent walks over with the paper (a
courier does when it came from a script) and a bell rings. Click the stack (or the desk button in the top bar) to read, open
the link and **Resolve** each item. The same `--key` updates an item instead of duplicating it, and reopens it if resolved.
Options: `--title` (required, up to 200 characters), `--body` (up to 8 KB), `--link` (http or https), `--key`, `--source`.

## Resting when nothing is happening

Busybits is always on, so when nothing is going on it goes quiet. After **1 minute with no live agents and nobody looking at
the office** (no page, no phone) the server *rests*: the readers of each tool's sessions, the usage and statistics clocks
and the office clock slow down to every 5 to 10 seconds (the account usage refresh to every 5 minutes), nothing is built or
sent to pages, and the internal event-loop meter is switched off. An idle server drops to almost no CPU (about 0.01% of one
core on an empty office, from about 0.75%).

It wakes **at once**, and every reader does one poll right away, when:

- a page opens the office (computer or phone) or you do anything over HTTP (a click, a command like `busybits task`);
- an agent hook posts an event (Claude Code, Codex, Grok);
- a file changes in a watched sessions folder (Claude Code, Codex and Grok report new sessions through the file system);
- a satellite sends an agent, a notice or a result to a central (a satellite that only sends its heartbeat does not wake it).

What keeps working while it rests: hooks, attention and permission or message requests are delivered immediately (they wake
it first); the satellite heartbeat (every 10 s), the central's keepalive and building links keep their rhythm, because their
peers depend on it. A source with no file event to listen to (Antigravity, Cursor, Gentle Shell, Agent Hub, OpenCode) notices a
brand-new session on its next slow poll, so it can show up up to 10 to 15 seconds late until something else wakes the server;
once an agent is there everything runs at full speed again. The **Performance** panel (top bar) shows `Rest: resting` or
`awake (N wake-ups)` for each machine, and `/api/health` has a `rest` field. Set `HABBLAUD_REST=0` to turn it off.

## Limits

- Busybits shows only **open** sessions and only what the tools write to disk; formats are not a documented contract and
  can change between tool versions.
- Social life, coins and personalities are a show: they have no effect on real agents. The hangouts are simulated by the page; the agents' wallets, purchases and traits live on the central ([[Achievements and Economy]]).
- Timelapse and stats only cover the time Busybits was running.

Next: [[Social Life]], [[Agents and Sources]], [[Settings Reference]].
