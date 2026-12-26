# Weekly report

Every **Monday** Busybits freezes last week into a page: how long your agents worked and waited for you, the busiest day, each project,
the longest wait, the **MVP agent** (shown with what it wears, its haircut and dye), the coins you earned and spent, your share of what
the agents earned, what they bought and the tier of each achievement ([[Achievements and Economy]]).

## Where to find it

- You get **one notice** when a report is ready: the bell in the app, a phone alert through ntfy (the **weekly** switch in
  **Settings › Phone alerts (ntfy)**) and browser push. The phone alert waits through the quiet hours (22:00 to 08:00 by default) and
  carries only the working and waiting hours, never names ([[Notifications]]).
- **Weekly reports** in the day window lists every report; each row shows that week's own Monday-to-Sunday range in the page's
  language. The report itself is the page `/week.html`.
- Reports are read-only and owner-only: they open on this computer or through the remote port with a login.

## Monday awards and the Employee of the Week

The first time you open the office after a new report, the central starts one ceremony for that report (once per report, also across
restarts). It needs at least one real agent in the office; with nobody there it waits for the next time you open it.

- The agents present gather in the **reception lobby** for about a minute. The week's **MVP** walks to a small podium and **three
  award cards** pop up. The cards come from the week's real numbers: **Most tasks** (tasks closed; standup notes do not count), **Most patient** (the longest wait
  of the week), **High roller** (coins in bets) and **Most hours** (hours worked, always available). The MVP's best standings come
  first; a quiet week shows fewer cards. The cards sit over the office and let clicks through; **Close** dismisses them.
- The MVP earns **30 coins gross** once per report, through the same income path as a task: **24 go to the agent and 6 to you** as the
  usual cut, never a new kind of credit. It is stored (`<data folder>/economy-awards.json`), so a restart pays nothing twice. If the
  MVP already left, nothing is paid and nobody is liquidated for it.
- A **framed portrait** of the MVP, in the outfit it really wears (the same picture the report shows), hangs on the **left end of the
  reception wall** until the next report. If no portrait could be made, the frame shows a plain silhouette.
- Reports frozen before this existed celebrate their hours only, and a report older than two weeks is not celebrated.

## Day postcard

A small picture of one day, made to paste into a chat or a README. Tap **Make postcard** on the timelapse bar (for the day you are
watching) or **Make a postcard of the busiest day** at the top of a weekly report (when that day is no longer recorded, the page says so instead). A 1200x630 card appears in a preview with **Save PNG**
(on a phone it opens the share sheet).

- **What is on it, and nothing else:** the date, how many agents were working at the day's busiest minute, tasks closed, PRs merged,
  the standup progress, the red CI count, your pet and a pixel-art slice of the office at that minute. A number Busybits does not know
  for that day is left out: PRs merged and the standup board only exist for the current day, and the red CI tile is left out when
  there was none.
- **What is never on it:** a project, room, agent or machine name, a folder, a task title, a speech bubble, terminal text, a window
  title, a door code or a building name. Rooms read **Room 1**, **Room 2**, and agents have no name tag. Your pet shows its species
  and coat, never its name.
- **Nothing leaves the browser.** The card is drawn in the page from the day's recording the server already keeps; no route is new,
  nothing is uploaded, and it pays no coins and counts for no achievement. You save the PNG by hand.
- The button is off, with a reason, when the day has no recording or nobody worked that day.

## Incidents line

The **Moments of the week** card **Incidents** says how many CI incidents opened in the week, the median minutes from red to green of the
ones fixed, and the longest stretch without a red CI that ended with the week (in days). It names a room only when the report already
lists that room under its projects; project folders are never in the report. Weeks frozen before this existed, and weeks with no CI seen,
have no such card.

## Several machines

Only the **central** builds reports, and it adds up its own days **and every linked machine's** before it freezes the week. The **By
machine** section shows each machine's hours worked, hours waiting for you, tokens in and out and cost.

- Right after the central starts, it waits up to 5 minutes until every linked machine was seen online before freezing a week.
- A machine that is offline holds the week for up to 24 hours; after that the week is frozen without it and the page names the missing
  machine. A machine away for more than 7 days is not waited for, only named as missing.
- Weeks already frozen that still lie inside the 30 days of stats are rebuilt once with the linked machines (the old file is kept next to
  it as a backup).

## Details

- Missed weeks inside the 30-day stats window are built too, but never weeks before your first day of data.
- Reports are files in `<data folder>/weekly/<year>-W<nn>.json`. `HABBLAUD_WEEKLY_TZ` sets the time zone of the week
  ([[Settings Reference]]).
- Achievements tied to it: **Week in review** (opening 1, 4, 12, 26 or 52 different weekly reports).
