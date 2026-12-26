# Buildings and teammates

A **building** is a small group of people (a team, a family, friends) who can see, in their own Busybits, that the others are
working, without seeing what on. Each person has one **floor**: their own office with all their machines. A building server,
run by whoever creates the building, relays the floors between people.

![The Buildings window: the floors of the other members, with a read-only view of one floor](images/buildings.png)

Buildings are **optional**. With no building linked, Busybits makes no outbound connection, writes no new file and looks
exactly as before. Try it without a server: **Settings › Demo mode** shows a fictional building.

## Turn it on

You need the building server's address and a link code (generated on the server's web page). On the machine that runs your
**central** office (never a satellite):

```bash
echo "<code>" | busybits building add https://buildings.example.com
busybits building list                      # id, address, account and status
busybits building remove <id>               # or the server address
```

The code is read from standard input, never an argument, so it stays out of your shell history. Busybits must be running; no
restart is needed. The address must be `https` (a loopback address is the exception). Linking the same account to the same
server again replaces the old link. Invitations and members stay on the building server's page; the window links to it
(**Manage on the building server**).

## Use it

1. **Choose what teammates may see.** Everything is hidden by default. Right-click a room (or use its gear, or long-press on a
   phone) and switch **Visible to the organization** on. The switch is per room; an agent follows its room.
2. **Browse floors.** The **Buildings** button (shown only with a building linked) opens the **Floors** tab: pick a member to
   see their floor on a read-only canvas. A member who is offline shows as offline with no floor.
3. **Send a request.** On a teammate's card choose **Send a request** and write up to 2000 characters. They see it in their
   **Requests** tab and can **Forward to the agent** (they edit the text first, and the agent is told who it came from),
   **Reply** or **Dismiss**. **A request never enters an agent's session by itself.**
4. **Rename a building you own.** In the Buildings window, **Rename** (Renomear) next to the name of a building you own opens an inline
   field (up to 60 characters; spaces at the ends are trimmed, tabs and invisible characters are refused with a message) with Save and
   Cancel. The new name shows at once and your teammates get it on their next sync. You can do it from the phone or any browser signed
   in on the remote port. A building server that does not have the rename route yet answers "not available" and the field goes away.

## What teammates see

| Item | Hidden room (default) | Visible room |
| --- | --- | --- |
| Room name | generic: "Private project 3" | real name |
| Agent seat, character, kind, and state (working, waiting, done, failed) | yes | yes |
| Agent title | no | yes |
| Agent name | made up by the teammate's Busybits | your agent's real name |
| Agent look | random | the same as yours |
| Path, repository, branch | never | never |
| Chat, transcript, tool calls, terminal | never | never |
| Files, images, accounts, emails, session ids | never | never |

Only rooms that hold at least one agent are published. Your Busybits filters the floor **on your machine** before anything
leaves it, so the server never receives the real values of a hidden room. A teammate also sees your character, display name,
GitHub login, online state and counts of rooms and agents in a profile card. The look of an agent is drawn from a salted hash
(`look-salt`, a random secret stored only on your machine and never sent), so nobody can recognize a project from a published
look. Details: [[Security and Privacy]].

## Status

`busybits building list` shows one of these for every link:

| Status | Meaning | What to do |
| --- | --- | --- |
| `up` | The server answers and your floor is published | Nothing |
| `down` | The server cannot be reached; Busybits retries with growing waits (2 s up to 60 s) | Check your network or the server. Your own office keeps working |
| `revoked` | The server no longer accepts this link | `busybits building remove <id>`, then link again with a new code |
| `update` | The server speaks a newer protocol than this Busybits | `busybits update`, then restart |

## Limits

- The link token lives in `<data dir>/buildings/links.json` (folder `0700`, file `0600`). Do not copy it to another machine;
  link that machine itself.
- If a teammate is offline a request fails with "offline"; the server does not queue request texts. Requests are kept only on
  the two machines, up to 200 incoming and 200 outgoing.
- A request aimed at an agent does not survive a Busybits restart (an old agent target may show as unknown).
- Turning a room back to hidden takes effect on the next publish (a couple of seconds); what teammates already saw is not recalled.
- The building server lives in its own repository (private); how to run one is in its README.

Full reference: `docs/buildings.md` in the source repository.

## Seasons in the city

The city takes the season of your office (Settings, Appearance, Outdoors, or the calendar when it is on automatic): its lawns,
gardens and trees follow it, and in winter snow lies on the ground and on every roof.

## Light social in the city

If your building server says it supports it, the city also has: a heart on any building that is not yours (the count shows on its sign), a wheel of ten greetings (key **G**), a stamp at a door (key **C**, within 2 steps or inside, one per building per day, never showing who), profile cards, **Report** and **Block** on a player's card (report first: after a block the server cannot take a report any more), and a "While you were away" card with visits, hearts and stamps when you connect. Blocked players are listed, with **Unblock**, in Settings › Buildings. Without that support none of it appears. See `docs/buildings.md`.

## City status: in progress

The original upstream **Habblaud World** (accounts on `server.habblaud.com`) was removed from Busybits. `HABBLAUD_WORLD`, `HABBLAUD_WORLD_URL` and `HABBLAUD_WORLD_DEV` are ignored (with one warning at startup). The city that remains is the one of your linked building servers: see [[Buildings and Teammates]] and `docs/buildings.md`; nothing is sent to a world server any more.

Next: [[Guided Install Join a Building]], [[Multiple Machines]].
