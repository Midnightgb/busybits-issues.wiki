# The office

Each project with an open session becomes a **room** along the hallway; each session becomes a **character**. The building
also has a lobby with elevators, a kitchen, restrooms and a lounge. When you close a project's last session, the last
character turns off the lights and leaves, and the room becomes a garden until a new project arrives.

![Overview: rooms with agents at desks, per-account usage at the top, rooms and agents on the left, activity feed at the bottom](images/office.png)

## Your first day: a tour with the receptionist

Somebody works at the reception desk. She is a person of the building, not one of your agents, so she is never counted
anywhere. By day she stands behind the counter and waves when you walk in. At night she is gone and a small sign on the desk
shows a clock at eight.

Ask her for the tour: walk up to the desk and press **E** (or tap her), or use **Help › Getting started › Take the tour**, or
type "first day" in the command palette. Once, on a calm page, one line offers it by itself: "First day? I'll show you around".
"Later" is remembered.

You walk with your own character. She goes ahead, looks back and waits for you. There are five stops, and at each one you do
one thing and your card gets a stamp:

| Stop | What you do | In an office with nobody yet |
| --- | --- | --- |
| Somebody at work | Walk to the desk and choose "See who it is" | She shows the elevator where everybody arrives, and the command that brings the first one |
| Somebody who needs you | Open the request of whoever waits. Nobody answers it for you | She stands at your door with the paper and plays the part |
| A coffee | Pour two at the machine and leave one on a desk | You bring it to her |
| The door | Walk out to the shore of the lake | The same; she explains why the lake is dark |
| Your room | Hang the card on the wall of My office | The same |

A real request always comes first: when somebody starts waiting for you in the middle of the tour, she stops, says so in one
sentence and waits until you have opened it, or until you tell her to go on. **Esc** leaves at any time. The stamps stay, and
next time the tour goes on with the next stop. The card with its stamps is kept in this browser only; it gives no coins, items
or badges. With presentation mode on she still gives the tour, and nothing she says names a person, a room or a project.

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

### Was it tested?

For Claude Code and Codex sessions, the office reads the tool calls of the current turn and quotes the last check: what the test runner
printed, the command as it was typed, and what came after it. Nothing is run by Busybits, and it never says that something is good.

| Mark (and words in the sidebar) | Meaning |
| --- | --- |
| Sheet of paper, "212 passed", "ran tests", "ran types" | What the last check printed, or that it ran |
| Sheet of paper, "no check seen" | Files changed, and no test, type check, lint or build was seen |
| Singed sheet, "2 failed, 3 passed" or "ended in error" | The last test run printed failures, or the last check ended in an error |
| Plain check mark | No check was seen, and no file changed |

The last test run counts, also when edits or other checks came later. The drawer and the tip of the chip say it in whole sentences, for
example "Ran `npm test`: 212 passed. After it: 2 edits, `npx tsc --noEmit`, `git commit`." or "Ran `npm test 2>&1 | tail -15`. The last
lines said: 2 passed. After it: no edit seen." In the sidebar, open **Filters** (with one or two accounts its chips are already in sight),
turn on **Finished** and then **Failed first**: failed ones come first, then those without a check, then the others with their quote. In a
narrow list the chip gets shorter, down to its sign; the words are in its tip. A finished agent leaves this list once you have looked at it.

There is no mark for "it passed", on purpose. In a workspace the last lines can say "2 passed" although another package failed above them,
and a type check can end well without having looked at a file. What you see is what was printed; whether it covers the change is for you to
judge. Busybits reads the summary of Vitest, Jest, pytest, Playwright, Mocha, Cypress, Node, Bun, Deno, Go, Cargo, PHPUnit, Pest, RSpec,
Maven, .NET and unittest; of other runners it says only that they ran.

### Pending sessions

Mark a session as pending when you still owe something on it, for example it wrote up a request for the infra team and you
will send it by hand. In the agent's details click **Mark as pending**, add a short note if you like (up to 120 characters,
such as "waiting on infra") and save; **Done** clears it. In the sidebar, the clock button that shows when you point at a row
marks or unmarks without a note. A pending session wears a small clock over the character (not while it stands in the line at your door) and on its sidebar row, and the note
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

## Notes to self

The context window of an agent shows on its desk as sticky notes, in five stages: none under 50%, then from **50, 65, 78, 88
and 95%**. First a few on the monitor frame, then the desk edge too, then the whole border of the desk (about eleven at
most, mostly yellow), leaving the screen and the keyboard free. At the last stage an agent facing you also has one on its
forehead; an agent sitting away from its desk carries one on the shoulder from the third stage. An unknown context draws
nothing.

When the context **really compacts**, forty notes burst into the air and one is left: the agent holds it up and reads it, and
an idle colleague from the same room (a friend first, then a rival, then anyone) walks over to tell it who it is. A friend
says something true (tasks closed, time here); a rival lies about your head to head, which the agent panel shows. Nobody who
is working or waiting for you is moved. After a **`/clear`** an agent at its desk leans to each side and the notes fly into a bin on the floor (with no free
floor beside it they slide off the desk); one stays on the monitor until the next usage report, at least 8 seconds.
Anywhere else the pile just empties. A context that drops by a
third or more without a compaction event (tools that do not report one) makes the pile fade quietly.

The agent panel counts the **lives** of the session ("Third life" after two compactions). With reduced motion the piles are
still and the burst is one fading picture. Nothing here pays coins.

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
- **Presentation mode** (`E`, or its button in the top bar) hides the agents and rooms you marked with **Hide when presenting**, at once and everywhere, while they go on
  working. What says a name and cannot be checked against your marks (frames and album of former agents, former owners of a keepsake) is not shown either. A view-only page sees
  the same filtered office. Alerts on your phone through ntfy still come.


### Where each tool is (Office interface)

The top bar groups its tools into four labelled drawers. Pages of this wiki that say "the button in the top bar" mean the tool of that name in its drawer; in the Classic interface the same tools are a row of icon buttons.

| Drawer | Tools, most used first |
| --- | --- |
| **Office** | Activity feed (`]`), Names (`V`), Walk around the office (`C`), Buildings, World, Timelapse (`L`), Presentation mode (`E`), Office party, Live view, Alumni album, Overview (`O`), Zoom in (`+`), Zoom out (`-`) |
| **Work** | New agent, Tasks (`B`), Deliveries, Pull requests, My day (`M`), Session history, Leader notes, Machine health, What's new |
| **Money** | Office economy, Purchases and goals, Casino (goes to the cashier), Rooms for sale, Achievements. The balance is always on the drawer's plate. |
| **Me** | Settings, Help (`?`), Performance |

Search (the command palette, `Ctrl/Cmd+K`) stays on the bar itself. The counters are tiles to the left; the one that needs you is first.

While a window, a terminal, a dialog or the panel of an agent is open, the cards of who waits (equal requests, "needs you") fold into one line at the lower edge, with a bell and the number. Tap the line to open them over the window. Only the first request, with nobody waiting before, shows them for a moment beside the window (never on a phone); a further one bumps the number. With no window open they lie on the lower right as always.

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

## The pneumatic post

Low brass tubes run along the hallway floor and show **who hands work to whom**. When an agent launches a subagent or another session, a lit
capsule leaves its desk, races behind the glass and drops into the tray of the right room; whoever gets the job reads the paper
before going on. Your own messages travel the same way, from the desk in My office.

When a job ends its capsule comes back: **brass** if it went well, **sooty with a red band and a trail of smoke** if it failed, **dull** if
the agent just left.

Beside the desk of anyone with jobs out stands a small rack with **one lamp lit per job** that is still running (up to eight, then a
number; a single job has a stand with one lamp). Hover it to see the names; click it (tap, on a phone) to mark the whole team for a few
seconds: a ring of light under everybody, a pennant over the one who handed out the work, and the tube lit up between their rooms.
**Show the team on the map** in the agent's details does the same and brings everybody into the picture.

| Work handed to | What you see |
| --- | --- |
| Subagents of Claude Code, Codex, OpenCode and Gentle Shell | Capsules and lamps, inside the room |
| Agent Hub jobs, and Codex, OpenCode, Antigravity or Gentle Shell sessions started by a Claude Code session of the same computer | Capsules and lamps, across rooms. The link is found from the running processes (Linux and macOS), so the capsule can leave some seconds after the session appears |
| Subagents of Grok, Cursor and Antigravity | Nothing: those tools do not tell which subagents they run |

Every order brings one result: when a leader writes to the same session again, a new capsule goes out and comes back. When you write to
that session yourself, only your own capsule flies.

Capsules fly only for what happens while you watch. After a page load, a reconnect or a restart, and when presentation mode hides or
shows a room, nothing flies and the lamps are simply
right. With reduced motion nothing flies either: the paper appears in the tray and the lamp changes. The puff and the clink follow the
**Elevator** sound switch.

## Themes and time of day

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
  ding, the puff of the pneumatic post, the bell when someone needs you, the click of a finished task, the thud of a room that loses its power. A master volume and per-category switches exist; with
  the tab hidden only the bell rings.
- **Languages:** the interface is in Portuguese, English, Spanish and French and follows the browser; pin one in
  **Settings › Language**. Texts the server builds follow `HABBLAUD_LANG`.

## Live view: the office on a second screen

![The live view while an agent needs you: a light on them, a brass frame and a sign with who, why and for how long](images/live-view.png)

Open <http://localhost:4747/?wallpaper=1> on your second monitor and the office becomes a show. A camera of its own cuts between
rooms at work, a match at the table, somebody asleep, a break on a bench or at the snowman outside, the pet, the corridor, the front of
the house and, after dark, the lake with a light for every task of the day, 12 to 30 seconds each, and opens on the whole building at
least every two minutes. It goes where people
are; an empty office is a few still pictures. A caption tells what you are looking at, with the names of agents and rooms only (never a
session title or a prompt): a merge, the crew photo that follows it (you see the countdown and the flash), a release, CI going red or
green, a long command that ended, a group that arrives, a party, the train of an account that gets new coal because its quota started again.

**When somebody needs you, everything else stops.** The camera goes to them, a light falls on them, the frame of the picture turns to
brass and a sign says who, why and for how long, big enough to read across the room. With several waiting, the light and the sign go
from one to the next, each of them at least once a minute, and the sign counts them; the numbers match the bells over their heads.
If you answer later, you still see the rest of the office: after each round comes one short scene, eight to ten seconds, with the number
of people waiting in the corner. Somebody new takes the camera back at once.

- **Portrait screens** get a second layout: the show above, and below it the clock, the sign, a board with every room and the faces of
  its people, the last things that happened and the usage of your accounts.
- **From the normal office:** the **Live view** button in the top bar (or `Ctrl K` and "live") starts it in full screen. Any key,
  click, wheel or touch gives you back the office exactly as you left it; a click on the brass sign opens that agent.
- **If the picture is gone** (the graphics driver or the graphics process of the browser started again): a page that shows only the live
  view loads itself again, at most every ten minutes. The office asks first: a notice with **Reload** stays until you press it.
- **By itself:** **Settings › Office › Live view when nobody is around** starts it after 5, 10 or 20 minutes without mouse or keyboard. It is
  off by default and never starts over an open window or dialog.
- **As a wallpaper:** with [Lively Wallpaper](https://github.com/rocksdanister/lively) on Windows: **Add Wallpaper**, paste the address, **OK**. It has no
  keyboard and takes no focus. Touch it to move the camera yourself (zoom buttons appear and the lamp says *paused*); after 45 seconds the show goes on.
  `?wallpaper=1&live=0` keeps the whole office still, as the wallpaper used to be.
- Your theme, names, language and day and night settings apply when it runs in the same browser. A wallpaper program has its own
  browser: it follows the theme you use and the language of the system.
- Whoever presentation mode hides is never filmed or named. When the connection with Busybits drops, the lamp says *no signal* and the strip
  since when: old news is never shown as live.
- It is made to run all day: 30 frames per second only while the camera moves, 5 to 15 while it holds a shot, nothing while the page is
  hidden. The battery saver and reduced motion turn every move into a cut.

## The coal train: will the quota last?

Behind the building, between the woods and the wall, runs a small railway. Every account that reports usage windows has its
own stretch of it and its own little engine in the account's colour, with its letter on the cab.

| You see | It means |
| --- | --- |
| Where the engine is | How much of the five hours has gone by. The water tower is the start, the station the reset; the sign on the station counts down ("1h12"). |
| Coal in the wagon behind the engine | What is left of the five hours, in eight steps. A plan that only has a week: the week is the whole journey, the coal is what is left of the week, and the last wagon is empty. |
| Crates on the last wagon | What is left of the week, seven crates. |
| The signal | Arm up and green at the station: it lasts at today's pace. Arm level and red, standing on the track: the coal runs out there, before the station. An amber arm, level too, with a notch cut into its tip and a dark band: it will be close. If the week ends first, the signal follows the week. |
| A cold engine at a striped barrier | The account is used up (or has no quota or credits). A week at 100% keeps it there whatever the five hours do, and the sign then counts down to the reset of the week. |
| A grey engine without steam | The reading is older than 30 minutes: no forecast. |
| An engine waiting in the station, load covered | The window started again and no new number arrived yet. |
| How fast it puffs | How many agents of that account are working right now. |

Tap an engine (or its station) for a card with the same in words: how much is used, when it starts again, when it runs out at
the pace of the last hour, and which other account has more left. **See the train** in an account's usage card and **See the
coal train** in the command palette take the camera there and open that card, so it needs no pointer. When a window starts again while you watch, the engine whistles in
the station (with sounds on, at most once a minute), the hopper fills the wagon once the first new number arrives, and it rolls
back to the water tower. With reduced motion there is no steam and no scene. More accounts than the building is wide: the ones
closest to running out get a stretch, the others wait in the shed at the east end, their letters on its board; tap the shed for their cards, one after the other. There is no
railway in a visit, in the timelapse or on a postcard, and it earns no coins: it is the usage card as a place.

## Since you were last here

You leave in the evening, the agents go on, and in the morning a sheet of paper lies beside the sidebar: up to four things that
happened and, last, who needs you. A merge or a release, a red CI and who fixed it, work that was finished (with what its
[last check](#was-it-tested) printed), an heirloom that found a new owner, the tree of a day that ended. One row for each
kind: the newest one, with the number of the others. Only a CI that is **still red** always has a row of its own, in every room. The rows
stay as they are while the sheet lies there; only the last line, who needs you, is about now.

- **Every row is a place.** It has a small picture of the real thing: the print on the wall, the breaker box beside the door, the
  heirloom on its desk, the face of the agent, the tree outside. Press it and the camera flies there and a light rests on it for a
  moment; a tree that nobody has seen yet grows in front of you. The sheet never moves the camera on its own.
- **Play** (or `P` while the sheet is open) takes the camera from row to row, five seconds each. The pointer on the rows or the space bar
  holds it, the arrows step, `Esc` gives the camera back as it was, also when it was following somebody; a drag, the wheel or a click
  elsewhere ends it at once. After the
  last row the paper plane goes on to whoever waits for you: their request opens, and you answer one after the other.
- **It comes once**, at your first press, key or turn of the wheel after two hours or more without anybody touching the office on any
  screen. A pointer that only moves is not you. It waits while a request, a window or a terminal is open, and it does not come when
  the page was opened from an alert, on the wallpaper, in the city or in a visit. It does not come for a single piece of news either,
  unless that is a CI still red or somebody who waits for you.
- **After a minute it folds** to one line, and ten minutes later the line goes too. `Esc` folds it at once.
- **At any time:** `Ctrl K` and "last here" opens the sheet of your last long absence of the past day, with what happened in the short
  breaks after it. Without a long one it is the one of the last break of ten minutes or more.
- **On a phone** it is a line, above the notices or, held sideways, in the corner. Tap it and the sheet opens; a row folds it again and shows
  its thing, and a swipe over the line goes on to the next one.
- **Only facts.** A row is something the office stored when it happened, by the clock of the server: nothing is guessed from a
  conversation, and what ends after you are back is not on it. Hours in which the server was off or the computer slept are named, because nobody can tell what happened then. A merge you
  made on GitHub's own page is not in it.
- While presentation mode hides something, only rooms and people you can see are named.
- **Settings › Office › Since you were last here** turns the automatic sheet off.

## The neighbourhood outside

The office stands on its own lot in a small town block. Behind it are woods with a trail, in front of the glass doors an entrance
plaza with a bicycle rack, a letter box and a bus stop, to the east a car park with six bays and a charging post, and across the
street a town park with a promenade. Along the north wall runs a planted border: groups of bushes and flowers with open lawn
between them, a bird bath, and stepping stones from the trail to a back door. Woods and park are rows of places laid out
differently for every size of building: a creek with a footbridge, an old oak with a swing, a birch grove, a camp fire, a garden
shed with a vegetable plot, a bird-watching bench, bramble thickets, a plaza with a fountain, a pond with a dock, a bandstand, a
picnic lawn, a sports court, a community garden, a playground and an orchard.

| What changes | How |
| --- | --- |
| Season | Spring (blossom, flower drifts), summer (full crowns, picnic, deck chairs), autumn (orange and gold trees, leaf litter, leaf piles, pumpkins) or winter (snow, bare trees with snow on the limbs, a frozen pond with skate lines, a snowman, footprints, folded parasols). |
| Which season | **Settings › Appearance › Outdoors**: Automatic or one fixed season. Automatic is winter with the Christmas theme or the arctic base, autumn at Halloween, otherwise the season of the month (December to February winter, March to May spring, June to August summer, September to November autumn). |
| Christmas | Strings of coloured lights on the hedges and on the big fir of the park plaza, wreaths on the lamps and on the sign. |
| Halloween | Carved pumpkins that glow, scarecrows in the garden and the vegetable plot, a cobweb on the sign. |
| Night | Street and park lamps, the lamps of courtyard parks, the bandstand, the shed window, the camp fire, the bus stop, the two lamps of the back door and a string of bulbs over the park plaza light up. Strings of lights twinkle slowly and stand still when the system asks for reduced motion. |

### Agents use it

Idle agents take breaks outside. They walk through the glass doors of the entrance, which slide open and shut, along the paths to a
free place, stay for a while and walk back to their desk.

| Place | What they do there |
| --- | --- |
| Benches of the plaza and the park | Sit with a coffee, a book or a phone. Somebody alone sits in the middle; two sit to each side and turn to each other when they talk. |
| Camp fire (after dark) | Stand round the fire and warm their hands. Every office has one, at the west end of the woods. |
| Pond | Feed the ducks from the jetty: crumbs land on the water and a duck comes for them (not in winter). |
| Court, garden, swing | Throw the ball at the ring, weed the vegetable rows with a trowel, sit on the swing (not in winter). |
| Snowman (winter) | Build it: it grows through the day, a little more with every visit. |

At lunch (12:15 to 13:45) and at the end of the day (17:30 to 18:30) they go in groups of two or three, friends first. An agent
that has slept at its desk for more than ten minutes takes one or two breaks outside before it goes on sleeping.

Work always wins. An agent that works, waits for you, has a command or a subagent running, stands in your line, takes part in a
gathering or sits behind a closed door never goes out. Nobody goes out during an incident or from a room where somebody waits for
you. At most six are out at once (ten at lunch) and never more than a third of the free agents. An agent that is called while
outside gets up at once, runs home and sits at its desk within nine seconds, from any place and at any building size. When
an incident starts, everybody outside runs home at once. A walking agent waits at the kerb while a car passes; for a running one
the cars brake before the crossing. With
reduced motion they only sit on benches. Half of the seats outside belong to the agents and half to the townspeople.

The gardens of empty project slots and the courtyard parks follow the season too. Nothing outside changes how rooms, coins or
agents work: it is scenery, and the anchors it exports (walks, seats, parking bays, stops) are what the street below uses.

To test a season without changing the setting, add `?season=winter` to the address, or run
`habblaud.world.debug.setSeason('winter')` in the browser console (`null` goes back to the setting).

## Life on the street, and what it tells you

Townspeople stroll, jog, walk a dog, sit on the benches, look at the fountain and wait for the bus, dressed for the season. There
are up to 14 of them at 8, 13 and 18 h, very few after 22 h, and fewer on weekend mornings. Birds peck on the lawns and fly up
when somebody comes close, ducks swim on the pond, and in winter two people skate on it. Cars, bicycles and a bus drive by the
hour and brake for the zebra crossing. All of this is **decoration**: these townspeople are not agents and have no name. It runs on
the server's clock, so every screen shows the same street. Zoomed in, drag the view to visit the park, the wood and the car park. On
a server that links no other machines the car park belongs to the townspeople: they come in the morning and leave in the evening.

Four things outside are **true**, and a tap opens what they stand for:

| You see | It means | A tap opens |
| --- | --- | --- |
| A car with a dish on its roof in the car park | A machine linked to your central ([[Multiple Machines]]) is online. Bay and colour come from the machine and stay the same; while agents work on it the dish turns and the cabin is lit. | Machine health, on that machine |
| A dashed outline with a small flag | That machine went offline less than ten minutes ago; after that its bay is free. If it happens while you watch, the car drives away, and it drives home when the machine is back, also the next morning. With more machines than bays, the last bay shows how many share it. | Machine health, on that machine |
| A courier van, and parcels at the door | A pull request was merged or a release was published while the page was open. Up to five parcels are drawn, then a number. They are gone at midnight. | Pull requests, the merged ones; if the newest parcel is a release, its room |
| Animals in the wood behind the office | The fewest days without a red CI among the rooms that ever had one: rabbits from 1 day, a fox from 3, deer from 6, a white stag at dusk from 10. When a CI turns red while you watch, every bird takes off and the animal runs; they come back when all is green. | A tag with the number of days and the room; a tap on the tag goes to that room |

In presentation mode the street says nothing about machines or merges: the car park is the townspeople's, no van comes and no parcel
lies at the door. What was merged meanwhile is there afterwards.

The weather of the office reaches the street: rain with a wet road and umbrellas while a CI incident is open, golden light when a
quota runs low. In winter it snows a little, petals drift in spring and leaves in autumn.

With reduced motion only what sits still is drawn: people on the benches, parked cars, no traffic, no flights, no rain or snow.

To look at a signal without waiting for it, run `habblaud.world.debug.street({ days: 7, merges: 1 })` in the browser console;
`habblaud.world.debug.street(null)` goes back to the truth.

## The lake of today and the trees of your days

Work leaves something you can see tomorrow. Today shines on the pond of the park across the street; every finished day stands as
its own tree on the path behind the building.

**Today, on the lake.** Every task an agent closes opens a water lily in the colour of its project's room. When it gets dark each
lily closes and a star lights in the same place, with a thin line between the stars of one project. Each project also has a shape
of its own, the same for its lilies and its stars: plain, a pair, a disc, a spire or a cross. A task closed at night arrives as a
shooting star that crosses the water and stops. The lake holds sixty lights; after that the ones that are there shine brighter.
In winter the pond is frozen and the lights shine under the ice.

Tap the lake to see who is behind the lights: its card lists the rooms that closed the tasks, the busiest first, each with the
flower or star it has on the water. Tap a row to go to that room; a room that is no longer in the office is just "another
project". Room names are never kept: tomorrow only the tree and its numbers are left. A view-only page sees numbers instead of
names. While presentation mode hides something the lake has one colour, no lines and only the lights of the rooms you still see, and
its card shows their number.

**Every finished day, as a tree.** The path starts at the west wall, above the reception: the first tree is yesterday, the next
one the day before, up to thirty days. The first time you look at the office after a day has ended, its sapling shakes, shoots up
and opens its crown; that happens once per day and browser, and it waits until the whole tree is in view, not behind a panel. With
reduced motion the tree is simply there.

| What you see | What it stands for |
| --- | --- |
| Size of the crown | Tasks closed that day |
| Thickness and height of the trunk | Hours in which agents worked |
| Pink blossoms | Pull requests merged (up to nine are drawn) |
| A nest with eggs | A red CI that was turned green again |
| A lantern, lit at night | Somebody worked after midnight; a bigger lantern, more hours |
| A blue ribbon round the trunk | The standup board was cleared |
| Kind of tree | The season of that day: linden in spring, oak in summer, maple in autumn, camellia in winter |
| A small plant | A quiet day: at most two tasks and two hours, nothing merged |
| A stone in the path | A day with nothing recorded: nobody worked, or Busybits was not running |
| Groups of thin trees at the east edge, above the car park | Older days, one group per month, up to twelve months |

**Tap** a tree, a stone, a month group or the lake: a small card shows the date, the numbers and what each one hangs on the tree.
The arrows (or the arrow keys) walk along the path, and from yesterday on to the lake, which is today. While that day is still
recorded, **Watch this day** opens its timelapse. From the keyboard, open the command palette and pick **The days outside** (the
newest tree) or **Go to today's lake**: the camera goes there and the card opens.

The office day runs from 5 in the morning to 5 in the morning, like the day of the standup board, so work after midnight belongs
to the evening it continues. The server counts everything from what it already sees; a day is written once, as a few numbers
without any project, agent or folder name, in the `days` folder of the data directory. The first start plants the days the office
still knows about. If you use Agent Hub, those old trees come without hours, because the old statistics do not say which sessions
were its jobs, and jobs never count. Nothing here pays coins or unlocks anything. The timelapse, a visit to a teammate's floor and
shared pictures do not show your days.

## The work on the roof

Behind the wall between the reception and the kitchen the office builds a terrace on its own roof. It is one long work for everybody:
the agents pay for it with part of what they earn, and for every gift a crane lifts something.

**The start.** A wooden board with a drawing of the terrace stands there first, and nothing happens before you tap it and press
**Start the work**. From then on the agents pay from their own coins, what they give is final, and you can pause at any time.

| Stage | Coins | What one load is | What stays |
| --- | --- | --- | --- |
| 1 The crane | 4,000 | a piece of mast (400) | The crane builds itself, ten pieces high; then its long arm swings out |
| 2 The frame | 6,000 | a beam (500) | Twelve beams on the edge of the roof, with a small fir on the last one |
| 3 The deck | 8,000 | a plank (100) | Eighty planks and a white railing |
| 4 The garden | 10,000 | a pot (500) | Twenty pots; the first ones have the colours of the rooms that gave |
| 5 The lights | 12,000 | a bulb (500) | Twenty-four bulbs, lit when it gets dark |

**One gift, one lift.** A coin hops from the agent's desk to the foot of the crane, the hook takes the load from the pallet and sets it in
its place, about six seconds. A gift smaller than one load goes up in a bucket. Gifts that come meanwhile ride with the next lift. When
nobody gives, nothing moves, and while a CI is red the crane stands still with whatever hangs on it. When the last bulb hangs the crane
packs itself up; the edge of the roof stays, and so does its driver.

**The card.** Tap the crane, the pallet or the edge of the roof (or pick **The work on the roof** in the command palette): a plan of the
terrace gets its colour stage by stage, and beside it you see the stage, its coins, the next thing and the last gift. The owner can pause
the work there and, with a wallet of this computer, add coins; see [Shared goals](Shared-Goals-and-Pools.md#the-work-on-the-roof).
Before the start, and in the demo, the card has one more button, **See the whole work in two minutes**: the board, the five stages and the
farewell, as one long day. It only changes the picture; **Stop** or **Esc** ends it.

Reduced motion leaves the lifts out: things are simply there, as they are after a page load or a reconnect. A visit to a teammate's floor,
the timelapse and shared pictures show no work on the roof. A view-only page sees the lifts, but not who gave. A gift of somebody whom
presentation mode hides moves nothing and is not on the card; its coins come with the next gift you can see.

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
- It pays nothing: leaving already liquidates the agent's wallet.

Tap a framed head to open the **alumni album** at that person. It also opens from the command palette, and from the details of an
agent that holds a keepsake.

## Office legends

Now and then the office makes a legend out of something that really happened:

| Kind | What it takes |
|---|---|
| The day the build stayed red | a CI that was red for 30 minutes or more turned green |
| The day everyone called | 5 or more agents waiting for you at once, all answered (nobody left while waiting) |
| The quiet days | a room reaches 7 days without a red CI and beats its record (a red nobody repaired does not count as quiet) |
| The goodbye | somebody who spent a day or more here leaves after 30 finished tasks |

It is told over coffee in the kitchen, in a balloon with a feather (a feather means: do not take this for a fact), never while
somebody there is waiting for you. Every half day at the earliest, and only when two agents are free, the story grows one step
(five in all). Then it becomes a tapestry on the lounge wall, in the place of the painting. Tap it for the card: the tapestry
large, **as it is told** and **as it was**. At most one new legend begins a day, and it pays nothing.

- The facts come from the server alone and are stored in `<data folder>/legends.json` (private): display names, numbers, dates
  and a look, plus one-way hashes of the hero's agent id and of the project. Demo, scratch and Agent Hub agents and subagents are never heroes. A file that cannot be read, or written by a
  newer version, is set aside as `legends.json.corrupt-<time>`.
- Presentation mode hides the balloon, the tapestry and the card at once. Visitors never see them.

## Heirlooms and the alumni album

- When an agent that earns a frame leaves, one of the objects on its desk (or the keepsake it was already holding) is kept for the
  next main agent to arrive; a friend of the giver takes it first. The newcomer carries a taped box from the elevator, opens it at
  its desk, and the object stays on the desk beside the keyboard, where the bought items move to make room (at a table or a seat
  without a desk it lies on the table or on a small side table).
- From four owners it wears a ribbon, from seven it stands on a gold plinth with a slow glint (still under reduced motion). Hover or tap it to
  read who had it and how many tasks it has seen.
- It is only a memory: it cannot be sold, refunded or pooled, and balances, storage and achievements are exactly as before.
- At most 12 wait at a time; older ones are put away and listed in the album.
- The album keeps up to 400 people (the wall still shows the latest 12), in rows by month with a search by name. A card has the
  portrait, days, tasks, character, a friendship and a rivalry when known, and what was received and passed on. It also lists what the
  leavers left in your storage, read only.
- Stored in `<data folder>/heirlooms.json` (private, 0600): generated names, looks, numbers and dates only (plus the internal agent
  ids needed to give an heirloom only once). Demo, scratch and Agent Hub agents and subagents never enter.

## Crew photo

When a pull request is merged, or a release goes out, the crew that worked on it lines up for a photo and the print stays on the wall of
the project room.

- **Who is in it.** The agents that worked in that room during the last hour, the ones that worked longest first, up to eight. Whoever
  merged stands in the middle. The free ones walk in front of the camera. An agent that is working is never moved: it looks up and
  cheers at its desk for the flash, and when everybody is at work the camera goes to the desks. An agent that waits for you is left
  alone. All of them are in the print.
- **Getting in.** While the camera is out, a card counts down ten seconds with **Get in the photo**, on a phone too. Before the flash you
  stand in the front row, or beside the camera where the floor is full, or you kneel before the first row where nobody would see you
  otherwise; the last seconds no name or bubble covers you. In the two and a half seconds after it you are a blur at the edge. Your character walking into the frame counts as well. If you do nothing, you leave no trace.
- **What shows.** Tired agents fall asleep, friends put an arm over a shoulder, rivals hold up rabbit ears, in a group somebody blinks and
  your pet is on its way out of the picture. The light is that of the hour the photo was taken. In October and at Christmas everybody
  wears the hats of the season, and a print keeps them for good (none with the **Office theme** set to None).
- **On the wall.** Each project room shows up to two prints, the newest one larger and with fewer heads than the photo itself. They take
  the place of the clock and the poster and hang beside the Christmas tree, not behind it. The older ones are in the open photo, with the
  arrows. There is one photo per room a day; a release always gets its own, in a brass frame. A room keeps its last eight. When the last person of a print has left the
  office it turns sepia, and if one of them comes back so do the colours.
- **Opening one.** Click or tap a print, or choose **Crew photos** in the menu of the room (**Room settings**, beside its name in the
  sidebar) or in the command palette. You see it large, with the day, who is who from left to right and how many are still here.
  **Save picture** makes a PNG that carries the day and no names. Nothing is uploaded.
- It takes the place of the confetti in that room. The cheers stay, and so does the banner, unless it would hang across the faces: then it
  leaves a few seconds before the flash. It pays no coins and counts for no achievement.
  Scratch jobs and Agent Hub jobs never cause a photo and are never in one.
- **In demo mode** all of it is made up. Three invented prints hang in two rooms, a pretend merge gets a crew together a little over a
  minute after the start and again every few minutes in another room, and you can get in. Nothing of it is stored, and your own prints are
  back when the demo ends.
- What is kept is a recipe, not a picture: the characters' names and looks, their places and poses, and the room's own name (shown only
  in this office), in `<data folder>/photos.json` (private, 0600). It keeps the last 60 prints, and those of releases are the last to go.
  It never keeps a branch, title, path or repository.

## GitHub in the office

No token and no internet: Busybits reads the calls in the transcripts (`gh pr create`, `gh pr merge`, `git push`,
`gh run watch`, `gh pr checks`, `gh release create` and the GitHub MCP tools) and their results.

| Event | What happens |
| --- | --- |
| PR opened or merged, release published | Confetti, everyone celebrates and a banner says why ("PR #12 merged!") for about 12 seconds. The first merge of the day in a room, and every release, bring out the camera instead of the confetti ([Crew photo](#crew-photo)) |
| Red CI | The room loses its power: two flickers, then it drops to under half its light with an amber emergency lamp over the door and a head torch on everyone inside (up to 12). The screens and the sign stay readable, a small beacon turns in one corner and a "!" bubble stays over whoever was looking. It lasts until a green CI or for 10 minutes |
| Incident (the CI is still red after the 10 minutes) | The light goes back almost to normal, the amber lamp stays on, and a red pin with the elapsed time ("12m", "3h") stays at the room sign until a green CI, or 24 hours |
| Green CI that closes an incident | Someone from the room walks to the breaker box beside the door and pulls it, the light comes back desk by desk, and then they celebrate. Up to 3 agents that were working in the room during the incident get a fix bounty (12 coins each, plus your usual 20% cut). Only if the incident lasted at least 2 minutes, at most 4 paid incidents per room a day and one an hour. A fix bounty comes out of the agents' work income, never from your wallet |
| Push | Just the notice and the feed |

The power cut is only a look: a room whose people went home is still dark in its own way (blue, no lamp, no torches), and
turning the lights off and on works as always. A few details:

- Whoever saw the green goes to the breaker, or the one who has worked there the longest. Anyone who is waiting for you stays
  where they are, and in an empty room the breaker goes up by itself.
- The scene is played only for something that just happened. When you open the page, or come back to the tab, each room is
  simply in the state it should be in. A project whose CI keeps flapping plays it at most once every 5 minutes.
- With reduced motion there are no flickers and no running light, only the states.
- Rooms of other computers go dark too, but only for the 10 minutes of the alarm: the incident is kept by the computer that
  saw it. Visitors of your building and the timelapse do not show the power cut.

### The chicken

There is one rubber chicken per office. It appears with the first red CI seen live: the elevator dings, there is nobody inside, only
a chicken with sunglasses, a sunburn and a small suitcase. It hops down the corridor to the desk of the agent that was looking and
stares at it.

- **It never blames anybody.** Its host is only the agent that was looking when CI went red. There are no coins, no achievements
  and no notifications, and nobody's reds are counted.
- **It moves at most every 10 minutes**, however often CI goes red. When its host leaves it stays on that desk; the next red takes it
  to somebody else. A red seen by an Agent Hub job only calls it to the reception desk; the demo and scratch jobs do not count.
- **Its holidays.** After three calendar days without a red CI it packs and takes the elevator. Every further day without a red brings
  one postcard, with special pictures on days 7, 14 and 30, and they hang on the kitchen fridge. Click the fridge, the
  chicken, or **Postcards from the chicken** in the command palette (`Ctrl/Cmd+K`) to open the album. The next red brings it back,
  sunburnt.
- Days are those of the office's time zone (the one of the weekly report). Where it is and its last 40 postcards live in
  `chicken.json` in the data folder of this computer. Reds of other computers cut the power of their rooms, but do not move it.
- In presentation mode the album says where it is without names, and visitors of your building do not see it.

Every project room that has seen a CI event also hangs a **"N days since red CI" plaque** under its sign, with the best streak
beside it in lighter ink. The flame lights up from 7 days. Days are whole local calendar days and the record lives in `incidents.json` in the data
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

## Walk your own office

Your character is yours to walk. Press **C** in the office, tap your character, pick **Walk around the office** in the command palette, or use the walking figure button on a phone. It stands up from the desk, the camera glides down to it and follows.

| Do | Keyboard | Phone |
| --- | --- | --- |
| Walk | **WASD** or the arrows | the thumb stick (it appears where your thumb lands, lower left) |
| Run | hold **Shift** | pull the stick far |
| Walk to a place | click the floor | tap the floor (a short tap in the stick's corner counts too) |
| Use what is in front of you | **E** or **Enter**, or click the tag | the large button, bottom right |
| Emotes | hold **Q**, point with the arrows, let go | the smiley button |
| Stop | **Esc** or **C** | the X button |

A small tag appears over the nearest usable thing in front of you, one at a time. What you can use:

- **Coffee machine, water cooler, vending machine**: the coffee machine pours two mugs onto a tray you carry in both hands; the cooler gives a cup of water and the vending machine a snack.
- **An agent that waits for you**: **Answer** opens its request while you stand next to it; the stamp is given right there.
- **An agent, while you carry a drink**: **Leave a coffee**. A heart pops, it says its catchphrase, a mug stays on its desk and its drawer shows one small mug for each coffee you brought. The count is kept on your computer's server, is capped at 9, is forgotten a day after the session leaves, and never pays or costs coins.
- **An agent with a finished turn**: **High five**, which also marks the turn as seen. **Any other agent**: **Greet**. **Agents at a match**: **Cheer**.
- **The pet**: pet it, or give it the snack you carry.
- **Sofas, armchairs, beanbags, benches, beds, the arcade and the game tables**: sit, lie down or stand at them; any movement key stands up.
- **The ping-pong table in the lounge**: ask an agent for a match (see [Play them](#play-them-for-a-coffee)). The small **chalkboard** beside it opens the record with everybody you have played.
- **Standup board, inbox, office doors, casino pieces, trophy case, week portrait, alumni frames, build sites**: opens what they stand for (doors toggle). An alumni frame opens the album on that person.
- **Reception elevator**: goes to the city.

The walk goes on outside: the glass doors of the entrance open for you, and the plaza, the street and the park can be walked with the keys, the stick or a tap. Out there: **Sit** on a bench, **Warm your hands** at the camp fire (at night, when it burns), **Feed the ducks** from the dock (not in winter, when the pond is ice), **Take the bus to the city**; in bigger offices, where the park has a bandstand, **Ring the bandstand's bell** (whoever of the office is outside waves). In winter **Throw a snowball** at somebody on a break outside (they throw one back) and skate on the frozen pond. When you stop outside, the character walks back in by itself. On a phone the camera keeps your character in the part of the office the cards at the bottom leave free; when a card of equal requests would leave less than about 40 % of the screen, it folds to one line for the walk and a tap opens it again.

While you walk the keys belong to the walk: **E** is the action key, with Shift held too (running), and the office's other letter shortcuts (F, T, L, O, M) wait until you stop; only **P**, the paper plane, works on a walk too. Presentation mode is on its button in the top bar. A locked door holds you until it has swung open. If you would stand right in front of an agent, the character takes one step aside before it waves or high fives, so both can be seen. Right after the start, and whenever you tap your own character, a tag over it says how to stop (**Esc**, or the X button on a phone; a tap on that tag stops too). Two minutes without input, Esc or C give the character back to its own routine (desk, coffee, nap, stamps) from wherever it stands. Walking is not available during a visit, in the timelapse or while you arrange a room. Agents never bump into you and never change what they do because you are in the way; with reduced motion on, the camera cuts instead of gliding.

### The paper plane

Press P when nobody is waiting (or during a walk) and a paper plane flies off: it lands on the floor, just for fun. With requests waiting, the plane takes you from one to the next and never answers anything for you.

### Your pet comes along

With a pet switched on, it comes along: it walks in your footsteps, sits when you stop and goes home when the walk ends. A sleeping one stays until you clap on the emote wheel. The cat looks at you before it comes, the parrot rides on your shoulder and nobody ever sees the turtle hurry. Whoever has waited two minutes may still borrow it. A paper plane thrown just for fun may be fetched: the dog goes at once, the cat looks and goes back to washing (the fourth time it lies down on it), the fox takes its time giving it back, the parrot flies and the turtle arrives when everybody has forgotten. An agent's request on the floor is never taken. The pet is off by default: the first walk offers it once ("Would you like company? Choose a pet").

## Play them, for a coffee

Walk to the ping-pong table in the lounge and press **E**. A small sheet shows up to four agents that are free now, with how they play and the record between you. Pick one: it takes a paddle, says something and hurries over. Until it is there you have the ball: a press sends it up, and a press as it comes back keeps it in the air, which is exactly the timing of a smash. Then it is your serve. First to five points, about a minute and a half.

| Do | Keyboard | Mouse | Phone |
| --- | --- | --- | --- |
| Move | **W** and **S**, or the arrows | the character follows the height of the pointer | drag with a thumb, anywhere |
| Swing, serve | **Space** or **E** | click | the big button, or a tap anywhere on the office |
| Leave (the score is kept) | **Esc** or **X**, or walk away: hold the key that leads away from the table | | the X button |
| See who rang | **B** | the bell on the board | the bell at the top |

The first match shows you all of this in pictures, one thing at a time, and never again.

- **Moving is enough.** Whoever stands where the ball arrives returns it. The ring on the table shows where it will land, and the shadow how high it is.
- **A swing just as the ball reaches you is a smash**: faster, flatter, with a spark. Too early or too late only lifts the ball, slow and high, and the other one can punish it. The bar at the top says which of the two it was.
- **The ball goes the way you are moving** when you hit it. Rallies get a little faster every six hits.
- **Everyone plays like themselves.** A competitive agent smashes more, a calm one hardly misses, a sleepy one reacts late, and one with a nearly full context gets worse. One you beat three times in a week has been practising.

**Real life goes first.** Only agents that could join a game of their own can be asked, never one that waits for your answer. The moment one gets work it drops the rally and runs back to its desk, and a party of the office takes it along too. Nobody loses: the score stays on the board of the empty table for 24 hours, and going on is the first thing the sheet offers. When somebody needs you, a small bell on the score board shows how many: press it and the match waits while you answer. Up to two free agents come to watch, and cheer. The cards of those requests fold away while you play. They come back when the match is over, and for a moment they can only be seen: a swing that comes too late never answers anybody. Open a window, somebody's file in the sidebar or a text field in the middle of a rally and the match waits; press the office, or **Esc**, and the rally is played again. So does a tab you leave for a while. If presentation mode hides the agent you are playing, the match ends at once and its name goes with it; the score is there again when the agent is.

**The stake is a coffee, never coins.** When you win, the agent's mug, with its initial, stands on your desk in My office until the end of the day (three at most). When you lose, a note hangs on that agent's desk: carry a coffee there and leave it, and you are even. A debt nobody paid is forgiven after a week. There are no coins and no achievements in it. The record stays on your computer's server (`plays.json` in the data folder, at most 200 sessions); in the demo it is kept in memory only.

## The round: one request after the other

When several agents wait, tap **+N more** on the call-bell card, flick that card upwards, press **P**, or pick
**Throw a paper plane** in the command palette. **Answer one at a time** on a card of equal requests starts it too, with
each of those agents as a stop. The oldest request opens, a paper plane flies to who asks, and after your answer the next
one comes by itself. A request with less than 30 seconds left goes first, and agents that
ask for exactly the same thing are one stop, on their group card.

The camera goes to who asks, and P works while you walk too. A strip stays at the top while the round is on: the face and name of who asks, the room, how many are left, **Skip** and
**End**. End (or Esc, or opening something else) ends the round and changes nothing; **P** again skips, like **Skip**. When
nobody is left it says so and the drawer closes.

It never answers for you: it waits while a field has text or an answer is on its way, and does not move on while nobody
has touched the page for a minute.

## Limits

- Busybits shows only **open** sessions and only what the tools write to disk; formats are not a documented contract and
  can change between tool versions.
- Social life, coins and personalities are a show: they have no effect on real agents. The hangouts are simulated by the page; the agents' wallets, purchases and traits live on the central ([[Achievements and Economy]]).
- Timelapse and stats only cover the time Busybits was running.

Next: [[Social Life]], [[Agents and Sources]], [[Settings Reference]].
