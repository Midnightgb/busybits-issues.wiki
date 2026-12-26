# Notifications

Busybits tells you when an agent needs you in four ways: inside the page, in the browser, as a browser push that works with
the tab closed, and (optionally) as a push to your phone through ntfy.

## Several agents asking for the same thing

When two or more agents wait for an answer to **exactly the same request** (same agent tool, tool, folder, permission mode
and complete arguments; for Claude Code's Bash
the free-text description does not count, since it is not executed), one card takes the top of the attention dock: "5 agents ask for the same thing", with the command,
the folder and the names (each with that agent's own description of the command). **Allow these 5** (or **Deny these 5**, with one reason for all) first opens the full list and
the whole request; a second press there decides. Each request is still answered and recorded on its own, and the result
says when one had already been answered. A group answer never adds an "always allow" rule. **Answer one at a time** under
the card brings the usual one-by-one card back.

While a group card is up, the dock under it lists only the agents that are not in it. The confirm button sends exactly
the requests it counts at that moment; one that is no longer on screen is not sent, and the result says so. It stays off
until every line of the request (tool, folder, mode and command) has been on your screen; **Show what is left** scrolls to
the next part, and if the group gets smaller the check starts over. In a low window, such as a phone held sideways, the
card is shorter and shows one group at a time.

A request for the same tool that is not identical stays out and keeps its own card. When it is a close lookalike, its
sheet in the line at your door has its corner torn off and a small "≠"; from zoom 2.5, or when you point at it, a note
shows the first character that differs, and the dialog and that agent's permission card show it too. Other requests are
only named. The sheet is whole again once the group is gone.

The dialog names the agent tool and the raw tool name above the arguments, its buttons stay on screen while the middle
scrolls, and a list of names longer than its box says how many more there are.

A request stays on its own whenever the office cannot prove it is identical: it is too long to show in full (about 4,000
characters), the office would mask something in it (a secret, or text that looks like one), it comes from another account or
Codex home, the permission hook is older than this feature or sent no permission mode, a number in it cannot be compared
safely, or it is a question or a plan approval. Requests from another machine group only with that machine's own. Update
the permission plugin (and the Codex hooks) on every machine to get groups.

## In the page

- A **notice** pops up on screen when an agent fails, is overloaded or a machine goes offline. Notices also go to the feed.
- The **attention dock** is one brass call-bell card at the bottom of the screen for everyone who **needs you** (permission,
  question, dialog), on desktop and on a phone. It shows the agent that has waited longest, like "Gustavo needs you · +3
  more". Move through the queue with the **arrow keys** or by **swiping** sideways, press **Reply** to answer inline (an agent
  that asks for a permission opens its permission card instead), and use the X to dismiss one; it comes back if that agent
  waits again. Each waiting agent also has a small **numbered bell** over its head in the office, in the same order as the
  queue (1 to 9, then "9+"). With a screen reader, the card is a region named "Who needs you" and says "Gustavo needs you: ...
  1 of 4" as you step.
- The **need you** counter in the top bar (and `P`) takes you to each request.
- **Sounds** (off by default): a bell when someone needs you, plus typing, elevator and pneumatic post sounds. **Settings › Sounds** has a
  master volume and per-category switches; with the tab hidden only the bell rings.
- **Browser notifications** (**Settings**, asks the browser for permission) show the same alerts while the tab is in the
  background.
- **The bell** next to the trophy holds short notes from your leaders and the weekly report notice (see below).
- **Achievement toasts:** earning a tier shows a gold-bordered toast once, with the badge and the coins ([[Achievements and Economy]]).
- **What's new:** after an update a cork board with photos of the newest changes opens by itself, once ([[Getting Started]]). It never
  opens in presentation mode or on a page you reached through an alert.

## A conversation open twice

When one conversation runs in two terminals, the browser notification says so, with the plain Busybits icon, and a toast
appears in the page. It is not counted as an agent that needs you.

## Notes from the leaders (the bell)

A leader (a session you named with `/rename`, see [[Task Board]]) can leave you a short plain-text note under its session title:

```bash
busybits notify "<text>" --kind fyi|review|decision [--task T-12] [--choice "A" --choice "B"]
```

The `notify_owner` tool of the busybits-tasks plugin does the same. The kinds:

- `fyi` stays in the bell (past 20 a day from one leader, the older ones collapse into "N more").
- `review` also sends one ntfy digest at most every 2 hours.
- `decision` reaches your phone at once (ntfy at high priority and web push) with up to 4 one-tap choices; your answer comes back to
  the leader as a reply on the card.

Phone alerts for notes never carry the note text and wait through the **quiet hours** (22:00 to 08:00 by default). Notes live on the
central machine (`leader-notes.json`, owner only, 500 notes), so run `busybits notify` on the central machine.

## Weekly report notice

When a weekly report is ready you get one notice: the bell, ntfy (the **weekly** switch) and browser push. See [[Weekly Report]].

## Daily summary (Pocket pulse)

One push a day with the day's counts, for example `Today: 14 tasks, 2 PRs merged, 0 red CI, standup 2 of 3`. In **Settings › Notifications › Daily
summary**, turn the switch on and pick the hour (00:00 to 23:00, local time). It is **off by default** and nothing is sent until you turn it on.

- **What it holds:** numbers and fixed words only: tasks closed today, PRs merged, red CI incidents that started today and the standup board's
  done notes (left out when no board was drawn). Never a project, room, task or agent name, a path or a branch.
- **Where it goes:** the ntfy topic and the browser push devices you already set up (an ntfy topic needs ntfy turned on; the per-event ntfy switches do not apply).
- **When:** at most once per local day, at the hour you chose or when your quiet hours end if they cover it; the day is written to `pulse.json` before
  the send, so a restart never repeats it. Turning it on (or moving the hour) after that hour has passed waits for the next day.
- **Never:** in demo mode, on a satellite, on a dev or scratch server (data folder under a temp directory) or in tests.

## Desktop app notifications

The desktop app shows one OS notification when an agent needs you or a job failed (the same events ntfy sends, not "finished"), only
while its window is not focused. Clicking it opens the window ([[Getting Started]]).

## Browser push (no app needed)

**Settings › Notifications › Push notifications (browser)** makes your browser (phone or computer) show a notification when
an agent **needs you** or **stopped with an error**, **even with the tab closed**. It uses the browser's own push service
(a service worker plus the Web Push API with VAPID), so there is nothing to install and no third party reads the text: the
message is encrypted for your device.

**How to turn it on:** open Busybits on the device that should get the alerts, go to **Settings › Notifications**, optionally
name the device, press **Turn on for this device**, allow notifications when the browser asks, then press **Send test**. Each
device you turn on appears in the list; **Remove** forgets it (it also stops the browser's subscription when it is the
device you are on). A device that uninstalls the browser or revokes the permission is dropped by itself: when the push
service answers 404 or 410 the subscription leaves the list.

**Browser requirements**

- The page must be **HTTPS** (the remote port already requires it) or `http://localhost`/`http://127.0.0.1`. A plain
  `http://192.168.x.x` address cannot subscribe: the browser refuses push there.
- **iPhone and iPad (iOS 16.4 or later):** open Busybits in Safari, **Share › Add to Home Screen**, then open it from the
  Home Screen icon and turn push on there. Safari tabs cannot receive push.
- Chrome, Edge and Firefox on Android and desktop work from a normal tab; Safari on macOS 13 or later works too.

**Who can use it:** the owner on this computer, or the phone with login when `permissions` is in `HABBLAUD_REMOTE_ALLOW`
(the alerts are about permission requests). A view-only phone (`none`) and any other client get 403.

**What is sent:** a fixed title (`Busybits`) and the same short text as ntfy, such as `Ana needs you · shop`: agent name,
room and kind of event, never prompts, commands, permission details or file paths. It also carries a **main agent finishing
its turn** and a **card reminder** for a card you own (see below). It comes from the same notices as the toasts: one alert
per agent and event every 2 minutes, at most 6 per minute. The push notification opens the home page (never a deep link, so
no agent id leaves the machine). The server only posts to the browsers' push services (Apple, Google, Mozilla, Windows),
never follows a redirect and gives up after 10 seconds.

**While you present:** an agent or room that presentation mode hides sends no browser push, no browser notification and no alert of the
desktop app, because any of those screens may be the one you share. ntfy still tells your phone.

**Where it is kept:** `push.json` in the data folder (mode 0600): a VAPID key pair made the first time push is used and one
entry per device. Nothing in the API ever returns a device's endpoint or keys. Deleting the file resets the keys; devices
then turn push on again.

## Phone alerts through ntfy

Without opening the office on your phone, Busybits can push a short alert to [ntfy](https://ntfy.sh) when an agent **needs
you** (permission, question, dialog), **stopped with an error** (a failed job), a **main agent finished its turn**, or a
**card reminder** fires for a card you own, plus a leader's note and the weekly report. It is **off by default**.

Each event has its own switch (all **on** once you enable alerts): needs you, error, finished, reminders, **leader** (notes from the leaders) and **weekly** (the weekly report). **Finished** alerts use priority 3 and a check tag;
**needs you** and **error** stay at priority 4. **Reminders** are the card timers that fire on a card you own (see the
[Task board](Task-Board.md) timers) — priority 4 with an alarm tag, text `Reminder: T-12 <title>`.

![Settings › Phone alerts (ntfy): server, topic, access token and which events to send](images/ntfy.png)

**How to turn it on**

1. Install the ntfy app on your phone.
2. In Busybits open **Settings › Phone alerts (ntfy)**. Set the **server** (default `https://ntfy.sh`; `http` or `https` only;
   a self-hosted one works), a **topic** (required; **Suggest** fills a random one), an optional **access token**, and which
   events to send.
3. Subscribe to the same topic in the app, then press **Send test**.

Only the owner on this computer can read or change these settings (the phone port gets 403, login or not).

**What is sent:** one `POST <server>/<topic>` with a short text such as `Ana needs you · shop · Pop!_OS`: agent name, the
event phrase, room, and the machine label (the label the office shows for the agent, or `HABBLAUD_MACHINE_LABEL`; omitted
for the local machine when it has none). Never prompts, commands, permission details or file paths. **Include the project
name** adds the project folder.

**Open link (optional):** set a base URL (such as `https://box.ts.net`) and each alert gains a ntfy **Click** button that
opens Busybits focused on the agent (`?agent=…`) or, for a card reminder, on the card (`?card=…`). Empty: no button. The
base is validated as `http`/`https` like the server address.

**Behavior:** the alerts come from the same notices that drive toasts and sounds. One alert per agent and event every 2
minutes, at most 6 per minute in total. A failed send is logged once and never affects the office. There is no "stuck"
alert (stuck detection does not exist yet).

**Privacy**

- ntfy.sh topics are **public by name**: anyone who knows or guesses the topic reads the alerts. Pick a long random topic, set
  an access token, or self-host.
- The token is stored in `ntfy.json` in the data folder (mode 0600), is write-only (the API and the UI only say it is set) and
  is sent only as `Authorization: Bearer` to your server.

## Limits

- ntfy alerts are one-way: you cannot answer a permission from the push; open the office (or the phone login page, see
  [[Phone and Remote Access]]).
- Alerts only exist while Busybits is running.
- Browser push is one-way too, and it needs the browser to be allowed to run its service worker in the background (some
  phones' battery savers delay or drop push for apps they put to sleep).

Step by step with an AI agent: [[Guided Install Phone Alerts]].
