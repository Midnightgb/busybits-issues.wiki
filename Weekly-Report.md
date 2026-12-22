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
- Achievements tied to it: opening 1, 4 or 12 different weekly reports.
