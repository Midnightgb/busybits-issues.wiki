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

## City status: in progress

**Habblaud World** is an online pixel-art city where every Busybits office becomes a building, lit up live while the agents
work. It is **in progress and off by default**: `HABBLAUD_WORLD=1` turns it on; even then **nothing leaves your computer until
you create an account and sign in**, and access is granted from a waiting list. When it is on, a city button in the top bar
opens the World window (local computer only, never through the phone port).

- **What is sent:** the theme, one floor per open room (with a random code that changes every day) and, for each agent, the
  tool, the status, the appearance, a made-up name and the band of tasks completed that day. Paths, project names, titles,
  commands, messages, code, cost, model, branch and your Claude account **never leave**. **See what was sent** shows the exact
  JSON of the last upload.
- **Account:** e-mail, a player name (3 to 20 characters), a password of 12 or more characters, a 6-digit e-mail code and
  acceptance of the Terms. Up to 3 computers per account.
- **You control it:** visibility (live or discreet), closed to visits, hide your country, tokens only in bands, leaderboards
  and knock-on-the-door only if you turn them on. **Pause**, **Leave the world** and **Delete account** are one click away, and
  **Download my data** exports what the world keeps.
- **In the city:** walk with arrows or WASD, enter a building's door to visit its owner's live office read-only, like a
  building, greet with ready-made phrases, knock, leave a stamp. There is no free text anywhere besides your name.
- The World only works if buildings are truthful: sending invented or inflated data breaks the Terms and gets the account
  banned.

Variables: `HABBLAUD_WORLD`, `HABBLAUD_WORLD_URL` (default `https://server.habblaud.com`), `HABBLAUD_WORLD_DEV` (local world
server without TLS, for development). Full privacy list: `docs/world/privacidade.md` in the source repository
(in Portuguese).

Next: [[Guided Install Join a Building]], [[Multiple Machines]].
