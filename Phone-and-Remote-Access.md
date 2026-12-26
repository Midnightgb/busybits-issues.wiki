# Phone and remote access

By default Busybits only accepts connections from the computer it runs on. There are three ways to reach it from a phone, from
the simplest (and least protected) to the safest.

![Busybits on a phone: usage at the top and the room list as a drawer](images/phone.png)

| Way | Protection | Needs |
| --- | --- | --- |
| **Same Wi-Fi, no login** | None: anyone on the network sees the office | One setting |
| **Phone login with HTTPS** (recommended) | Username, password, HTTPS and a restricted local CA | A clone of the repository for the setup step |
| **Away from home** (Tailscale) | The login port, published only to your devices | Phone login + Tailscale |

## Same Wi-Fi, no login

```bash
echo "HABBLAUD_HOST=0.0.0.0" >> ~/.config/habblaud/env
systemctl --user restart busybits
```

(Use `set_env`, the helper in [[Settings Reference]], to avoid duplicate lines.) Then open `http://<computer-ip>:4747` on the
phone (Linux: `hostname -I`; macOS: `ipconfig getifaddr en0`). To open it by name add `HABBLAUD_ALLOWED_HOSTS=my-mac.local`.

> With this, any device on the network can see the agents' activity (commands, files, session titles). Use it only on
> trusted networks. **The terminal, answering, messages and New agent stay off while the port is exposed.** To go back, delete
> the `HABBLAUD_HOST` line and restart. From a clone with Docker: `printf 'HABBLAUD_BIND=0.0.0.0\n' > .env && npm run docker:up -- --no-build`.

## Phone with login and HTTPS (approving requests)

A **second port** with a username, a password and HTTPS. Port 4747 stays local (hooks, plugins and your browser keep working
without a login); the remote port goes to the network and every request on it needs a login. What separates the two is the
port a connection arrived on, never the Host header. Nothing exists until you run the setup.

> The setup script is **not in the npm package yet** (there is no `busybits remote` command): run it from a clone of the
> repository. It writes into `~/.config/habblaud/env` and `~/.habblaud/remote-tls`, which a packaged install's service reads
> after a restart, so the clone is only needed for this step.

```bash
npm run remote:setup                  # from a clone: username, password, address name, optional own address
systemctl --user restart busybits     # packaged/Node install (macOS: launchctl kickstart -k gui/$UID/com.busybits.server)
npm run docker:up                     # Docker install, instead of the restart
```

Options: `--user <name>`, `--name <name>` (address `<name>.local`, default `busybits`), `--domain <address>` (your own address,
needs a DNS entry on your router), `--no-service`, `--off` (turn it off, keeping the CA).

The script writes the username (`HABBLAUD_REMOTE_USER`) and only the **scrypt hash** of the password
(`HABBLAUD_REMOTE_PASSWORD_HASH`); plain-text passwords are rejected by the server. It creates a local CA and the server
certificate in `~/.habblaud/remote-tls` and leaves a service announcing `<name>.local` on the network (mDNS). Open
`https://<name>.local` on the phone (add `:4748` if 443 was taken). The first time, accept the warning, tap **Install the
Busybits certificate** and trust it (iPhone: Settings › Profile Downloaded › Install, then Settings › General › About ›
Certificate Trust Settings; Android: Security › Encryption & credentials › Install a certificate › CA certificate), checking
the fingerprint the setup showed.

- **Restricted CA:** it only signs `localhost`, `.local` names, your own address and private-network IPs; even if its key
  leaked, a certificate for any other site would be rejected. The CA key never goes into the container.
- **What the phone can do** is set by `HABBLAUD_REMOTE_ALLOW`: `permissions` (the default: approve or deny requests and answer
  questions), `messages`, `terminal` (live terminal, deliveries, **End**, and **Stop the response**; typing into the interactive terminal and **Take over here** never work from the phone),
  `spawn` (New agent, **End**, and **Stop the response**), `demo`, `wallet` (off by default: the casino, purchases, chip-ins and agent transfers with your coins; a login without it only sees the wallet), comma-separated, or `none` (view only).
- **Deliveries:** with `terminal` allowed, the box button lists what each agent finished, with a summary and attachments.
- **Session:** 30 days; changing the password ends all sessions; **Settings › Phone access › Sign out** ends one. After 5
  wrong passwords in a row, each new attempt waits from 1 second up to 5 minutes.
- **Without HTTPS** the remote port does not start; `HABBLAUD_REMOTE_INSECURE_HTTP=1` forces plain HTTP (password and cookie in
  the clear): do not.

## Away from home (Tailscale)

With Tailscale on the computer and the phone:

```bash
tailscale serve --bg --https=443 https+insecure://127.0.0.1:443
```

publishes the remote (login) port only to your own devices, with a valid certificate at
`https://<computer>.<tailnet>.ts.net`; add that name to `HABBLAUD_ALLOWED_HOSTS`. Always point it at the remote port, **never
at 4747** (which has no login).

## Using it on a phone

The interface adapts to small screens: usage at the top, rooms in a drawer, details opening from the bottom, a **More** menu in
the top bar, the chat view by default and a soft-key bar for the terminal. Phones cannot edit rooms.

- **Gestures:** one-finger drag with fling, pinch to zoom, double tap and long press on a room.
- **Settings is a list of sections** on a phone (You, Office and agents, Notifications, System), each row with an icon, the section name and a one-line hint. Tap a row to open that section full-screen; the **back** button, Escape and the phone's back gesture return to the list. Opening Settings straight on a section (Avatar, Getting started, What's new) skips the list. The desktop keeps its tabs.
- **The chat follows the keyboard.** On an iPhone, opening the keyboard in the terminal window no longer hides the message box: the header and the Chat/Terminal/Changes switch stay put while only the message list shrinks, and the header clears the status bar in a home-screen app.
- **Leaders' notes and the weekly report** reach the phone as push alerts ([[Notifications]], [[Weekly Report]]).
**Dictation** (New agent and the message box) needs `whisper-cli` and `ffmpeg` on the computer and never sends your voice off it.

## What works from the remote port

- **Per `HABBLAUD_REMOTE_ALLOW`:** `permissions` (approve or deny requests and answer questions), `messages` (send messages and images, manage custom rooms and favorites), `spawn` (New agent, **End** a session, and **Stop the response**), `terminal` (read-only live terminal view, deliveries, **End** a session, and **Stop the response**), `demo` (Demo mode toggle), `wallet` (spend your coins: casino cashier and rounds, shop purchases, chip-ins to goals and agent transfers; never implied by the other features). On this computer the same routes also refuse any request that does not come from the Busybits page itself (no `Origin` header, or one that is not this page), so a script or an agent with a shell cannot spend your coins by calling the API.
- **With login and any control feature (`permissions`, `messages` or `terminal`):** marking and clearing pending sessions, opening and closing office doors (the owner signed in with a control feature; a view-only login is refused), marking rooms and agents as seen, editing rooms and My office from a computer (phones and touch-only devices still see the arranged floor only), presentation marks and toggle, and checking for updates.
- **View-only (`HABBLAUD_REMOTE_ALLOW=none`):** shows the live office only; every write above is refused. While you present it leaves out the agents and rooms you marked
  with **Hide when presenting**, and gives no recordings and no day numbers.
- **Stays local-only:** the interactive terminal (**Take over here** and typing into a session), room renaming, sharing a room with a building, office party, the character/pet/default-look editors, the team roster, the audit log, pairing and building linking, storage and history retention settings, applying updates, and dictation/host file pickers.

## Limits

- The remote port can never use the interactive terminal (**Take over here** or typing into a session), the character editor or room renaming, and phones/touch-only devices cannot edit rooms.
- Everything it does is recorded in the audit log ([[Security and Privacy]]).
- Whoever has the password gets what you allowed with `HABBLAUD_REMOTE_ALLOW`: choose a strong one and allow only what you need.
- If the computer's IP changes, `docker:up` re-issues the server certificate with the same CA when needed.

Step by step with an AI agent: [[Guided Install Phone Access]].

## The round: one request after the other

When several agents wait, tap **+N more** on the card at the foot of the screen, or flick that card upwards. The oldest
request opens and, after you tap your answer, the next one comes by itself. The strip at the top says who asks, where and
how many are left; tap the arrow to skip one and the cross to stop. It never answers for you.
