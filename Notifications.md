# Notifications

Busybits tells you when an agent needs you in four ways: inside the page, in the browser, as a browser push that works with
the tab closed, and (optionally) as a push to your phone through ntfy.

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
- **Sounds** (off by default): a bell when someone needs you, plus typing and elevator sounds. **Settings › Sounds** has a
  master volume and per-category switches; with the tab hidden only the bell rings.
- **Browser notifications** (**Settings**, asks the browser for permission) show the same alerts while the tab is in the
  background.
- **The bell** next to the trophy holds short notes from your leaders and the weekly report notice (see below).
- **Achievement toasts:** earning a tier shows a gold-bordered toast once, with the badge and the coins ([[Achievements and Economy]]).
- **What's new:** after an update, the **What's new** window shows what changed since you last looked, each item with a line on how
  to try it. Which items you have seen is remembered on the server, so the computer and the phone agree and nothing repeats.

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
