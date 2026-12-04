# Security and privacy

Busybits runs on your machine, reads files your tools already write, and sends nothing anywhere unless you turn on a feature
that says so. This page lists what is read, what is protected, and what is opt-in.


## The short version

- **Read-only:** Busybits never writes to your tools' folders. The exceptions are the installers you run (`busybits setup`,
  `uninstall`), which edit settings with a backup first, and the extensions they install.
- **Local only by default:** the server accepts connections only from the computer it runs on. **There is no telemetry.** The
  one external call is the version check on packaged installs (an anonymous request to `registry.npmjs.org/busybits` every 6
  hours; `HABBLAUD_UPDATE_CHECK=0` turns it off).
- **No credentials:** Busybits does not read passwords or access tokens. From each Claude Code account's `.claude.json` it
  uses only the email, the organization and the `/usage` cache.
- **Masked secrets:** tokens and passwords in known formats (`Bearer`, `-u user:pass`, `TOKEN=`, `sk-...`, `ghp_...`, `AKIA...`
  keys, JWTs, passwords in URLs) become `***` before they reach the browser.

## The local gate

The private pending marks on sessions and arranging rooms (floor editor, `POST /api/rooms/layout` and `/reset`) follow the attention trust instead: this computer, or a logged-in remote session with a control feature
(never a view-only viewer); they need no `terminal` feature. Everything else that acts on your sessions (terminal, answering permissions, messages, New agent, pairing, the audit log, the
character editor) is **owner-only** and applies one strict local-request gate:

- The `Host` must be exactly `localhost`, `127.x` or `[::1]` (`*.localhost` does not count).
- The request must carry **no proxy headers** (`Forwarded`, `X-Forwarded-*`, `X-Real-IP`, `Via`, `CF-Connecting-IP`...), so a
  reverse proxy in front of the main port cannot reach these routes. Use the phone port for remote access.
- The connection must come from a loopback address (in Docker, from the container's gateway or the container itself).
- Writes need JSON and a local origin, so a website open in your browser cannot send them. The server also refuses unknown
  `Host` names (DNS rebinding) and cross-origin `POST` requests (CSRF).

A refused request gets 403 and, when it did not look like you at your own computer, an entry in the audit log.

**The honest caveat:** any program or person that can reach `http://localhost:4747` on your machine, including an agent running
a command, has the same power as the page: it can answer permissions, send messages and use New agent. On shared computers or
with agents running unsupervised, set `HABBLAUD_PTY=0` and `HABBLAUD_MENSAGENS=0`, and (from a clone) install the mod without
the plugins that act: `npm run mod:install -- --sem-permissoes --sem-mensagens`.

## The audit log

Every state-changing action that did **not** come from you on this computer is recorded in `~/.habblaud/audit/audit.log`
(JSON lines, mode `0600`, rotated at 5 MB, 3 files kept): the phone with login, a paired machine acting on the central (and
the reverse), and a building teammate's request. Each entry has the time, actor, origin (`remote`, `satellite`, `building`, or
`network`), action (`spawn`, `message`, `pty-open`, `pty-input`, `permission-answer`, `demo-toggle`, `task-change`,
`settings-change`, `pairing`, `building-link`, `building-request`, `login`), the target id and the result (`ok`, `denied`,
`failed`).

**It never contains secrets:** message text, terminal input, tokens, cookies, passwords, pairing codes and file contents never
reach it (a message is logged as its size in bytes), and free text is scrubbed anyway. Refused attempts are logged too,
rate-limited so a flood cannot fill the disk. What you do on `127.0.0.1` is not logged. Read it in **Settings › Activity log**
(filters, and **Download** as JSONL) or with:

```bash
busybits audit --since 24h
busybits audit --json
```

Both only work from this computer; the phone gets 403 even with a login.

## Strict headers and embedding

Every response carries a `Content-Security-Policy` that allows only what Busybits itself serves (scripts, fonts and images from
its own origin, connections back to the same origin, `base-uri 'none'`, `frame-ancestors 'none'`). Scripts have no
`unsafe-inline` and no `unsafe-eval`; styles allow `unsafe-inline` only because the interface sets style attributes. It also
sends `X-Content-Type-Options`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, cross-origin isolation headers and a
`Permissions-Policy` that turns off camera, geolocation and USB and keeps the microphone only for dictation.

**Frame ancestors (opt-in embedding):** by default nothing may embed the office. To embed it in a VS Code panel or another
local dashboard, set `HABBLAUD_FRAME_ANCESTORS` to the allowed origins:

```bash
HABBLAUD_FRAME_ANCESTORS=http://localhost:5173,vscode-webview://*
```

Each entry must be `scheme://host[:port]` with `http`, `https` or `vscode-webview`; paths, credentials, keywords and wildcards
(other than `vscode-webview://*`) are refused (the log says which entry was ignored). A framed office is exactly as powerful as
the page itself, so list only sites you trust. The phone port never takes this list. There is no `Strict-Transport-Security`
(the local port is plain HTTP on loopback and HSTS would pin every other local app to HTTPS).

## What is stored, and for how long

| What | Where | Kept |
| --- | --- | --- |
| Timelapse timeline (summaries only, no conversations or emails) | `timeline/` | 7 days by default (Settings › Storage) |
| My day stats (aggregate numbers) | `stats/` | 30 days |
| Attachments you send | `attachments/` (folders 700, files 600) | 7 days by default, or **Delete attachments now** |
| Message text | nowhere | gone once delivered |
| Character choices | `names.json` | 60 days without use |
| GitHub pictures of people in the Pull requests window (public avatars, fetched by this computer) | `pr-avatars/` (folder 700, files 600) | 24 hours each; at most 500 files / 20 MB |
| Session history (the sessions this machine has seen: titles, folders, first prompt; owner on this computer only, never sent to the building or teammates) | `session-history.json` (0600) | Up to 2000 sessions / 180 days |
| Look salt | `look-salt` (0600) | forever; never sent anywhere. It makes an agent's published look unlinkable to its path or account |
| Phone login | scrypt hash only; the session cookie is `HttpOnly`, `SameSite=Strict`, `Secure`, HMAC-signed | 30 days |

## Opt-in features and what they add

- **Terminal and chat view:** the full conversation (and ended sessions' history) leaves the server only with Busybits
  reachable only from this computer, opened through `localhost`. There is no way to turn it on with the port exposed.
- **Answering from the office:** the hook only talks to `127.0.0.1`; when in doubt (Busybits down, an error, a timeout) it exits
  without deciding and the terminal decides. "Always allow" only applies a rule that the tool itself suggested.
- **Sending messages and New agent:** see the caveat above. Attachments are checked by content, written only to the
  attachments folder, and never executed.
- **Phone with login:** only exists after you run its setup. A second HTTPS port, a CA that only signs `.local` names,
  `localhost`, your address and private IPs, and a password stored as a hash. What it may do comes only from
  `HABBLAUD_REMOTE_ALLOW`, never from the Host header.
- **Multiple machines:** the central listens only on its Tailscale address, over TLS with its own CA that satellites pin;
  tokens are hashed and revocable; generating codes and revoking are local-only.
- **Buildings:** your Busybits filters the floor on your machine; hidden rooms reveal nothing (see
  [[Buildings and Teammates]]). The link token is stored `0600` and never shown or put in a URL.
- **Browser push:** the same minimal text, encrypted for each device (RFC 8291); the subscriptions and the VAPID private key stay in `push.json` (mode 0600); only the owner (or a phone with `permissions`) manages them ([[Notifications]]).
- **ntfy alerts:** agent name, room and kind of event only; topics on ntfy.sh are public by name ([[Notifications]]).
- **Habblaud World:** off by default; nothing leaves until you create an account; only the fields listed in
  [Buildings and Teammates](Buildings-and-Teammates#city-status-in-progress) are sent.
- **Codex, Grok, Cursor, OpenCode, Antigravity:** read-only access to the specific files listed on [[Agents and Sources]];
  Busybits never opens their credentials, settings or databases.

## Dependency audit

`npm run audit` (from a clone) runs `npm audit --omit=dev --audit-level=high`; CI runs it on every push. If the registry
cannot be reached it warns and passes (`--strict` fails instead). It only reports; upgrading is a separate change.

## Reporting a problem

The source is private but issues are public at
[Midnightgb/busybits-issues](https://github.com/Midnightgb/busybits-issues/issues). Include your version and OS, and redact chat
text, file paths, account names and tokens first. Never attach session files or `.env`.
