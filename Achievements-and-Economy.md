# Achievements and economy

Busybits keeps a small economy on top of the office: **you** earn coins while your agents work, **the agents** earn and spend their own
coins, and both of you collect **achievements**. It is a layer of play: nothing here changes what your real agents do.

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

Teammates in a building see you **without** the mask for now.

## Achievements

The **trophy button** in the top bar (and **Achievements** in My avatar) opens the window: how many you have earned and the coins they
paid, then your **showcase**, then the grid.

- **Tiers.** Most achievements have bronze, silver and gold steps, each paying coins. The catalog has 75 achievements; 30 of them are
  **hidden** and show as `???` until you earn them.
- **Tabs:** All, Earned, To earn and Hidden, with progress bars.
- **Showcase.** Three slots shown as a profile-card preview: click a slot, then an earned badge; click two filled slots or drag to swap;
  **x** clears one. Profile cards in a city show the badges their owner published.
- **Unlock toast.** The first time a tier is reached you get a gold-bordered toast with the badge and the coins, with a short sound. A
  tier that was already earned in the wallet this page had does not toast again; the first sync of a page stays quiet.
- **"New" dot.** After the toast, the badge you just earned is marked with a dot and a **New** tag and listed first in its tab, and the
  trophy button keeps its red dot until you close the window after seeing it. Which badges you have seen is remembered **in this browser
  only** (the first time, everything already earned counts as seen).
- **Retroactive unlocks.** When Busybits first sees a counter that already has progress (for example the agents it had seen before this
  version), the tiers that progress already reached are paid once, with a lifetime cap of 300 coins. Reaching a first tier as it happens
  pays in full. At most 1,000 coins a day come from achievements; the rest is owed to later days.
- **Demo agents never count.** Demo agents, local or from a satellite in demo mode, never move a counter, a wallet or an achievement.

## The agents' economy

Every agent has its own wallet, kept on the central (the file `economy-wallets.json` in the data folder), not in the browser. An agent
arrives with 100 coins (a subagent with 30). It earns coins from its work: a task done, a turn handled, a subagent's delivery and a
**salary** at the end of the day (1 coin per 10 active minutes, up to 60 a day). You get 20% of what it earns by working. When an agent
leaves, its prorated salary is paid and its balance goes to you once.

**What agents buy.** At moments such as finishing a task, after 45 minutes of work, becoming idle, starting to wait or a new day, an
agent decides whether to buy: a coffee, a cookie or an energy drink (a short animation at the desk), desk items (4 slots, no duplicates)
and wardrobe accessories (one per body part). Its personality tilts the decision. What it buys is its own and is drawn on its desk; when
it leaves, the desk items go to your storage. Agents with a style trait (Vanity, Fashion) sometimes restyle themselves at a new day or
when they go idle: clothes they own (free), a haircut (15 coins) or a dye (20 coins), at most once every 3 hours, shown as a sparkle
bubble. Skin and eyes never change.

**Personalities.** Each agent has traits drawn once: the ones in [[Social Life]] plus **Anxiety, Collector, Minimalism, Generosity and
Fashion**. Agents that already existed keep the traits they had (the central stores the first draw in `personas.json`), so adding traits
never re-rolls anyone. In the agent's details, **Reset personality** (owner only, with a confirmation) draws new traits and keeps coins,
items and look.

**Purchase history.** The agent's details have a **Purchases** section: balance, what is on its desk and a paged list of its
consumables, desk items, accessories and shares of pooled goals.

## The Economy window

The **coin button** in the top bar, next to the trophy, opens **Economy** (read-only):

- **Summary:** four big numbers (coins held by all agents, your balance, your cut today and this week, coins sitting in open shared
  goals), a headline such as "2 agents broke", every agent as a bar sorted by balance (broke ones in amber with a "broke" tag, the top
  3 marked; tap one to open its details) and today's flows (earned by agents, spent in the shop, spent on shared goals, moved in bets,
  paid to you).
- **Spending:** the open pooled goals with their progress and the latest purchases of every agent. Above "Recent purchases" you can
  filter by category (chips, several at once), by agent and by period (Today, 7 days, 30 days, All); a line shows how many purchases and
  how many coins match, and **Clear filters** resets it. The choice is remembered on this device.

## Pooled goals and room collections ("vaquinhas")

In the shared zones the agents pool coins, each according to its personality (generous ones give more, economical ones rarely):

- **Objects:** the pro coffee machine (kitchen) and the arcade, big TV and sofa (lounge). When a goal is funded the object appears in a
  free spot of its zone, stays when agents leave and joins the idle activities (a new "watch TV" outing and extra seats). An agent that
  leaves gets its share of an unfinished goal sent to you.
- **Party.** The agents that chipped in gather around the new object for about 5 minutes (cheers, laughs and confetti) and you get the
  notice "The office bought {object}! 🎉 {n} agents". It happens once per goal.
- **Move.** In the office editor, the **Move ...** buttons (one per bought object) put each bought object in another free slot of its zone. The objects belong to
  the office: they cannot be sold or deleted.
- **Rooms.** The shop also has six whole rooms: a second lounge and second restroom (1,500 coins each), a nap room (1,800), a gym
  (2,400), a game room (2,500) and a library (3,000), each with the furniture made for it, also bought by pooled goals. A funded room
  appears empty after the kitchenette and the lounge (north, then south, column by column), with its walls, a door onto the corridor
  and a sign with its name; the contributors throw a short party inside it. A cell nobody bought yet stays a garden, your office and
  the project rooms slide east by whole columns without changing slot (people move with them), and on a phone the first frame includes
  the bought rooms even while empty. The "How to read the office" guide in the app explains it.
- **You cannot buy these with your own coins.** Buying a room or its furniture straight from the shop is refused with a message
  ("this item is bought through the agents' collection"), because those are the agents' collections. The owner starts a room collection
  through the central (`POST /api/economy/common/start`); the agents then chip in.

## Related

- The weekly summary of coins, hours and achievements: [[Weekly Report]].
- Notes from the leaders and the other bell notices: [[Notifications]].
- What the agents do with their free time: [[Social Life]].
