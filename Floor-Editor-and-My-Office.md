# Floor editor, My office and the catalog

Every project room can be arranged: move furniture, add pieces from a catalog, hang things on the wall, lay rugs and change the room's
look. **My office** (your own room, with your desk and the inbox), the **lounge** and the **rooms the agents bought** can be arranged too. This page also covers pinning a
character, declaring a team roster and custom rooms.

![Editing a room: the catalog panel on the right, a ghost piece following the pointer](images/floor-editor.png)

## Turn it on

Right-click a room (or use the gear next to its name) and choose **Edit room**. For your own room choose **Edit my office**. The lounge and the bought rooms (gym, library, game room, nap room, second restroom, second lounge) have the same **Edit room**.
Editing works on the computer that runs Busybits, or from another computer over the remote port with a login and any control feature (`permissions`, `messages` or `terminal` in `HABBLAUD_REMOTE_ALLOW`): on a phone, a touch-only device or a view-only remote session the floor shows as arranged but has no edit button.

## Arranging

- **Move:** drag a piece; it snaps to the floor tiles. The ghost is green where it can be dropped and red where it cannot
  (the bottom bar says why: it overlaps another piece, blocks the door, leaves a seat nobody can reach, or leaves the room
  with no seat). A desk takes its chair along; hold `Alt` to drag the desk alone.
- **Rotate** (`R`) turns pieces that have more than one drawing (chairs, desks, armchairs, sofas). **Remove** (`Delete`),
  arrow keys nudge one tile, `Tab` walks through the pieces, **Duplicate** (`Ctrl+D`), **Undo** and **Redo** (`Ctrl+Z`,
  `Ctrl+Shift+Z`) cover the whole session.
- **Done** (`Enter`) saves; whoever sat on a chair that moved walks to it, and whoever lost a seat picks another.
  **Cancel** (`Esc`) discards. **Reset room** returns to the layout Busybits generated. Nothing changes for the agents
  while you edit.

![Your own office in edit mode, with the style tab](images/my-office.png)

## The catalog

While a room is edited a **Catalog** panel sits on the right, with tabs by category (Work, Seating, Storage, Plants, Kitchen
and fun, Gadgets, Wall, Rugs, among others) and every piece drawn as it will look. Click a piece and it follows the pointer
as a ghost; click the room to drop it (`Esc` puts it back). From the keyboard, `Enter` on an entry places it in the free spot
nearest the middle. A room takes up to **80 pieces, 16 wall items and 8 rugs**; at a limit the bar says so.

**Paid items.** Desk, office and common items and each room theme appear in the same list, locked with a price. Picking one opens a
**Buy** button on its card (a locked theme shows its banner with Buy at the top); you pay with your own coins ([[Achievements and Economy]]). Objects the agents bought for the shared zones ([[Shared Goals and Pools]]) show **Move ...** buttons that put them in another free slot of their zone;
they cannot be sold or deleted. A room layout with a furniture kind this version does not know loads without those items instead of
being rejected whole.

**Wall items** (whiteboard, window, clock, posters, painting, TV, mirror, shelf) slide along the back wall in half tiles; a
wall item cannot be dropped where the room's side would hide it. **Rugs** lie under the furniture: click to select, drag to
move, pull the bottom-right corner to resize.

The **Style** tab sets the room's look: one of the ten themes, the floor (marble, carpet, wood, checkered, white tile,
concrete), the wall pattern and color, and the color of desks and chairs. Style changes are part of the same edit.

## My office

Same tools and undo, and **Reset room** returns to the office Busybits draws. It is saved in the same file as the other
rooms. Two rules keep it working: your own desk and chair stay (you can move them, with the chair following, but not remove
or turn them) and the two tiles inside the glass door stay free with a way to your chair. The door, the sign and the waiting
queue stay where they are. Nobody but you sits there, so extra chairs are decoration, and it has no theme (the Style tab sets
floor, wall and colors).

## The lounge and the rooms the agents bought

Same tools, undo and **Restore room**. The three-tile passage of the lounge (or the door of a bought room) stays free, and a
seat, a use spot or an end of the table tennis table has to stay reachable. Things keep working where you put them: a sofa, armchair,
beanbag, arcade, shelf or table tennis table takes its seats and use spots along, and the agents walk to the new spots after
**Done**. These rooms have no theme to pick: the Style tab sets the floor and the wall. A bought room starts empty (the agents
furnish it), so what you add is yours and what the agents bought is theirs:

- **What the agents bought can only be moved.** The big TV, the pooled sofa and arcade, the coffee machine and the furniture of a
  bought room (a treadmill, a bookshelf, a bed...) are not pieces of your arrangement. They keep their **Move ...** buttons in the
  bar (the buttons of the room you are editing), and they cannot be removed or sold. While you edit, the editor keeps free the
  tiles they stand on and the tiles they are used from, so a funded object always finds its place. The server enforces it too:
  a saved arrangement that holds one is refused (`move-only`).
- **The Big TV** still takes the place of the wall TV, on the spot where the TV hangs in your arrangement.
- The arrangement is stored in the same `floor-layout.json`, by area (`core:lounge`, `room:gym:1`...). **Restore room** (and
  Done after it) returns to the generated room.
- Reception, the main restrooms and the kitchen cannot be edited. The casino can, with its own rules (next section).

## The casino

The casino (the double room, 32 x 12 tiles) has **Edit room** too, but only its **decor** moves: the palms, the two VIP sofas,
the velvet ropes, the decorative craps table, the red carpet runner and the chandeliers, always inside the hall. Drag a piece
(or select it and use the arrow keys, `Tab` to go to the next one); the green or red square shows where it would land, and the bar
says why a move is refused. There is no catalog, and nothing turns, is removed or is duplicated: the casino keeps its approved
furniture and you only arrange it.

- **The gaming stations stay.** The slot machines, the roulette, blackjack and poker tables, the cashier cage, the jackpot
  board and the bar cannot move, and neither can the staff, because the dealers and the croupier work at them and the agents
  walk to them. Clicking one tells you so. No coin, purchase or game rule changes.
- **The walkways stay open.** A piece cannot stand on a station or a person, and a move is refused when it would cut the way
  from the door to any station, post or the doorway itself (the same walk check the funded objects use).
- The arrangement is stored in `floor-layout.json`, in its own `casino` section keyed by area (`room:casino:1`), as the places of
  the pieces you moved. A casino nobody arranged (and any old file without that section) is generated as before, and
  **Restore room** returns to it.

The arrangement is kept in `floor-layout.json` in the data folder, per project folder (or per custom room), so it survives
restarts. A room nobody edited is generated exactly as before. Teammates in a building still see generated rooms: nothing
about an arrangement is published.

## Characters, names and the declared team

**Edit character:** open a main agent's details and click the pencil next to its name. Change the name (up to 24
characters, no repeats), randomize, pick skin, hair, beard, eyes, top, bottom, shoes, accessory and the masks and helmets,
then **Save**: the project's next session arrives as this character. **Back to random** undoes it. **Settings › Characters ›
Default style** pins appearance parts for new agents. Choices are stored in `names.json` and expire after 60 days without
use. The pencil needs local access (same safeguard as the terminal).

**Declared team (optional):** give your regular agents a fixed name and role, so you always know who is who. Open an
agent's details and click **Pin to the team**: the name (prefilled with the current one), a role (up to 32 characters) and who
it applies to: sessions in this folder, sessions with this title (once it has one) or this subagent type. The agent's current
look is saved too, and a pinned agent shows **Remove from the team**. **Settings › Agents and sources › Team** lists every
entry with edit and delete. Only this computer can do it (same safeguard as the terminal).

On a central, the same card works for agents of paired machines (satellites): the roster lives on the central and names every
agent the central's office shows. The pin form fills the machine in for you and says so in "Applies to" ("Sessions in this
folder: /work/shop · Machine WSL"; the folder, title or type is read on that machine), and Settings › Team shows the machine
of each entry. A satellite's own `team.json` keeps working for what its own screen shows; on the central, an entry for that
machine wins.

*Advanced:* it is all stored in `team.json` in the data folder (`~/.habblaud`). You can write it by hand instead; the file is
the source of truth, so hand edits and the interface coexist (entries the app ignores stay in the file untouched):

```json
{"members": [
  {"name": "Renato", "role": "Tech lead", "folder": "/work/shop", "look": "m", "seed": 123456},
  {"name": "Tati", "role": "Product owner", "title": "Roadmap planning"},
  {"name": "Gus", "role": "Reviewer", "agent": "code-reviewer"}
]}
```

- **Matching** (at least one key per entry, every key given must match): `folder` is an absolute folder (main sessions in or
  inside it), `title` is the session title (ignoring case), `agent` is the subagent type (an entry with `agent` matches only
  subagents). The most specific entry wins (title 4, agent 2, folder 1); a tie goes to the first listed.
- **Machine** (optional, central only): `machine` is the id of a paired satellite. The entry then names the agents of that
  machine (the `folder`, `title` or `agent` are read there) and never a local agent; an entry without `machine` only names
  agents of this computer, as before. It must be a machine id (12 characters), otherwise the interface refuses it. Same rules as
  for local agents: the most specific entry wins, one agent per entry, and a character you chose in the editor wins.
- **Look** (optional): `look` (`"f"` or `"m"`), `seed` (32-bit integer) and `parts` (as in the editor).
- It shows on the character, the sidebar badge, the details card, the terminal header and the hover card. A character you pick
  in the editor beats the roster; **Back to random** gives the declared name back.
- The file is re-read within about 2 seconds when you save it. An invalid entry is ignored (one line in the server log) and
  the others keep working; a file that is not `{"members": [...]}` is ignored as a whole. There is no per-project file.

**Custom rooms and favorites:** every live main agent has a star (when message access is enabled). The first click creates
**Favorites** and moves the agent there; with several rooms it opens a room menu (including **New room...**). Right-click a
custom room to rename or delete it. Custom rooms are visual seats only: agents keep their project room for grouping, history
and stats. Stored in `favorites.json`.

## Limits

- Teammates in a building cannot see your arrangement ([[Buildings and Teammates]]).
- Editing needs a desktop browser (either on the local computer or over the remote port with login and a control feature); phones, touch-only devices and view-only remote sessions see the result only.
- Rotation applies only to pieces with more than one drawing.

Back to [[The Office]].
