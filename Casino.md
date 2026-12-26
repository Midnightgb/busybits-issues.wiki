# Casino

The casino is a room of the office like the others, bought through a room collection (5,000 coins; see [[Shared Goals and Pools]]) or,
with a building account, bought outright. It takes **two room cells side by side** and is drawn as one wide room with no wall between
them: slot machines, a roulette table, a blackjack table, a poker table, a craps table (decoration), a bar, the cashier cage, a red
carpet, a velvet rope to the VIP corner, the dealer, a croupier, the cashier, a VIP guard, a waiter and the cat mascot at their posts.
It is a layer of play: nothing here changes what your real agents do. For the big picture of coins see [[How the Economy Works]].

## Playing

There is no button and no window for it: **click a piece** (tap it on a phone) and your avatar walks there and opens that piece's small
panel, which closes when you leave. On a computer (a viewport of 900 px or more) the panel is a **large window** in the centre of the
screen, about 720 px wide (860 px for the roulette and the poker table) and up to 90% of the height, over a dim veil; on a phone it is a
full-height sheet. Esc and the X close it and the focus goes back to where it was:

- **Slot machine, roulette, blackjack:** bet controls inside the table limits (slots 1-50 chips, roulette 5-200, blackjack 10-300), the
  result of the round and your chips. The VIP table (limits times five) stays locked until you own the VIP pass (a small note says so).
- **Poker table:** open a table (at least 100 chips), see the seats, only your own cards, the pot, the actions and the 60-second timer
  of your turn (you fold on time-out). Idle agents with chips and the wish to play sit down by themselves.
- **Cashier cage:** buy chips (1 coin = 1 chip, no limit), cash them out (a daily limit of 2,000 coins; the rest waits and is paid on
  the following days), the installments of a big jackpot and the history of the casino.

Chips live only on the central, outside the wallet. Everything is decided on the central: the panels only show what it answered. Each
poker hand and each blackjack hand is shuffled from a cryptographically secure random source, so what you see cannot be used to predict
the next card.

## Wins, wheels and the cashier

Every result is decided by the central first; the panels only land on it.

- **Slot machine:** three reels (a strip of the slot symbols each) inside a red and gold marquee with blinking bulbs. They spin fast and stop
  left to right, 250 ms apart, with a small bounce, exactly on the symbols the central returned (if the answer is slow the reels keep
  spinning until it arrives; they never show a different result).
- **Roulette:** a pixel green-felt betting board (European single zero, only the bets the table pays). On a computer it is horizontal like a
  real table: the 0 on the left, the numbers in 3 rows by 12 columns (3, 6, 9 ... on top, 1, 4, 7 ... at the bottom), the three dozens
  below, and Even, Red, Black and Odd under them, with a larger pixel wheel (about 240 px) beside it. On a phone the board stays vertical.
  The ball slows down into the pocket of the number the central drew, and the winning cells are marked with a star (see below).
- **Win badge:** a win pops a pixel badge over the reels, wheel, hand or poker table for about 2 seconds ("GANHOU!" / "YOU WON!", "BIG WIN!",
  "JACKPOT!" with coins and chasing marquee lights, "NATURAL!" for a blackjack, "YOU WON THE POT!" at poker), then settles into the status
  line. A loss is only a quiet line. The Chips number in the header counts up (about 600 ms) and flashes gold with a floating "+N", where N is
  what the chips really rose by. Under it a small hint says chips turn into coins at the Cashier (not shown with a building account, where
  the coins live on the building).
- **VIP table:** when you do not own the pass, a small closed note at the bottom of the panel says the VIP table (x5 bets) is locked.
- **Blackjack:** a green-felt half-table with "BLACKJACK PAYS 3 TO 2" printed on an arc, the dealer's area on top (with the shoe) and yours at
  the bottom. Cards slide from the shoe to their place, the dealer's face-down card turns up when the hand ends, the totals sit in pixel
  chips (the dealer shows `10 + ?` until the reveal; `BUST 25` when over 21) and a small ring shows how long is left until the hand stands
  by itself (the building's own number with a building account). Hit, Stand and Double are big pixel buttons. The blackjack logic itself did
  not change; the show is derived from the hand the central sent.
- **Poker:** a green-felt oval table with seats; cards slide from the dealer to the seats and your two cards flip, board cards drop in one by
  one, bets slide to the pot and the pot slides to the winner. The poker rules are unchanged.
- **Cashier:** buying chips sends pixel coins from the coin balance to the chips, cashing out sends chips to the coins; both numbers count
  to the balances the central returned, only after it answered OK (an error animates nothing). Buying a perk stamps an "unlock" pop on its
  row. A perk you cannot afford is a dimmed, disabled button with the reason under it.
- With reduced motion: no scrolling reels or spinning wheel (the result is shown directly), no count-up, flying coins or blinking, and the
  badge appears without a bounce. The result is also announced as text (a polite live region) and never depends on colour alone.

## Roulette with several bets

In the local casino and with a building account whose building supports it (see below) the roulette takes up to **10 bets in one spin**, like the real table:

1. Pick a chip value (5, 10, 25, 50 or 100; 25 to 500 at the VIP table).
2. Tap cells to put chips: each tap adds one chip of that value to the cell. Hold a cell (or right-click it, or press Delete on it) to take a
   chip off; **Clear** empties the table. The line under the wheel shows the number of bets and the total stake.
3. **Spin the roulette.** One wheel spin settles every bet with the same payout it has alone (number 36x, dozen 3x, red/black/odd/even 2x;
   the 0 pays only a bet on the 0), and the cells that paid are starred. The badge and the status line show the **net** (what the chips really
   rose by); a spin that paid something but less than you staked is a quiet "partial" line, not a win.

The rules, the same on the central that checks them: the table limits (5-200 chips, VIP 25-1,000) apply to **each cell**, a play may stake at
most **5 times the table maximum in all** (1,000 chips; VIP 5,000) and at most 10 cells, and the same cell cannot appear twice (its chips are
one bet). The total must be covered by your chips, and the play is all-or-nothing: if anything is refused or you lack the chips, nothing is
debited. The house edge is the same 1/37 (2.7%) for every bet, so a mix of bets has the same edge as the bets one by one. One spin counts
once for the High roller wager (with the total stake) and once for the "Lucky streak" run (a win means the total payout beat the total stake).
The economy log gets one bet entry and one win entry for the spin, whose text lists the bets.

**With a building account**, several bets per spin work when the account's building says it plays them (the same sync flag that says it runs the
casino, plus `rouletteMulti`). The panel is then the same as in the local casino and the central sends the building one play with the whole list
of bets: the building debits the total stake, draws once, pays the total and counts ONE round against the day's limit (it never touches the
jackpot or the lucky charm). The limits are the building's: 5-200 chips per cell (VIP 25-1,000), at most 1,000 in all (VIP 5,000), at most 10 cells;
the central checks them before sending, and if the building refuses the list anyway it says the bets are outside the table limits. If the reply is
lost the play stays pending like any other round: "verify" sends the very same list again, in the same order, and the building answers the round it
already played, so a lost reply never plays twice. If the
building stops saying it takes several bets while one is unanswered, the list is not sent again: the other games and the cashier wait until you discard it, or up to 15 minutes, after which it is
dropped as unknown (check your chips). A building that does not say it yet keeps the **one chip at a time** board (a tap moves it)
with the note "Several bets per spin are coming to the building soon".

## Life in the room

The slot lights and the roulette are animated (still when the system asks for
reduced motion). The staff move too: the dealer shuffles and deals while agents sit at the blackjack table (breathing and now and then
turning a card up when it is empty), the croupier spins the wheel and pauses for the ball to drop while agents play roulette (breathing
and looking around otherwise), the waiter at the bar polishes a glass and shakes a cocktail now and then and the VIP guard shifts his
weight and nods when someone walks in. With reduced motion they all stand still.

Agents that are idle go to the casino as a visit (the ones with the betting trait much more often); a jackpot sets off a siren and a
short party in the room, an agent that stops at its loss limit walks out sad and a big winner offers a round of coffee (only a picture,
no coins move).

**The crowd.** When *you* win big at the account casino (a jackpot, or the payout that makes the room raise a coffee), up to 8 idle agents nearby walk to the casino door, cheer for about 30 seconds and go back to what they were doing. Agents that are working, waiting on a command, in a meeting, running an errand or seated at the poker table are never pulled out, and there is at most one crowd every 5 minutes. With reduced motion nobody walks; only the agents already near the door show an emote. Visual only: no coin moves.

**The jackpot board** on the casino's north wall shows the live pot (12.4k for a big one, ---- when it is not known). With a building account it shows your account's prize (the building's jackpot, read at most once a minute) and, small beside it, the agents' local pot when it is not empty. Your own wins on the account reach the office feed once per round: a slots jackpot sets off the siren and the party, and a slots or roulette payout of 10x the bet or more, or a blackjack natural, makes the room raise a round of coffee. Small wins add nothing.

## Perks

Four one-time items, owned forever and only by the owner (agents always play at the base edge, with none of them):

| Perk | Price | Effect |
|---|---|---|
| Lucky charm | 3,000 | The house edge on slots drops from 5% to 2% (never lower, and no other game changes). |
| Daily free chips | 1,500 | 50 free chips every day, once per day. |
| Loss insurance | 2,000 | The next day you get back 10% of the previous day's net casino loss, at most 100 chips; nothing after a net win. It never refunds a loss from before you owned it. |
| VIP pass | 4,000 | Opens the VIP table: limits times five, same odds. |

Buy them in the **Perks** block of the casino cashier (click the cashier cage): each perk shows its icon, effect and price, and once
bought it shows as owned (the free chips and the insurance also say how they are doing, such as "today: received").

- **With a building account whose casino is running**, only the **Lucky charm** and the **VIP pass** are offered (the building's casino
  knows those two); the free chips and the insurance are for the local casino.
- **With a building that has no casino yet**, the block shows the prices and a note that the perks arrive with the casino in the
  building, and there is no Buy button.

The free chips and the refund arrive in your chips (a "club perk" line in the casino history) while the casino room is yours.

## Casino achievements

*First chip* (buy chips), *First jackpot* (hidden), *Poker night* (win a hand at a table you opened), *High roller*
(bet 1,000 chips in one day, counted by your local day), *Knows when to quit* (hidden: ten agent sessions that end at the win goal) and
*Lucky streak* (hidden: win 3 bets against the house in a row in the casino; a loss starts the count again, a push changes nothing).

## With your building account

When your building server runs the casino for the account (it says so when the central syncs), the casino panels
play on the building and nowhere else: the chips, the coins waiting for the daily limit, the prize installments, the jackpot, the hand in play and
the day's limits are the building's, and the panel only shows what the building answered. The agents keep playing in the office casino among
themselves with their own wallets, and the owner's poker seat on the account is a **friendly table**: you sit with 200 free table chips that are worth nothing, and idle agents that want to play join it a few seconds to a minute after you open it, each with the same 200 free chips (no coin, no store chip and no wallet of theirs moves, no record or log line is written, nothing counts toward their goals, and every stack starts again each hand). They get up when they go back to work, and when you get up the table closes and every free chip is discarded. A building without the casino keeps the old note:
the panels open and show everything, but you cannot play.

The panel has four states: *ready* (play), *no room on the account* (a **Buy room** button with the price and your balance, and a confirmation
before the coins leave; the same button is on the room card of the **Rooms** tab), *building out of reach* (the last numbers, grayed, nothing playable)
and *old building* (no casino yet). Buying the room is a direct purchase from the account; if a pool for it was open, the building closes it as bought and
returns what you had chipped in.

- **Limits, in UTC.** The cashier shows how many coins you can still cash out today, and a line shows the day's rounds and cashier operations used
  against the most the building allows. At 00:00 UTC the counters start again, and coins that waited for the cap are paid on the next casino request.
- **Without an answer (pending operations).** If the building does not answer a purchase, cash-out, spin or deal, the panel says it is confirming and keeps the operation:
  press **Verify** or play again and the same operation is confirmed with the building (never charged twice). A cashier operation is confirmed for up to
  a day; a spin or a deal for 15 minutes; a blackjack action for one minute, after which the building has already stood the hand. A new play never runs
  on top of an unanswered one: it confirms the old one first and asks you to play again. A chip purchase with no answer for over 15 minutes is
  not sent again by a new play: the panel says so and asks you to press **Verify** (which sends it again, still safe inside a day) or **Descartar**.
  **Descartar** reads the casino once and drops the unanswered operation; a blackjack deal that the building did apply is recognised by its hand, and
  for a purchase, cash-out, spin or bet the panel tells you to check your chips, because the building shows no record of that one operation.
- **Blackjack.** The hand you see is the one the building reports, with the time left before it stands by itself after 60 idle seconds; when that time
  is over the buttons stop and the panel reads the result.
- **Going back to the local wallet.** If chips or an open hand are still on the building, the panel says so. Nothing is moved automatically.

## Related

- How coins work overall: [[How the Economy Works]].
- Pools, "Buy now" and the other pending operations: [[Shared Goals and Pools]].
