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

### Daily standup board

The whiteboard on the reception wall shows today's standup: three sticky notes, drawn once a day at the first real activity after
5:00 (your time zone is `HABBLAUD_WEEKLY_TZ`, else the server's). A day with no activity draws nothing, so the board stays blank.

- **The goals.** Three of: close N tasks, get N subagent results, handle N requests, merge a PR, turn a red CI green, answer N requests
  within a minute, work with two different agent tools. The numbers come from your own office's last 14 days (about 70% of the daily
  average) and never drop below a floor (2 tasks, 2 results, 5 requests, 2 quick answers), so a quiet office does not get a trivial
  board; with fewer than three active days of history the floor is used. A goal whose signal you never produced (no merged PR, no
  second tool) is not drawn. The draw is the same all day, even across restarts.
- **Ticking a note.** The agent whose work completes a note walks to the whiteboard, uses it for two seconds and the note flips to
  done. A busy agent (or one that left) flips it in place with a small chalk tick; under reduced motion it just flips. The agent earns
  10 coins like for a task (8 for the agent, 2 for you through the usual cut), once per note per day, and a restart never pays it
  again. Demo and Agent Hub scratch agents never count.
- **Clearing all three.** A "Standup cleared!" notice, a one-minute party in reception for the agents that were idle, and 50 coins of
  house money into the open room collection with the least left to raise. Those 50 coins come out of nobody's wallet and are not a
  wallet event: they only count toward funding, like a chip, and show as "Office" among the givers. The house gives at most 50 a day.
  With no open collection nothing is paid and the board says "Start a room collection to bank tomorrow's grant".
- **Streak.** Consecutive days with a cleared board build the **Standup streak** achievement (3, 7, 30, 100 and 365 days). A day with
  no board neither breaks nor extends the streak; a board that was drawn and not cleared resets it.
- **Details.** Click the whiteboard, or the 📋 chip in the top bar (quiet until the first tick or noon), for the list: who ticked each
  note and when, the progress of the open ones, the streak and the collection the 50 coins would go to.

On a paired central the board counts what this computer's own stats see; agents on a satellite do not tick it yet.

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

Whoever **waits on you** also gets a small brass **numbered bell** over its head (it takes the place of the small alert marker, so there is one marker per agent; neighbours stand at two heights so a cluster stays readable), in the same order as the card at the bottom of
the screen (the attention dock, see [[Notifications]]): the agent that has waited longest wears 1, then 2 and so on up to 9, then
"9+". Only waiting agents get one, so a crowded office stays calm. The room banners (party, red CI) stay above it.

## Themes, wallpaper and time of day

- **Office theme** (Settings › Appearance): **Automatic** follows the calendar (Halloween in October, Christmas from November 1
  to December 26, the original look otherwise), or choose None, Christmas or Halloween. The choice is saved in this browser
  and keeps all paths and animations. More themes are in development.
- **Day and night** follows local time: dusk and dawn take a warm tone, streetlights and lit rooms glow at night. In
  **Settings › Day/night cycle** choose automatic, always day or always night. `?hora=21:30` in the address tests a time.
- **Office weather** (no setting; it follows the real office). The windows and the corridor light change with the state of
  the office: a warm dusk glow when any account is above 80% of its quota (it fades only once every account is back under 75%), a slow rain on the window panes while a CI
  incident is open (the same red CI that raises the alarm and the incident pin), and a clear sky when there is no open
  incident. Rain beats dusk when both apply. Only the light changes: nothing falls on the floor, and with reduced motion
  the rain does not move and only the tint stays. The demo shows it too, because its second account is out of quota and its
  rooms get red CI now and then.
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

**On call.** When an agent has been waiting on you for 2 minutes, your pet walks out of the office and sits beside it, tail wagging; with several agents waiting it goes to the one that has waited longest, and moves to the next when that one is answered. **Click the pet** while it is out and the camera jumps to that agent. When nobody is waiting any more it walks home and goes back to its routine. It never leaves the building, uses the poses it already has, and stays home if your system asks for reduced motion.

It never gets in the way: it does not take part in the agents' life, never stands on the tiles between your chair and the door, and it keeps still more with the battery saver on (less walking, no following) and does not walk at all if your system asks for reduced motion. It is drawn only on your screens, by the page itself, so it costs the server nothing.

Teammates in a building see the pet walking in your office on your floor. What is published is only its kind, its coat and, while the name tag is on, its name; turn the tag off and the name stays on your computer. Demo mode shows an example calico cat called Miso, and the demo building has a black-and-tan pinscher called Pepper.

## Shared zones, bought objects and bought rooms

The office reacts to the agents' economy ([[How the Economy Works]], [[Shared Goals and Pools]], [[Casino]]):

- In the **kitchen** and the **lounge** the agents pool coins for an object (pro coffee machine, arcade, big TV, sofa). When a goal is funded the object appears in a free spot, the agents that chipped in hold a party of about 5 minutes around it, and you get a notice. In the office editor, the **Move ...** buttons move each bought object to another free slot of its zone.
- When the agents pool coins for a whole **room** (a second lounge or restroom, a nap room, a gym, a game room, a library or the [[Casino]]), it appears empty after the kitchenette and the lounge, with a door onto the corridor and a sign with its name. You can arrange a bought room (and the lounge) in the floor editor; what the agents bought stays movable only ([[Floor Editor and My Office]]). A cell nobody bought yet stays a garden; your office and the project rooms slide east by whole columns without changing slot.
- The **furniture** funded for a bought room is placed inside that room (a second room of the same type has its own), keeps the room connected, and the agents use it. What does not fit is left out and the Rooms tab says so, instead of dropping it silently. What the agents do there:
  - **Gym:** agents with the Sports trait work out on the treadmill, bench, rack, bag or mat for a minute or two (about three times as often as the others).
  - **Library:** readers sit in the armchair, read at the study desk or browse the shelves for a minute and a half to three (Reading about three times, Calm one and a half).
  - **Game room:** two idle agents play a ping-pong match at a table, one at each end, with the usual score and bubbles (Games trait twice as often, Competition one and a half).
  - **Nap room:** a tired agent (context at 75% or more) that is idle, or has waited for a shell for 40 seconds, goes to a free bed with a 60% chance and sleeps (Zz) until its context falls (for example after `/compact`), the work calls, or ten minutes pass. After at least 30 seconds it wakes with a sparkle and says "Fresh!". Agents with the Naps trait can also nap there when they are not tired.
  - A bought room's door sign adds today's visits, such as "Gym · 12". It is visual only and starts over at local midnight.
  - After a nap of 3 minutes an agent is **rested** for an hour and skips its next coffee or energy drink.
- **Project rooms in the yard:** the agents' project rooms fill the free cells of the bought-room block first (the yard: for example the south halves a casino leaves beside it), the lowest free cell first and in slot order, and the rest of the project rooms continue east as usual, so the block has no empty lots while a project room could stand there. A project room is the same size as a cell. When a room is bought into one of those cells (the lowest free one, where the next purchase stands), the project room moves to the next free place with the agents in it, who keep their seats, and the cell belongs to the purchase. A cell with an open room goal keeps showing its build site, and no project room goes there. The layout is the same for the same inputs in every view, and rooms only move when the layout changes, never between ticks. It is layout only: no coin, purchase or cell owner changes.
- **Courtyard park:** only a cell of the bought-room block that is left over once every project room has a place (that nobody has bought and that no open room goal's construction site holds) is a small park instead of bare grass: a gate onto the corridor, a path to a plaza round a fountain, a pond with ducks, two benches, flower beds, lamp posts and trees. It looks the same every time for the same cell, and it gives way to the room the moment one is bought there. Idle agents sometimes take a break in it (rarely: about 4 points against 18 for the coffee): they sit on a bench, usually next to someone already sitting there for a chat, or feed the ducks at the pond. Hover the park to read "Free plot: buy a room". It is drawn once into the cached background, costs nothing per frame and is visual only: no coin moves.
- Agents wear and use what they bought: coffee and snacks animate at the desk, desk items and accessories are drawn on them, and agents with a style trait restyle now and then (a sparkle bubble).
- **Room door:** click the door of an office to close or open it. With the door closed, the agents inside stay inside and anyone arriving waits for it to open. From the phone this works for the owner signed in on the remote port with a control feature.

The in-app guide **How to read the office** covers these, the phone gestures and how a room from another paired machine shows as "<machine> · <room>" and fades with an "offline" tag before it disappears.

## Alumni wall

The corridor has a wall of its own at the south edge of its west end, in front of the restroom. When an agent that closed at least one
task and spent 20 minutes or more in the office leaves, it gets a small frame there with its head. Only the **last 12** are kept, the
oldest on the left, and the frames appear from the left as agents leave.

- Only main agents earn a frame. Demo agents, Agent Hub jobs and subagents never do.
- A frame keeps just the **name** you already see in the office, the **look**, the **tasks closed**, the **minutes** and the **day it left**.
  It never keeps a folder, branch, session, prompt or task title.
- It is stored in `<data folder>/alumni.json` (private, 0600). A file that cannot be read is set aside as `alumni.json.corrupt-<time>`
  and the wall starts empty.
- An agent with the same name and look that leaves again keeps one frame, updated and hung as the newest.
- It is only for looking at: leaving already liquidates the agent's wallet, and the wall pays nothing.

## GitHub in the office

No token and no internet: Busybits reads the calls in the transcripts (`gh pr create`, `gh pr merge`, `git push`,
`gh run watch`, `gh pr checks`, `gh release create` and the GitHub MCP tools) and their results.

| Event | What happens |
| --- | --- |
| PR opened or merged, release published | Confetti, everyone celebrates and a banner says why ("PR #12 merged!") for about 12 seconds |
| Red CI | A rotating beacon in the room corners, a reddish floor and a "!" bubble, until a green CI or for 10 minutes |
| Incident (the CI is still red after the 10 minutes) | The beacon ends, but a red pin with the elapsed time ("12m", "3h") stays beside the room sign until a green CI, or 24 hours |
| Green CI that closes an incident | A celebration, and up to 3 agents that were working in the room during the incident get a fix bounty (12 coins each, plus your usual 20% cut). Only if the incident lasted at least 2 minutes, at most 4 paid incidents per room a day and one an hour. A fix bounty comes out of the agents' work income, never from your wallet |
| Push | Just the notice and the feed |

Every project room that has seen a CI event also hangs a **"N days since red CI" plaque** on its wall, with the best streak
underneath. The flame lights up from 7 days. Days are whole local calendar days and the record lives in `incidents.json` in the data
folder, keyed by the project folder, so it survives the room closing. The plaque and the pin are only drawn for this computer's own
rooms; a satellite's rooms show neither yet. The **Firefighter** achievement counts incidents closed by green with a bounty paid
([[Achievements and Economy]]).

Only what happens live livens up the room; whatever was already in the transcripts goes only to the history. With "reduce
motion" on in the system, nothing flashes or spins.

## My day, timelapse and history

- **My day** (`M`): where the day went. How much time the agents worked and, highlighted, how much they spent **waiting on
  you**, with the longest waits, charts by hour, project and account, tokens and cost. Busybits keeps the last 30 days. The
  time is agent time (two agents for an hour count as two hours) and the day follows your browser's time zone. The picker
  also has **This week**, **Last week**, **Last 7 days**, **Last 30 days** and earlier weeks (weeks start on your language's
  first day of the week): the title becomes "My week", **By hour** becomes **By day**, and tiles, projects, waits and accounts
  add up the whole range, with an average per active day. API: `GET /api/stats?day=YYYY-MM-DD[&to=YYYY-MM-DD]` (up to 31 days).
- **Timelapse** (`L`): replays the day at 60x, 180x or 600x, with a draggable timeline and **Back to live**. Under the bar, up to 8 **chapter** marks (peak of agents working, first
  agent in, an agent that failed, the server coming back, last agent out, plus a CI turning red, the CI going green again, a
  party and a cleared standup) jump straight to that moment; each has a pixel icon and a tooltip, and the marks come from what
  the recording holds. The last four come from small **events** the recorder now appends to the day file (only the kind, the
  time and the room's display name, at most 200 a day, never a path or branch); a day recorded before that has no such events,
  so it shows no chapters of those kinds, and older clients simply ignore the new lines.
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
