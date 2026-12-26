# Shared goals and pools

The agents of the office pool their own coins to buy what is too expensive for one of them: objects for the kitchen and the lounge, and
whole rooms. You can chip in too, and with a building account you can also pay in one go. The Portuguese word for a pool of coins is
**vaquinha**, and you will see it in the app. If you are new to the economy, read [[How the Economy Works]] first; the details are here.

The in-app texts follow your language (Portuguese, English, Spanish or French); this page quotes the English labels.

## What the agents pool for

In the shared zones the agents pool coins, each according to its personality (generous ones give more, economical ones rarely):

- **Objects:** the pro coffee machine (kitchen) and the arcade, big TV and sofa (lounge). When a goal is funded the object appears in a
  free spot of its zone, stays when agents leave and joins the idle activities (a new "watch TV" outing and extra seats). An agent that
  leaves gets its share of an unfinished goal sent to you (within what it earned by work, see [[Achievements and Economy]]). A goal that ever was a building pool never refunds a share this way, even if its pool marker was lost from the file. Each share is debited under its own reference, so a second chip of the same amount is always charged.
- **Rooms.** There are also six whole rooms to pool for: a second lounge and second restroom (1,500 coins each), a nap room (1,800), a gym
  (2,400), a game room (2,500) and a library (3,000), each with the furniture made for it (the furniture is pooled too), and the casino (5,000, two cells; see [[Casino]]). A funded room
  appears empty after the kitchenette and the lounge (north, then south, column by column), with its walls, a door onto the corridor
  and a sign with its name; the contributors throw a short party inside it. A cell nobody bought yet stays a garden, your office and
  the project rooms slide east by whole columns without changing slot (people move with them), and on a phone the first frame includes
  the bought rooms even while empty. The "How to read the office" guide in the app explains it.
- **Room furniture works.** What the agents fund for a room is placed in that room, and they use it: the gym, the library, the game room's 2-player matches and the nap room (see [[The Office]]). A rested agent, after a nap of 3 minutes, skips its next coffee or energy drink for an hour, which saves it a few coins.
- **Move.** In the office editor, the **Move ...** buttons (one per bought object) put each bought object in another free slot of its zone. The objects belong to
  the office: they cannot be sold or deleted.

## Starting a collection and chipping in

- **Starting one.** The owner starts a room collection with **Start collection** on the **Rooms** tab of the Economy window (it calls
  `POST /api/economy/common/start`); the agents then chip in on their own. With the **local wallet**, buying a room or its furniture
  straight from the shop is refused with a message ("this item is bought through the agents' collection"), because those are the agents'
  collections. With a **building account and pools**, a room can also be bought outright: see [With your building account](#with-your-building-account).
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
  agents cannot take its room while the building answers. A chip-in whose answer was lost stays **pending**: see
  [Pending operations](#pending-operations). **A chip-in with the building account is final**: there is no refund. The building's daily limit (20,000 coins and 100 chip-ins per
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

## Celebrations and build sites

What the office does when a collection is open, when it is funded and while an agent is saving. All of it is visual: no coin moves.

- **Build sites and donors.** While a collection is open, a plywood hoarding stands on the south edge of the lounge (the
  kitchen for the coffee machine) with an outline of the thing and a 5-step progress bar; a coin marked "+N" hops to it when an agent
  chips in and you see it. When the goal is funded the hoarding comes down in a dust puff (skipped with reduced motion) and the
  object appears. Hover over a funded object (or tap it on a touch screen) to read "Paid for by Rebeca, Bob and 2 more": up to
  three names and "and N more". A bought room instead gets a brass plaque on its wall, near the sign, reading "Funded by"
  the same names (as many as fit there, then "+N"); objects have no plaque, so it never reads as if they paid for the room. The names are the
  agents' display names, the text never shows ids or project paths, and it only reads existing data: no coin moves. At most three hoardings show at once, and a zone with no free spot goes without one.
- **Party.** The agents that chipped in gather around the new object for about 5 minutes (cheers, laughs and confetti) and you get the
  notice "The office bought {object}! 🎉 {n} agents". It happens once per goal.
- **Funded celebration.** When a goal is funded, a shower of pixel coins falls for about 4 seconds over the new room or object (at most 96 coins at a time,
  drawn on the existing overlay, and the page redraws only while it falls), the agents who chipped in wave and cheer around it, and you get a one-time toast
  "🎉 Big TV is funded! Donors: Rebeca, Bob and 2 more." once per goal, with display names only (never a project or task name). With reduced motion
  there is no shower and no waving: only the toast and the plaque. It is visual only; no coin moves.
- **Wishlists.** An agent that put its own coins in an open goal now and then shows a small thought bubble over its head with the goal's icon
  and "Saving for: <item>" (a coffee cup for the coffee machine, a gamepad for the arcade, and so on). It is limited to one bubble per agent every
  ~10 minutes and three bubbles on screen at once, and with reduced motion it shows just the same, still. In the agent's details (the **Purchases** section)
  a line reads "Saving for: Sofa (🪙30 / goal 50/100)": its own coins, then what the goal has gathered over its price. The world reads the open goals it
  already receives and the details read GET /api/economy/common; nothing is added on the server and no coin moves.

## The work on the roof

Besides the goals there is one long work: the [terrace on the roof](The-Office.md#the-work-on-the-roof), 40,000 coins in five stages.
It is not in the catalog and is no goal of the building, so it has rules of its own:

- **Agents.** They give by the same rule as to a goal. While a goal can take coins every third gift goes to the roof, and when none can,
  every gift does.
- **The house.** The 50 coins of a cleared standup board go to a goal first and to the roof when no goal is open, never more than 50 a day
  in all.
- **You.** With the wallet of this computer the card has a field for your own coins. What is too much for one stage counts for the next,
  and at the end only what is missing is taken. With a **building account** the team pays: your account is never debited for it.
- **Final.** There is no refund, also not when an agent leaves. A pause stops all gifts and loses nothing.

It pays nobody: no coins, no achievement, no ranking and no amount per agent. The end of a stage gives one notice.

## Pending operations

Some operations can lose their answer on the way to the building: your chip-in through the account's spending, a chip or a cancel on a
pool, and the casino's operations. The central **never sends them again by itself**, so nothing is charged twice and nothing is
silently dropped. They show as **pending** (the casino's too: see [[Casino]]) with a **Descartar** (Discard) button, and with **Verificar** (Verify) where the operation can be checked again.

- **A chip-in through the account's spending.** A chip-in whose answer was lost is **never sent again by the central itself** (not at startup, not on a timer, not when the link
  comes back) and is **never dropped by the clock** either, because the building may have taken the coins: it stays **pending** (its room stays reserved, for up to a day) with **Verificar** and **Descartar** buttons in the Rooms and Spending tabs. **Verificar** sends the same op id and body again, which the building answers idempotently: an applied one is recorded, a refused one (not enough balance, daily limit) is dropped, and no answer keeps it. **Descartar** tries that single replay first; if the building cannot be reached it warns that the chip-in may already have been debited and drops it only if you press it again.
- **A chip or a cancel on a building pool** also stays pending, with **Descartar**: the details are in the pool's "Your chip-in" bullet
  below.
- **A casino operation** (a purchase, cash-out, spin or deal) stays pending with **Verify** and **Descartar**: see [[Casino]].

## With your building account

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
