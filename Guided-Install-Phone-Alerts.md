# Guided install: phone alerts with ntfy

Gets a push on your phone when an agent **needs you** or **stopped with an error** (and, if you keep them on, when a leader leaves you a note or your weekly report is ready). ntfy is configured in the Busybits settings
panel (there is no command for it), so this prompt guides you through it and checks the pieces it can check.

## The prompt

```text
Help me set up phone alerts for Busybits with ntfy. Follow these rules strictly:

RULES
- Never print or paste secrets. In particular never show an ntfy access token, and do not write any topic or token to a file or
  into a command that I did not ask for. A topic on ntfy.sh is readable by anyone who knows it, so treat it as private.
- Do not use any API or file to configure ntfy: the configuration is done by me in the Busybits Settings panel.
- Ask me before any action that changes my system. Wait for my yes.
- If a command fails, show me the one error line and stop.

STEPS
1. Confirm Busybits runs: `curl -s http://127.0.0.1:4747/api/health` returns "ok":true. If not, stop.
2. Ask me one question: "Do you want the public server https://ntfy.sh (easy, topics are public by name), or your own ntfy
   server?" If my own, ask me for its address (http or https).
3. Give me these instructions to do myself, one numbered list, and wait for me to say I finished each part:
   a. Install the ntfy app on my phone.
   b. Open http://localhost:4747 on this computer, then Settings > Phone alerts (ntfy).
   c. Set the server (the default is https://ntfy.sh), press "Suggest" to fill a long random topic (do not type a short or
      guessable topic), and choose which events to send (needs you, error, finished, reminders, leader for notes from my leaders, weekly for the weekly report; all are on once alerts are enabled). Leave "Include the project name" off unless I want
      project names in the alerts. If my server needs a token, paste it into the access token field there myself.
   d. In the ntfy app, subscribe to the exact same topic (tell me to copy it from Settings, not from this chat).
   e. Press "Send test" in Settings and confirm the phone buzzed.
4. Explain what is and is not sent: one short message per event like "Ana needs you · shop" with the agent name, room and kind of
   event; never prompts, commands, permission details or file paths. At most one alert per agent and event every 2 minutes. Leader notes and the weekly report never carry their text or names and wait through the quiet hours (22:00 to 08:00 by default).
   Mention that Settings > Notifications also has an optional, off-by-default Daily summary (one push a day with counts only, at an hour I pick); do not turn it on for me.
5. Warn me: on ntfy.sh anyone who knows or guesses the topic can read the alerts, so keep the topic secret, or set an access
   token, or self-host. The token is stored write-only in ntfy.json in the Busybits data folder.
6. Verify what you can without touching secrets: Busybits answers `/api/health`. Ask me to confirm the test notification arrived.
   If it did not, ask me to check, in this order: the topic is identical in both places, the server address is right, the phone
   has internet, and the Settings panel shows no error.
7. Summarize and tell me how to turn alerts off: switch "Phone alerts" off in Settings.
```

## Notes

Alerts are one-way: to answer a permission, open the office ([[Phone and Remote Access]]). More about what ntfy does and its
limits: [[Notifications]].
