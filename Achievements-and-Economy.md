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
bubble. Skin and eyes never change.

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

**Next** moves to the following step (and **Done** on the last one), **Skip** or **Esc** closes the guide, and the browser remembers it.
**See the guide again** in the window footer brings it back at any time.

## Related

- How it all fits together: [[How the Economy Works]]. Collections, chip in and Buy now: [[Shared Goals and Pools]]. The casino: [[Casino]].
- The weekly summary of coins, hours and achievements: [[Weekly Report]].
- Notes from the leaders and the other bell notices: [[Notifications]].
- What the agents do with their free time: [[Social Life]].
