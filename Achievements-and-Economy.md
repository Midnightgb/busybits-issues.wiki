# Achievements and economy

Busybits keeps a small economy on top of the office: **you** earn coins while your agents work, **the agents** earn and spend their own
coins, and both of you collect **achievements**. It is a layer of play: nothing here changes what your real agents do.

This page is the reference for your wallet, the shop, the achievements, the agents' wallets and the Economy window. New to all this?
Read **[[How the Economy Works]]** first. The other parts live on their own pages: [[Shared Goals and Pools]] (collections, chip in,
Buy now, the building account's pools) and [[Casino]].

The in-app texts follow your language (Portuguese, English, Spanish or French); this page quotes the English labels.

## Your coins

You earn coins automatically:

- about **1 coin for every 6 minutes** in which at least one agent is working or waiting (the count is not multiplied by the number
  of agents);
- **1 coin for every 5 messages** you send from the office, up to 40 coins a day;
- **your cut of what the agents earn**: 20% of what they earn by working (tasks, turns, deliveries and their end-of-day salary), never of
  their bet winnings;
- **achievements** pay coins when a tier is reached (see below).

Your balance is in the top bar, next to the trophy. If the wallet backend cannot be reached, the events wait in a buffer for up to 7
days and are sent later.

**Where the wallet lives.** On a computer that is not linked to anything, the wallet is a file in the data folder
(`economy.json`). When Busybits is linked to a building-server account that supports the wallet, the coins, achievements and items kept on
this computer move into the account **one time** and from then on the account is the wallet, so the same coins show on every machine you
link. The move is safe to repeat (a crash in the middle sends the same request again and nothing is counted twice) and `economy.json` is
never deleted (a copy stays as `economy.pre-merge.json`). Unlinking leaves the wallet read-only with the last balance it had. Set
`HABBLAUD_ECONOMY_BACKEND=local` in the env file to keep the wallet on this computer and never touch an account ([[Settings Reference]]).

## The shop: you buy where you pick

There is no separate shop screen. Paid things sit, locked and with a price, next to the free ones where you choose them:

- **Clothes, haircuts, dyes and masks** in the character editor (**Settings › My avatar**). Picking a locked piece shows it on the
  preview, with a **Buy 🪙N** button beside it (or **🪙N short** when you cannot afford it) and your balance above. Saving an avatar that wears a
  paid piece you do not own is refused with "Buy ... to use it."; a piece you already wear keeps working. Free styles always save.
- **Desk, office and common items and room themes** in the office editor ([[Floor Editor and My Office]]): the locked item opens its Buy
  button on the card; a locked theme shows its banner with Buy at the top.
- **Pets** in **Settings › My avatar › Pet** ([[The Office]]).

What the catalog sells, with the price range of each group:

| Group | What | Coins |
| --- | --- | --- |
| Clothes | varsity jacket, poncho, lab coat, plaid kilt, wizard hat, cat ears, crown, scarf, satchel, cape (drawn in fixed colours, so no colour picker shows) | 40 to 120 |
| Masks | twelve themed ones: Venetian, kitsune, oni, luchador, ninja wrap, plague doctor, hockey, robot visor, calavera, hero domino, steampunk gas mask, astronaut visor | 45 to 120 |
| Haircuts and dyes | four haircuts, four dyes | 15 and 20 |
| Desk items | lamp, rubber duck, robot figurine, cactus, snow globe, retro radio | 25 to 90 |
| Office items | aquarium, grandfather clock, bean bag, floor lamp | 120 to 220 |
| Room themes | the nine themed offices | 250 each |
| Pets | bunny, hamster, turtle, fox, parrot and **Clawd, the Claude pet** (the cat and the dog are free) | 300 to 600 |
| Consumables | coffee, snack, energy drink (agent-only) | 2 to 4 |
| Casino perks | lucky charm, daily free chips, loss insurance, VIP pass ([[Casino]]) | 1,500 to 4,000 |

Teammates in a building see you **without** the mask for now.

Rooms and objects for the whole office (a gym, a big TV, the casino...) are not bought from a card: they are shared goals, paid by the
agents, by you or, with a building account, in one go with **Buy now**. See [[Shared Goals and Pools]].

## Achievements

The **trophy button** in the top bar (and **Achievements** in My avatar) opens the window: how many you have earned and the coins they
paid, then your **showcase**, then the grid. It is a floating window like the terminal, not a pop-up: drag it by the title bar, resize
it, maximize it, and keep using the office behind it (Esc or the close button closes it; its place and size are remembered in this
browser). Opening it again just brings it to the front. On a phone it fills the screen.

- **Tiers.** The 31 achievements you can climb have five steps: bronze, silver, gold, **ruby** and **diamond**, each paying coins (ruby
  pays about twice the gold step, diamond about four times, never more than 2,000). The others are single-step. The catalog has 87
  achievements; 33 of them are **hidden** and show as `???` until you earn them. A step you already earned never goes away: if a threshold
  is ever raised, you keep the tier and are not paid for it again, and the progress bar simply points at the next step. Examples of a
  climb: "tool calls" is 5,000 / 25,000 / 250,000 / 1,500,000 / 6,000,000 (the three top steps were raised so they stay a long goal; a step you
  already earned is kept); "tool calls in a single turn" is 1,000 / 3,000 / 10,000 / 30,000 / 100,000; "tasks closed" is 10 / 100 / 1,000 / 5,000 / 20,000.
  Ruby badges have a deep red frame and diamond badges an icy white-blue one, both with faceted stones.
- **Rooms that work.** Three achievements come from the rooms the agents bought, counted on the central from the agents' real state (never from the browser, so several tabs cannot farm them) and paid by the same engine and the same daily limit as the rest. **Power nap** counts the times a tired agent (context at 75% or more) stays idle for 3 minutes while the office owns a bed, once per tired episode (1 / 10 / 50 / 200 / 1,000). **Second wind** (hidden) is a tired agent recovering within 15 minutes of such a nap. **Fully furnished** counts the bought rooms whose every piece of furniture is funded (1 / 2 / 3 / 5 / 6). Demo agents never count.
- **Patron and Alumni wall.** **Patron** counts the collections your agents finish for a shared object or a bought room (the ones that show their donors, on hover or tap for an object and on the plaque for a room; 1 / 3 / 6 / 9 / 11, and each shared item or room counts once, so the top step means every one was funded). A goal funded only with your coins or the house money does not count, and neither do demo, Agent Hub or scratch agents. **Alumni wall** counts the agents that earned a frame on the alumni wall when they left (1 / 5 / 20 / 60 / 150): the wall keeps only the last 12, but the achievement remembers every frame, once per agent. Both are counted on the central, once per shared item or agent, so a restart or an agent returning never pays twice.
- **Everyday and hidden ones.** Sixteen more, nine hidden, come from daily use. Everyday: **Closed door** (close a room door), **Name on the door** (rename a
  room, favorites and custom rooms included), **Masked** (wear a mask), **Wardrobe** (own 5 / 15 / 30 / 50 / 100 clothes, haircuts or masks),
  **Week in review** (open 1 / 4 / 12 / 26 / 52 different weekly reports), **Regular** (open the office 7 / 30 / 100 / 200 / 365 days in a row)
  and **Note read** (read 1 / 10 / 50 / 250 / 1,000 leader notes). Hidden: **Left on read** (an agent waiting for you over an hour),
  **Peaceful office** (three or more agents idle on a weekday between 10:00 and 17:00), **Door slam** (close the door on a room with three or
  more agents), **Marathon** (one agent working 6 / 12 / 24 / 36 / 48 hours in a row; pauses under 10 minutes do not break it), **Tool storm**
  (1,000 / 3,000 / 10,000 / 30,000 / 100,000 tool calls in one turn), **Two computers, deep in the night** (agents working on two machines
  between 2:00 and 4:00), **Big spender** (buy the most expensive item you can buy yourself), **All-nighter** (an agent starts before midnight and
  goes on past 6:00) and **Insomniac** (answer an agent between 2:00 and 5:00). The whole batch pays 9,070 coins once every step is reached.
  Night and weekday rules use the clock of the computer that runs the central. Doors and names changed on a paired computer count on the
  central too. Demo and scratch agents never count.
- **Tabs:** All, Earned, To earn and Hidden, with progress bars.
- **Showcase.** Three slots shown as a profile-card preview: click a slot, then an earned badge; click two filled slots or drag to swap;
  **x** clears one. Profile cards in a city show the badges their owner published.
- **Trophy case.** In the reception, a glass-front wooden case stands against the wall under the sign (the reception wall has no free
  2-tile stretch left, so it stands on the floor instead of hanging). It shows the badges of your showcase as tiny 8x8 icons whose plaque
  is framed in the tier colour (bronze, silver, gold, ruby, diamond). Only badges the wallet confirms as earned are drawn, with no
  counters, dates or names; an empty place is a dark felt rectangle. When you open the office with a ruby or diamond tier this browser
  has not seen before, the case glints once for 400 ms (it stays still with reduced motion). It is read-only and pays nothing; it shows
  your own showcase, not a visitor's.
- **Unlock toast.** The first time a tier is reached you get a gold-bordered toast with the badge and the coins, with a short sound. A
  tier that was already earned in the wallet this page had does not toast again; the first sync of a page stays quiet.
- **A badge comes home.** The same moment is played in the office. A ribboned capsule races through the pneumatic post to My office and
  lands on your desk, its lid jumps off, the badge rises and turns once in the light, and then it flies to the trophy case in the
  reception. Each tier adds something to the one before it:

  | Tier | What it adds |
  | --- | --- |
  | Bronze, and badges with a single tier | The capsule, the badge over your desk and a burst of paper |
  | Silver | A ring of light on the floor and two colleagues who clap at the door |
  | Gold | Rays, a line that lights up from end to end, and a cheer from every agent with nothing to do |
  | Ruby | The light of the room goes down, paper falls in the whole room and a small crowd gathers outside |
  | Diamond | The capsule crosses the whole line, light falls through the windows onto the lawn, confetti in every room, and a banner with the badge high on the wall of My office until midnight |

  A **hidden** achievement comes in a black capsule that shakes with a "?" and opens in violet smoke. Several badges at once share one
  show: the best leads and the others stand around it. Agents who work, wait for you or wait for a shell are never called and never
  cheer. When the light goes down it stays bright in the corridor, where people wait for you, and it does not go down at all while a
  request runs out in less than 30 seconds. The camera never moves: when My office is outside the picture, or a window lies over it, the
  toast gets a button **See it in the office**, and the show waits about 20 seconds for you. Only the toast appears in presentation
  mode, in the time-lapse, in a visit and in the first 10 seconds of a page. With reduced motion the badge stands still over the desk for
  five seconds. It moves no coin.
- **New badges twinkle.** The badges you have not looked at yet stand on top of the trophy case and twinkle until you open Achievements.
- **"New" dot.** After the toast, the badge you just earned is marked with a dot and a **New** tag and listed first in its tab, and the
  trophy button keeps its red dot until you close the window after seeing it. Which badges you have seen is remembered **in this browser
  only** (the first time, everything already earned counts as seen).
- **Retroactive unlocks.** When Busybits first sees a counter that already has progress (for example the agents it had seen before this
  version), the tiers that progress already reached are paid once, with a lifetime cap of 300 coins. Reaching a first tier as it happens
  pays in full. At most 1,000 coins a day come from achievements; the rest is owed to later days. The Achievements window header shows how many coins were really paid next to what your earned steps are worth ("800 paid of 3820"), so the gap is what is still owed.
- **Demo agents never count.** Demo agents, local or from a satellite in demo mode, never move a counter, a wallet or an achievement.

## The agents' economy

Every agent has its own wallet, kept on the central (the file `economy-wallets.json` in the data folder), not in the browser. An agent
arrives with 100 coins (a subagent with 50). It earns coins from its work: a task done, a turn handled, a subagent's delivery and a
**salary** at the end of the day (2 coins per 10 active minutes, up to 120 a day). An agent always keeps a **cushion** of 50 coins that it will not spend on a pool or wager. You get 20% of what it earns by working. A **fix bounty** is one more way: when a red CI turns green after at least 2 minutes, up to 3 agents that worked in the room during the incident each receive 12 coins (a 15-coin delivery, 3 of them to you), at most once an hour per room and 4 times a day; it is paid from the agents' own wallets, never from yours, and the **Firefighter** achievement counts those incidents. When an agent
leaves, its prorated salary is paid and what it **earned by working** goes to you once. The central keeps, per agent, how much it earned by work (tasks, turns, deliveries, awards and salary, after your cut) and has not spent since; with a **building account** a leave sends you at most that much, and never more than the balance above its start coins. Casino cash-outs, bets won from another agent and anything else that did not come from work never reach your account this way. Every spend or lost bet takes from the work coins first, but chips bought with work coins give that much work back when cashed out, so a break-even casino visit costs nothing (only winnings beyond it stay non-work). With the **local wallet** the earlier rule stands: everything above the start coins goes to you. A wallet from before this was tracked starts from the lowest of its balance and its "earned by working" counter, both above the start coins; a brand new agent starts at 0.

**Standup board.** A cleared daily standup board (see [[The Office]]) pays each agent that completed a note the same 10 coins as a task
(8 to the agent, 2 to you, through the usual cut: no new credit reason) and puts 50 coins of house money into the open room
collection with the least left to raise. Those 50 are not minted for anyone and not a wallet event; the house gives at most 50 a day,
which is under half of one agent's daily salary cap (120) and well under the 500 coins a day the economy lets reach your wallet
from credits. Consecutive cleared days build the **Standup streak** achievement.

**What agents buy.** At moments such as finishing a task, after 45 minutes of work, becoming idle, starting to wait or a new day, an
agent decides whether to buy: a coffee, a cookie or an energy drink (a short animation at the desk), desk items (4 slots, no duplicates)
and wardrobe accessories (one per body part). Its personality tilts the decision. What it buys is its own and is drawn on its desk; when
it leaves, the desk items go to your storage. Agents with a style trait (Vanity, Fashion) sometimes restyle themselves at a new day or
when they go idle: clothes they own (free), a haircut (15 coins) or a dye (20 coins), at most once every 3 hours, shown as a sparkle
bubble. Skin and eyes never change. Every agent also buys a **first piece of clothing** once it has coins to spare above its cushion
(the central boosts the clothing wish for that first piece only; savers, with their higher aversion, take longer) and wears it as soon as it
buys it. Payday (when the end-of-day salary lands) and a failed tool (only for the anxious) are shopping moments too.

**Personalities.** Each agent has traits drawn once: the ones in [[Social Life]] plus **Anxiety, Collector, Minimalism, Generosity,
Fashion and Superstition** (it touches the machine, wears a lucky item and has favorite numbers; it never changes anybody's odds). Agents that already existed keep the traits they had (the central stores the first draw in `personas.json`), so adding traits
never re-rolls anyone. In the agent's details, **Reset personality** (owner only, with a confirmation) draws new traits and keeps coins,
items and look.

**Purchase history.** The agent's details have a **Purchases** section: balance, what is on its desk and a paged list of its
consumables, desk items, accessories and shares of pooled goals.

## The Economy window

The **coin button** in the top bar, next to the trophy, opens **Economy** (read-only), a floating window with the same controls as Achievements (drag, resize, maximize, the office stays usable behind it):

- **Summary:** four big numbers (coins held by all agents, your balance, your cut today and this week, coins sitting in open shared
  goals), a headline such as "2 agents broke", every agent as a bar sorted by balance (broke ones in amber with a "broke" tag, the top
  3 marked; tap one to open its details; only agents that are in the office now are counted, and the wallets of agents that already left
  are noted apart under the first number) and today's flows (earned by agents, spent in the shop, spent on shared goals, moved in bets,
  paid to you). Once the office has a casino, a **Casino** line adds what the house made today and the biggest winner and loser.
- **Rooms:** every room item of the shop (a second lounge and restroom, a gym, a library, a game room, a nap room and the casino) with its
  price. **Start collection** opens the goal for that room so the agents can pool the coins, and shows the coins gathered so far and
  the progress while it runs. The button is greyed out, with the reason written under it, when a collection for that room is already
  running, when the office already owns the room or when there is no free cell (the casino needs two free cells side by side). The
  reason is also read by screen readers, and the tab works at phone width.
- **Spending:** the open pooled goals with their progress and the latest purchases of every agent. Above "Recent purchases" you can
  filter by category (chips, several at once), by agent and by period (Today, 7 days, 30 days, All); a line shows how many purchases and
  how many coins match, and **Clear filters** resets it. The choice is remembered on this device.

**First-run guide.** The first time you open Economy (and again after you clear this browser's data), a short three-step guide appears
inside the window; it is not a modal, so the rest of the window and the office stay usable. Each step points at the real control with a
ring that has a thick double outline and a step number, so it does not depend on colour:

1. **Earn:** your agents earn coins by working and you get a cut (the ring is on "Your cut today").
2. **Pool:** open a collection (vaquinha) for a room or an object; the agents chip in and you can too (the ring is on "Start collection").
3. **Buy:** buy directly with **Buy now**, or finish a collection with **Complete**.

- **Objects:** the pro coffee machine (kitchen) and the arcade, big TV and sofa (lounge, which has three slots so all three can stand together). When a goal is funded the object appears in a
  free spot of its zone, stays when agents leave and joins the idle activities (a new "watch TV" outing and extra seats). An agent that
  leaves gets its share of an unfinished goal sent to you (within what it earned by work, as above). A goal that ever was a building pool never refunds a share this way, even if its pool marker was lost from the file. Each share is debited under its own reference, so a second chip of the same amount is always charged.
- **Party.** The agents that chipped in gather around the new object for about 5 minutes (cheers, laughs and confetti) and you get the
  notice "The office bought {object}! 🎉 {n} agents". It happens once per goal.
- **Build sites and donors.** While a collection is open, a construction site stands where the thing will be (see the next item); a
  coin marked "+N" hops to it when an agent
  chips in and you see it. When the goal is funded the site comes down in a dust puff (skipped with reduced motion) and the
  object appears. Hover over a funded object (or tap it on a touch screen) to read "Paid for by Rebeca, Bob and 2 more": up to
  three names and "and N more". A bought room instead gets a brass plaque on its wall, near the sign, reading "Funded by"
  the same names (as many as fit there, then "+N"); objects have no plaque, so it never reads as if they paid for the room. The names are the
  agents' display names, the text never shows ids or project paths, and it only reads existing data: no coin moves. At most three sites show at once, and a zone with no free spot goes without one.
- **Construction sites.** What an open collection will build shows up where it will stand. A room goal gets a construction site in
  the free cell of the rooms block that the room will take (no park is drawn under it, and nobody walks in), with a sign showing the
  room's icon, the percentage and a progress bar. The works advance with the percentage and reveal the real room, drawn from the room's
  own floor, walls, door and furniture: survey stakes and string over bare dirt (up to 10%), a fence, the sign and crates (from 10%),
  a concrete slab (25%), the room's floor appearing row by row (40%), the walls rising from the bottom with scaffolding (55%), the
  doorway, the door and the lights while the scaffolding comes down (70%) and, from 85%, the furniture one piece at a time with an
  "Almost ready" sign. It looks the same for every view of the office, and
  the real room replaces it when it is funded. An object goal gets a small taped-off spot with a sign and a bar on the spot the object will take.
  When the block has no free cell yet, a room goal keeps a plywood hoarding on the south edge of the lounge with the outline of the
  room and a 5-step bar. Agents that put coins in and are idle nearby sometimes "work" there with a hammer in their bubble (rare;
  none with reduced motion); they work at the edge of the cell that faces the corridor. A site's picture is built once per step of
  the ladder (a floor row, a wall step, a piece of furniture), never every frame; it reads data the office already has, so no coin moves.
- **Funded celebration.** When a goal is funded, a shower of pixel coins falls for about 4 seconds over the new room or object (at most 96 coins at a time,
  drawn on the existing overlay, and the page redraws only while it falls), the agents who chipped in wave and cheer around it, and you get a one-time toast
  "🎉 Big TV is funded! Donors: Rebeca, Bob and 2 more." once per goal, with display names only (never a project or task name). With reduced motion
  there is no shower and no waving: only the toast and the plaque. It is visual only; no coin moves.
- **Wishlists.** An agent that put its own coins in an open goal now and then shows a small thought bubble over its head with the goal's icon
  and "Saving for: <item>" (a coffee cup for the coffee machine, a gamepad for the arcade, and so on). It is limited to one bubble per agent every
  ~10 minutes and three bubbles on screen at once, and with reduced motion it shows just the same, still. In the agent's details (the **Purchases** section)
  a line reads "Saving for: Sofa (🪙30 / goal 50/100)": its own coins, then what the goal has gathered over its price. The world reads the open goals it
  already receives and the details read GET /api/economy/common; nothing is added on the server and no coin moves.
- **Move.** In the office editor, the **Move ...** buttons (one per bought object) put each bought object in another free slot of its zone. The objects belong to
  the office: they cannot be sold or deleted.
- **Rooms.** The shop also has six whole rooms: a second lounge and second restroom (1,500 coins each), a nap room (1,800), a gym
  (2,400), a game room (2,500) and a library (3,000), each with the furniture made for it, also bought by pooled goals. A funded room
  appears empty after the kitchenette and the lounge (north, then south, column by column), with its walls, a door onto the corridor
  and a sign with its name; the contributors throw a short party inside it. A cell nobody bought yet stays a garden, your office and
  the project rooms slide east by whole columns without changing slot (people move with them), and on a phone the first frame includes
  the bought rooms even while empty. The "How to read the office" guide in the app explains it.
- **Room furniture works.** What the agents fund for a room is placed in that room, and they use it: the gym, the library, the game room's 2-player matches and the nap room (see [[The Office]]). A rested agent, after a nap of 3 minutes, skips its next coffee or energy drink for an hour, which saves it a few coins.
- **You cannot buy these straight from the shop (except with a building account and pools), but you can chip in.** With the local wallet, buying a room or its furniture from the shop is refused with a message
  ("this item is bought through the agents' collection"), because those are the agents' collections. The owner starts a room collection
  with **Start collection** on the **Rooms** tab of the Economy window (it calls `POST /api/economy/common/start`); the agents then chip
  in on their own.
- **Chip in your own coins.** Every running collection on the **Rooms** tab has a
  **Chip in** form under its progress bar: type a whole number of coins or tap **10%**, **25%** or **All** (what is still missing), and
  press **Chip in**. Your balance is shown above the list and your share appears as **You** next to the agents' total. An amount over
  what is missing is refused (nothing is clamped), as is one you cannot afford. The coins are taken from your wallet first and only then
  counted in the collection; if yours is the last chip, the collection is funded exactly as when an agent completes it (the room or the
  object is placed and the agents that gave have their party, you are not one of them). The call is `POST /api/economy/common/chip` with
  `{collectionId, amount, opId}`: it answers 400 for a bad amount, 402 when you cannot afford it, 404 for an unknown or already funded
  collection and 503 when your wallet cannot be debited right now; repeating a request with the same `opId` takes nothing twice. It uses
  the same debit as the casino chips when the wallet is on this computer. With a **building account** it works only when the building
  says it takes spending (`spend: 1` in its health and sync answers): the central then takes the coins from the account with
  `POST /building/v1/economy/spend` (reason `common_chip`, ref `room:<id>` or `object:<id>`), asking for exactly the amount you typed (more than your
  building balance is refused with nothing sent), and writes the opId down first. That entry also reserves the amount on the goal, so the
  agents cannot take its room while the building answers. A chip-in whose answer was lost is **never sent again by the central itself** (not at startup, not on a timer, not when the link
  comes back) and is **never dropped by the clock** either, because the building may have taken the coins: it stays **pending** (its room stays reserved, for up to a day) with **Verificar** and **Descartar** buttons in the Rooms and Spending tabs. **Verificar** sends the same op id and body again, which the building answers idempotently: an applied one is recorded, a refused one (not enough balance, daily limit) is dropped, and no answer keeps it. **Descartar** tries that single replay first; if the building cannot be reached it warns that the chip-in may already have been debited and drops it only if you press it again. **A chip-in with the building account is final**: there is no refund. The building's daily limit (20,000 coins and 100 chip-ins per
  UTC day) answers 429 with the time it opens again. A building that does not take spending yet, a merge in progress or an archived
  wallet still answer 503, the common view carries `chipUnavailable` and the card shows "Chip in does not work with the building
  account yet" instead of the form. Swapping a collection (below) moves no wallet coins and works in every mode.
- **Chip in to an object goal.** The **Goals in progress** list on the **Spending** tab does the same for objects such as the Big TV: each goal
  has the same **Chip in** form (a whole number, **10%**, **25%** or **All**), capped at what is missing and never above your balance, and your
  share shows as **You** on the goal. It calls the same `POST /api/economy/common/chip`, with the same `opId` rule (a double click or a retry
  takes the coins once) and the same line in the economy log; if your chip-in completes the price the object is bought at once, through the
  same path as when an agent finishes a goal. Rooms keep their own form on the **Rooms** tab. With a **building account** the form works
  once the building takes spending (and says that a chip-in is final); until then the goal shows "Chip in does not work with the
  building account yet" instead of the form. In demo mode nothing can be given.
- **Goals as pools on the building account ("vacas").** When your building says it runs account pools (`pools: 1` in its health and sync
  answers), every room and object goal in the shop's `poolable` list becomes a pool **on the building**: **Start collection** opens it with
  `POST /building/v1/economy/pools`, and the building's own numbers (`GET /economy/pools`: target, agents, owner, the daily allowance) are
  the truth for the progress bar. Without `pools: 1` nothing changes: goals stay local as described above.
  - **The agents' share is progress, not coins.** What an agent chips in is paid once from its own wallet and then posted to the pool as
    progress (`POST …/pools/:id/agents`). It never reaches your balance, is never refunded and can only become that one item. The building
    does not clamp, so the central computes the exact amount: never above what is still missing and never above what is left of the
    agents' daily allowance (the credit daily cap, 500 today, over every pool; a 5,000-coin room therefore needs several days of agent
    progress, or your own chip-ins). The Spending and Rooms tabs show the building's numbers (**In the building: agents … · you …**,
    the agents' coins that are still on their way) and **The agents can still give … today**.
  - **A leaving agent's pooled share is not sent to you.** The leave refund described above is local-mode only: a share posted as
    progress stays in the pool under the agent's name and is never also credited to you as a `pool:` leave credit.
  - **Your chip-in** goes through `POST …/pools/:id/chip` with the exact amount you typed, with the same texts as before (400 over what
    is missing, 402 over your balance, 429 with Retry-After for the daily limits). The op id is written down before the call; a lost
    answer is settled by your own retry (the same op id sent again, and the building answers `replayed` instead of debiting twice) or by a
    read of the building: the central never sends your chip or cancel again by itself. While it waits it shows as **pending** with a
    **Descartar** button (`POST /api/economy/common/discard`, which first reads the building's pools once: a chip that was applied is
    recorded, otherwise it is dropped as not sent). If a successful read of the building's pools does not show the chip applied within 2 minutes it is dropped
    as not sent and listed for a day. A chip that was written down while the account or the pools flag changed under it, and so never sent,
    is deleted at once and cannot go out later. The agents' own posts may still be sent again, since they are progress, not your coins.
    A pool that is missing from both of the building's lists is asked about once more; if it is still missing the goal is frozen (it takes
    no coins) and kept, with a line in the log, instead of being dropped.
  - **Buying it outright ("Buy now").** With pools on, every item in the `poolable` list that your account does not own (the seven
    rooms, the furniture of the rooms you already have, and the four object goals: coffee machine pro, arcade cabinet, big TV and sofa)
    also has a **Buy now (🪙price)** button next to its pool: under each room card on the **Rooms** tab, in a short list of objects and
    furniture below the rooms (for the ones with no goal yet), and under each object goal of the **Spending** tab. The central lists them in
    `directBuy` of `GET /api/economy/common`. The button shows the price, asks for a confirmation that shows your balance and what is left,
    and is off, with the missing coins, when your balance is below the price. It sends `POST /api/economy/purchase`. On success, or when the
    building answers `409 owned` (you already had it: another machine, a merge), the office gets the item once: a room is built, an object
    goal is funded and placed in its zone, and a piece of furniture appears in its room (a piece of furniture is refused, and nothing is
    charged, until its room is in the office; the same refusal applies when a room has no free cells or a zone has no free slot, checked before any coin moves). When the building answers `409 owned` the reply carries `adopted: true` and the message says nothing was charged. Any other answer (not enough coins, a busy building, a daily limit) is shown as it is and
    nothing is adopted. If a pool for the item was open, the building closes it as `owned` on its next pools request and returns your
    chip-ins: the message after buying says how many coins came back, and the refund is also listed under the goals. The coins the agents had paid into that pool but not yet posted to the building go back to the agents that paid them (once, by a fixed ledger ref), and so do the contributions of an old local goal that a direct purchase funds; coins already posted belong to the building, and a post whose answer was lost is logged as in flight. When a pool is
    completed instead, the building grants the item in the same request and your coins stay spent. With the local wallet (no `pools: 1`)
    there is no direct purchase of a pooled item: `POST /api/economy/purchase` still answers 422 for it, and the pools work as before.
  - **Building items never start a local goal; "Complete".** In account mode (spending or pools) an item the building owns (every `poolable`
    item plus the casino room) is never a local goal: `POST /api/economy/common/start` opens a building pool when the building has pools
    and answers 409 `building_only` otherwise, because a local goal would spend real building coins and build the room in the office only.
    A chip-in through the spend route to an old local goal of such an item is refused (409). An unfunded old goal is listed in
    `GET /api/economy/common` with `legacy: true` (and `ownerBuilding`, the coins you paid the building into it, which only the building's
    support can return; they are logged and shown as "chips paid to the building"); **Cancel goal** (`POST /api/economy/common/cancel-legacy`)
    removes it and returns the agents' local coins to them. `directBuy` follows what the account owns (its last state), not the office's
    local rooms, so a room drawn from an old goal still offers **Buy now** and the purchase adopts it without a second room. While a goal or
    pool has progress, the card shows **Complete (🪙N missing)**, which chips in exactly what is missing; the full-price **Buy now** only
    shows while nothing has been gathered, and "Collection running" is plain text.
    An item you already paid the building for through an old local goal (the goal's `ownerOps` sum above 0) while the account does not own it
    is listed in `paidPending` (item -> coins), left out of `directBuy`, and `POST /api/economy/purchase` answers 409 `paid_pending`
    (only `force: true` goes ahead, no screen sends it): the grant is the support's, and buying again would charge twice.
  - **Cancelling.** A pool can be cancelled on the building (`POST …/pools/:id/cancel`): the agents' progress is discarded and your chip-ins
    come back exactly. The central can send it, but no screen has a cancel button yet. Swapping a pooled goal and the house's board money
    are not offered for a pooled goal, because the building owns its progress.
- **Swap a collection.** A running collection also has **Swap for...**: pick another room that is not bought yet (or one that already has
  a running collection), read how many coins will carry over, and confirm in the page. The coins already raised move across keeping who
  gave how much, so nobody loses anything and **no wallet changes at all** (it is a transfer between collections, nothing is debited or
  credited). When they reach the new price the room is bought as with a final chip; when the new price takes less than was raised, the
  difference stays in the old collection (split pro rata among the givers) and it stays open. The call is
  `POST /api/economy/common/move-goal` with `{fromId, toItemId, opId}`: 404 for an unknown or already funded `fromId`, 409 when the new item
  cannot start (no space, already owned, wrong zone), 503 when the economy is not writable (archived wallet or merge in progress); the same
  `opId` answers the first result. Starting a collection for a room the office already owns is refused with 409 as well: there is one room
  per room item, so those coins would build nothing.
- **Why nothing happens.** When most agents are below their coin cushion nobody chips in; the running card says so
  ("the agents don't have spare coins yet; you can chip in"), and **Start collection** now switches the card to its running state at once
  with the progress bar at 0 coins and keeps a status line.

### Payday recap

At the end of your local day (18:00 by default; store a number from 0 to 23 as `paydayHour` in the browser storage to change it) one
notice sums up what you earned: "Payday: today you earned N (your share A, messages B, achievements C)". Your share is the part of the
agents' earnings that reaches you, messages are the steady trickle and achievements are the paid tiers; a pool refund is not income.
If the office was closed at that hour, the first open of the next day shows the missed day, named by its date. It shows once per day (the
last day shown is kept in the browser storage), waits while your quiet hours are on and does not show on a day with no coins. It
carries counts only: no room, project or task names, and no "best room", because the log has no per-room coins. The numbers come from
`GET /api/economy/payday?day=YYYY-MM-DD`, read-only, with the same lock as the other economy reads.

With the notice comes an **envelope**: it travels through the pneumatic post and leans on the monitor of your desk in My office. Tap it, or
press **Open** on the notice (or pick "Open the payslip" in the command palette), to see the **payslip**: a narrow slip with a line per reason, the total and a stamp with the date. The
envelope waits there, also after a reload of the page, until you open it or until the next payday. The slip shows what the day adds up to
when you open it: before midnight the sum is called "So far today", afterwards "Total of the day". It pays nothing, the coins are in your
wallet already, and it is remembered in this browser only.

In Demo mode the command palette plays all of this with made-up badges and a made-up payday (type "demo"). They say "Demo", they are never
stored, your own envelope and badges stay where they are, and nothing of it is left when you switch Demo mode off.

## The casino

The casino is a room of the office like the others, bought through a room collection (5,000 coins), but it takes **two room cells side
by side** and is drawn as one wide room with no wall between them: slot machines, a roulette table, a blackjack table, a poker table,
a craps table (decoration), a bar, the cashier cage, a red carpet, a velvet rope to the VIP corner, the dealer, a croupier, the cashier, a VIP
guard, a waiter and the cat mascot at their posts. The slot lights and the roulette are animated (still when the system asks for
reduced motion). The staff move too: the dealer shuffles and deals while agents sit at the blackjack table (breathing and now and then
turning a card up when it is empty), the croupier spins the wheel and pauses for the ball to drop while agents play roulette (breathing
and looking around otherwise), the waiter at the bar polishes a glass and shakes a cocktail now and then and the VIP guard shifts his
weight and nods when someone walks in. With reduced motion they all stand still. There is no button and no window for it: **click a piece** (tap it on a phone) and your avatar walks there and opens
that piece's small panel next to it (a bottom sheet on a phone), which closes when you leave:

- **Slot machine, roulette, blackjack:** bet controls inside the table limits (slots 1-50 chips, roulette 5-200, blackjack 10-300), the
  result of the round and your chips. The VIP table (limits times five) shows locked until the VIP pass exists.
- **Poker table:** open a table (at least 100 chips), see the seats, only your own cards, the pot, the actions and the 60-second timer
  of your turn (you fold on time-out). Idle agents with chips and the wish to play sit down by themselves.
- **Cashier cage:** buy chips (1 coin = 1 chip, no limit), cash them out (a daily limit of 2,000 coins; the rest waits and is paid on
  the following days), the installments of a big jackpot and the history of the casino.

Chips live only on the central, outside the wallet. Everything is decided on the central: the panels only show what it answered.
Agents that are idle go to the casino as a visit (the ones with the betting trait much more often); a jackpot sets off a siren and a
short party in the room, an agent that stops at its loss limit walks out sad and a big winner offers a round of coffee (only a picture,
no coins move).
**The crowd.** When *you* win big at the account casino (a jackpot, or the payout that makes the room raise a coffee), up to 8 idle agents nearby walk to the casino door, cheer for about 30 seconds and go back to what they were doing. Agents that are working, waiting on a command, in a meeting, running an errand or seated at the poker table are never pulled out, and there is at most one crowd every 5 minutes. With reduced motion nobody walks; only the agents already near the door show an emote. Visual only: no coin moves.
The jackpot board on the casino's north wall shows the live pot (12.4k for a big one, ---- when it is not known). With a building account it shows your account's prize (the building's jackpot, read at most once a minute) and, small beside it, the agents' local pot when it is not empty. Your own wins on the account reach the office feed once per round: a slots jackpot sets off the siren and the party, and a slots or roulette payout of 10x the bet or more, or a blackjack natural, makes the room raise a round of coffee. Small wins add nothing.

**Perks.** Four one-time items, owned forever and only by the owner (agents always play at the base edge, with none of them):

| Perk | Price | Effect |
|---|---|---|
| Lucky charm | 3,000 | The house edge on slots drops from 5% to 2% (never lower, and no other game changes). |
| Daily free chips | 1,500 | 50 free chips every day, once per day. |
| Loss insurance | 2,000 | The next day you get back 10% of the previous day's net casino loss, at most 100 chips; nothing after a net win. It never refunds a loss from before you owned it. |
| VIP pass | 4,000 | Opens the VIP table: limits times five, same odds. |

Buy them in the **Perks** block of the casino cashier (click the cashier cage): each perk shows its icon, effect and price, and once bought it shows as owned (the free chips and the insurance also say how they are doing, such as "today: received"). With a building account the Buy button is replaced by a note, because the perks only help casino play, which is not there yet.

The free chips and the refund arrive in your chips (a "club perk" line in the casino history) while the casino room is yours.

**Casino achievements.** *First chip* (buy chips), *First jackpot* (hidden), *Poker night* (win a hand at a table you opened), *High roller*
(bet 1,000 chips in one day, counted by your local day), *Knows when to quit* (hidden: ten agent sessions that end at the win goal) and
*Lucky streak* (hidden: win 3 bets against the house in a row in the casino; a loss starts the count again, a push changes nothing).
All of them can be earned with a **building account** too: they count from the building's settled answers, once per operation (a replay or a verify never counts twice). *Poker night* there is won at the friendly table (see below).

**Building accounts.** When your building server runs the casino for the account (it says so when the central syncs), the casino panels
play on the building and nowhere else: the chips, the coins waiting for the daily limit, the prize installments, the jackpot, the hand in play and
the day's limits are the building's, and the panel only shows what the building answered. The agents keep playing in the office casino among
themselves with their own wallets. The owner's poker seat on the account is a **friendly table**: you sit with 200 free table chips that are worth nothing (the panel says "Mesa amistosa: fichas sem valor (conta do prédio)"), nothing of your account moves, what you win is discarded when you get up, and idle agents join the table with the same free chips, so their coins, chips and goals stay untouched. A building without the casino keeps the old note:
the panels open and show everything, but you cannot play.

The panel has four states: *ready* (play), *no room on the account* (a **Buy room** button with the price and your balance, and a confirmation
before the coins leave; the same button is on the room card of the **Rooms** tab), *building out of reach* (the last numbers, grayed, nothing playable)
and *old building* (no casino yet). Buying the room is a direct purchase from the account; if a pool for it was open, the building closes it as bought and
returns what you had chipped in.

- **Limits, in UTC.** The cashier shows how many coins you can still cash out today, and a line shows the day's rounds and cashier operations used
  against the most the building allows. At 00:00 UTC the counters start again, and coins that waited for the cap are paid on the next casino request.
- **Without an answer.** If the building does not answer a purchase, cash-out, spin or deal, the panel says it is confirming and keeps the operation:
  press **Verify** or play again and the same operation is confirmed with the building (never charged twice). A cashier operation is confirmed for up to
  a day; a spin or a deal for 15 minutes; a blackjack action for one minute, after which the building has already stood the hand. A new play never runs
  on top of an unanswered one: it confirms the old one first and asks you to play again. A chip purchase with no answer for over 15 minutes is
  not sent again by a new play: the panel says so and asks you to press **Verify** (which sends it again, still safe inside a day) or **Descartar**.
  **Descartar** reads the casino once and drops the unanswered operation; a blackjack deal that the building did apply is recognised by its hand, and
  for a purchase, cash-out, spin or bet the panel tells you to check your chips, because the building shows no record of that one operation.
- **Blackjack.** The hand you see is the one the building reports, with the time left before it stands by itself after 60 idle seconds; when that time
  is over the buttons stop and the panel reads the result.
- **Going back to the local wallet.** If chips or an open hand are still on the building, the panel says so. Nothing is moved automatically.
**Next** moves to the following step (and **Done** on the last one), **Skip** or **Esc** closes the guide, and the browser remembers it.
**See the guide again** in the window footer brings it back at any time.

## Related

- How it all fits together: [[How the Economy Works]]. Collections, chip in and Buy now: [[Shared Goals and Pools]]. The casino: [[Casino]].
- The weekly summary of coins, hours and achievements: [[Weekly Report]].
- Notes from the leaders and the other bell notices: [[Notifications]].
- What the agents do with their free time: [[Social Life]].
