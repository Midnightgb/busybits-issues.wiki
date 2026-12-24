# How the economy works

Busybits keeps a small game economy on top of the office. **You** earn coins while your agents work, **the agents** earn and spend their
own, and the expensive things (rooms and objects for the office) are paid for together. It is a layer of play: nothing here changes
what your real agents do, and made-up coins never leave Busybits.

This page is the map. Each part links to the page with the full detail.

The in-app texts follow your language (Portuguese, English, Spanish or French); this page quotes the English labels.

## At a glance

| | You | The agents |
| --- | --- | --- |
| **Earn** | about 1 coin per 6 minutes of work, 1 per 5 messages, 20% of what the agents earn, achievements | tasks, turns, subagent deliveries, a daily salary |
| **Spend** | the shop, room and object goals, casino chips and perks | coffee, desk items, clothes, haircuts, and chips in shared goals |
| **Where to look** | the coin chip in the top bar and the **Economy** window | an agent's details: **Purchases** |

## Earning

**You** earn coins automatically ([[Achievements and Economy]] has every rule):

- about **1 coin for every 6 minutes** in which at least one agent is working or waiting (not multiplied by the number of agents);
- **1 coin for every 5 messages** you send from the office, up to 40 coins a day;
- **your cut: 20%** of what the agents earn by working (never of their bet winnings). A task pays the agent 10 coins: 8 for the agent
  and 2 for you. The cut and the coins an agent hands over when it leaves are limited to 500 coins a day in total;
- **achievements**, paid when a tier is reached (at most 1,000 coins a day come from achievements).

**The agents** arrive with 100 coins (a subagent with 50) and earn 10 coins per task done, 5 per turn handled, 15 per subagent
delivery and a **salary** of 2 coins per 10 active minutes, up to 120 a day. An agent always keeps a **cushion** of 50 coins that it will not
spend on a pool or a wager. A red CI that turns green after at least 2 minutes pays up to 3 agents that worked in the room 12 coins
each (a fix bounty), and the daily standup board and the Monday awards pay small amounts too ([[The Office]], [[Weekly Report]]).

## Spending

**You** spend where you pick: clothes, haircuts, dyes and masks in **Settings › My avatar**, desk and office items and room themes in
the office editor, pets in **My avatar › Pet**. A locked piece shows its price and a **Buy** button. The price ranges are in
[[Achievements and Economy]]. Rooms and objects for the whole office are not in the shop: they are goals (next section).

**The agents** decide for themselves, at moments such as finishing a task or becoming idle, whether to buy a coffee, a snack, a desk item
or an accessory, and their personality tilts the choice. What they buy is theirs and shows in their **Purchases**.

## Rooms and objects: three ways to pay

A second lounge or restroom, a gym, a library, a game room, a nap room, the casino, the furniture of those rooms and four shared
objects (pro coffee machine, arcade, big TV, sofa) are paid for together. Each has a **goal** (a *vaquinha*, the Portuguese word for a
pool of coins) that you start with **Start collection** in the **Economy** window, **Rooms** tab.

| Way | What it does | Needs |
| --- | --- | --- |
| **The pool (vaquinha)** | The agents chip in on their own, each according to its personality. You chip in with **Chip in**: a whole number of coins or **10%**, **25%**, **All** (what is missing). | Any wallet. |
| **Complete (🪙N missing)** | Chips in exactly what is still missing on a goal that already has progress. | Enough coins. |
| **Buy now (🪙price)** | Pays the full price at once and builds the room, places the object or puts the furniture in its room. | A building account with pools, and only while nothing has been gathered. A piece of furniture needs its room first. |

When a goal is funded the room or object appears in the office. If a pool was open when you used **Buy now**, the building closes it as
bought and gives you back what you had chipped in. You can also **Swap** a running collection for another room (the coins carry over
and no wallet changes). More in [[Shared Goals and Pools]].

If the agents are all below their coin cushion, nobody chips in: the card says so, and you can chip in yourself.

## Building account or local wallet

| | Local wallet | Building account |
| --- | --- | --- |
| Where the coins live | `economy.json` in the data folder of this computer | The account on your building server: the same coins on every machine you link |
| Switch | the default with no building, or `HABBLAUD_ECONOMY_BACKEND=local` | linking a building server whose account supports the wallet (your coins, achievements and items move in **one time**) |
| Goals | local, between the agents and you | **pools on the building**: the building's count is the progress; the agents' share is progress, not coins, with a daily allowance of 500 coins over all pools |
| Your **Chip in** | taken from the local wallet | taken from the account and **final** (no refund); the building's daily limit is 20,000 coins and 100 chip-ins |
| **Buy now** | not available | available |
| Casino | local, among the agents and you | the building's, when it says it runs the casino |
| An agent leaving | all it holds above its start coins goes to you | only what it earned by working, once |

Not sure which one you are on? The **Rooms** and **Spending** tabs show **In the building: agents … · you …** and **Buy now** buttons
when pools are on. A building that does not take spending yet shows "Chip in does not work with the building account yet".
Unlinking leaves the wallet read-only with the last balance it had.

## Pending operations: Verificar and Descartar

When the building does not answer (a chip-in, a pool operation or a casino play), Busybits does **not** send it again by itself, so
nothing is charged twice and nothing is dropped by the clock. The operation shows as **pending** with two buttons:

- **Verificar** (Verify) asks the building again about that very operation. If it was applied, it is recorded; if it was refused, it is
  dropped; with no answer it stays.
- **Descartar** (Discard) reads the building once and drops what was never applied. If the building cannot be reached, it warns that the
  coins may already have been taken and drops it only if you press it again.

The details, with the time limits, are in [[Shared Goals and Pools]] and [[Casino]].

## Old goals (legacy)

A goal that the agents started locally before your building account ran pools is an **old goal**. For an item that the building owns, an old
goal is not valid any more: it takes no more chip-ins, and it offers **Cancel goal**, which gives the agents their coins back. What you paid
to the building into it cannot be returned from here: the card says "chips paid to the building" and the building's support returns it.
Use a pool or **Buy now** instead.

## The casino

The casino is a room (5,000 coins) that takes two cells side by side. You click a piece to open its panel: slot machines (1-50 chips),
roulette (5-200), blackjack (10-300), a poker table you open with at least 100 chips, and the cashier, where 1 coin buys 1 chip and you
can cash out up to 2,000 coins a day. The **VIP pass** opens a table with limits five times higher. There are four perks (lucky charm,
daily free chips, loss insurance and the VIP pass) and a staff of dealers and a crowd that cheers when you win big. With a building account
that runs the casino, the panels play on the building. Everything is in [[Casino]].

## Celebrations

A funded goal makes a short **shower of pixel coins**, the agents that chipped in cheer, and an object shows its donors when you hover
or tap it while a room gets a **"Funded by" plaque** inside its door. An agent that put coins in an open goal sometimes shows a **wishlist**
bubble ("Saving for: ..."). A cleared standup, the Monday awards, the trophy case and the alumni wall are other things the office puts on
display. All of it is visual: no coin moves because of a celebration. See [[Shared Goals and Pools]] and [[The Office]].

## First run

- **Welcome panel.** The first time you open Busybits, a panel shows four steps (an agent found, the mod installed, the first session
  seen, and optionally another machine paired). **See an example office** turns on [[demo mode|Getting-Started#try-it-without-any-session]], which also shows a
  made-up game layer (coins, achievements, a gym and a casino) that you can look at but not spend.
- **Economy guide.** The first time you open **Economy**, a three-step guide (**Earn**, **Pool**, **Buy**) puts a numbered ring on the real
  control of each step. **Skip** or **Esc** closes it and **See the guide again** in the window footer brings it back.
- **In the app.** The **?** button opens "How to read the office", with the same ideas grouped by area (rooms, casino, coins and economy,
  parties and plaques, signs).

## Read next

- Your wallet, the shop prices, achievements and the Economy window: [[Achievements and Economy]]
- Collections, Chip in, Buy now and the building account's pools: [[Shared Goals and Pools]]
- The casino: [[Casino]]
- What the agents do with their free time: [[Social Life]]
