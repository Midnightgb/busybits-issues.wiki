# Casino

The casino is a room of the office like the others, bought through a room collection (5,000 coins; see [[Shared Goals and Pools]]) or,
with a building account, bought outright. It takes **two room cells side by side** and is drawn as one wide room with no wall between
them: slot machines, a roulette table, a blackjack table, a poker table, a craps table (decoration), a bar, the cashier cage, a red
carpet, a velvet rope to the VIP corner, the dealer, a croupier, the cashier, a VIP guard, a waiter and the cat mascot at their posts.
It is a layer of play: nothing here changes what your real agents do. For the big picture of coins see [[How the Economy Works]].

## Playing

There is no button and no window for it: **click a piece** (tap it on a phone) and your avatar walks there and opens that piece's small
panel next to it (a bottom sheet on a phone), which closes when you leave:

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
- **Roulette:** a pixel green-felt betting board (the 0 on top, 1-36 in three columns with red and black cells, 1st/2nd/3rd 12, Red, Black,
  Even, Odd; European single zero, only the bets the table pays). Tap a cell to bet on it; a chip with your amount sits on it. A pixel
  wheel spins and the ball slows down into the pocket of the number the central drew, and that cell is marked with a star.
- **Win badge:** a win pops a pixel badge over the reels, wheel, hand or poker table for about 2 seconds ("GANHOU!" / "YOU WON!", "BIG WIN!",
  "JACKPOT!" with coins and chasing marquee lights, "NATURAL!" for a blackjack, "YOU WON THE POT!" at poker), then settles into the status
  line. A loss is only a quiet line. The Chips number in the header counts up (about 600 ms) and flashes gold with a floating "+N", where N is
  what the chips really rose by. Under it a small hint says chips turn into coins at the Cashier (not shown with a building account, where
  the coins live on the building).
- **VIP table:** when you do not own the pass, a small closed note at the bottom of the panel says the VIP table (x5 bets) is locked.
- **Poker:** a green-felt oval table with seats; cards slide from the dealer to the seats and your two cards flip, board cards drop in one by
  one, bets slide to the pot and the pot slides to the winner. The poker rules are unchanged.
- **Cashier:** buying chips sends pixel coins from the coin balance to the chips, cashing out sends chips to the coins; both numbers count
  to the balances the central returned, only after it answered OK (an error animates nothing). Buying a perk stamps an "unlock" pop on its
  row. A perk you cannot afford is a dimmed, disabled button with the reason under it.
- With reduced motion: no scrolling reels or spinning wheel (the result is shown directly), no count-up, flying coins or blinking, and the
  badge appears without a bounce. The result is also announced as text (a polite live region) and never depends on colour alone.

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
themselves with their own wallets, and the owner's poker table is not available on the account. A building without the casino keeps the old note:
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
