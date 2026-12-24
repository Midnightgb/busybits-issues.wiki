# Machine Health

One window that tells you whether the agent setup of every machine you use is fine. Open it with the **Machine health**
button on the top bar, or from the command palette.

It is optional. Until something reports, the window is empty and nothing else changes. Busybits does not care how your
configuration is managed: any script that can send JSON is a reporter.

## What you see

- One row per machine: its state (a colour and a word), how old the last report is, the commit against upstream, how many
  files drifted and which checks fail. Problems come first.
- Click a row for the detail, the drifted files, the checks, the recent history and how to fix the problem.
- A machine with no report for **26 h** is shown as stale.
- A machine in a bad state for **24 h**, or stale, gets one task on the [[Task Board]], commented when the problem
  changes and completed when the machine reports `ok` again. A task you close yourself is not reopened for the same
  problem. Silence only counts once Busybits has been running (and awake) for 2 h, so a computer that was off does not
  blame the others.
- A machine with no report for **30 days** is removed.

## The quickest setup

On the computer that runs Busybits:

```sh
sh "$(npm root -g)/busybits/scripts/machine-health-report.sh" -s ok -d "hello"
```

The script needs only `sh` and `curl`. Its options and environment variables are listed at the top of the file. To run
your own checks, point `MH_HOOK` at a small shell file that sets them:

```sh
# ~/.config/machine-health.sh
MH_REPO="$HOME/dotfiles"
if [ -n "$(git -C "$MH_REPO" status --porcelain)" ]; then
  MH_STATE=drift
  MH_DRIFT_FILES=$(git -C "$MH_REPO" status --porcelain | cut -c4-)
fi
MH_CHECKS="disk|$([ "$(df -P "$HOME" | awk 'NR==2 { print $5+0 }')" -lt 90 ] && echo ok || echo fail)|home volume"
```

## Which machines can report

Reports are accepted from **the computer itself only**, so there is no token to manage and nothing is opened to the
network.

| Machine | How it reports |
| --- | --- |
| The one that runs your Busybits (or your central) | To `http://127.0.0.1:4747`, under the name `GET /api/machines/self` answers. |
| A paired satellite ([[Multiple Machines]]) | To its own Busybits, which forwards to the central over the paired TLS link. Only under its pairing name. |
| A machine without Busybits | Through an SSH tunnel to the central (not a satellite): `ssh -N -L 4747:127.0.0.1:4747 you@host`, then report to `127.0.0.1`. |

The phone and remote port never accept reports, and a request with proxy headers (`X-Forwarded-For`, Tailscale Serve, a
tunnel service) is refused.

A machine has **one name**. `GET /api/machines/self` answers `{ "machine", "host" }`: the name of the computer you are
talking to (on a satellite, its pairing name). A reporter on that computer must use it; the reference script does so when
`host` matches its own hostname, and uses the hostname otherwise. A satellite that reports under any other name, or under
the central's name, is refused with `machine_mismatch`. If two satellites were paired with the same name, the first to
report keeps it.

## The report contract

`POST /api/machines/report` with `Content-Type: application/json`. No authentication header. The body is at most
128 KiB and unknown keys are refused.

| Field | Required | Value |
| --- | --- | --- |
| `machine` | yes | Name, 1 to 64 characters. Reports with the same name (ignoring case) are the same machine. On a computer running Busybits, the one from `GET /api/machines/self`. |
| `os` | yes | 1 to 32 characters. |
| `source` | yes | Who reports, 1 to 32 characters (`custom`, `ai-configs`, ...). |
| `state` | yes | `ok`, `drift`, `pull-failed`, `apply-failed` or `deps-warn`. |
| `detail` | yes | Up to 2000 characters, may be empty. |
| `commit`, `upstreamCommit` | no | Hex hashes, 4 to 64 characters. |
| `ahead`, `behind` | no | Commit counts, 0 to 100000. Without them two different hashes only read as "differs". |
| `driftFiles` | no | Up to 100 strings of up to 300 characters. |
| `checks` | no | Up to 50 of `{ "name": up to 80, "ok": boolean, "detail"?: up to 500 }`. |
| `reportedAt` | no | ISO date of the reporter. The age shown always uses the server's clock. |

```json
{
  "machine": "laptop",
  "os": "linux",
  "source": "custom",
  "state": "drift",
  "detail": "2 local changes",
  "commit": "4beb300c",
  "upstreamCommit": "8a2eb9e3",
  "ahead": 0,
  "behind": 3,
  "driftFiles": [".zshrc", ".config/git/config"],
  "checks": [{ "name": "disk", "ok": false, "detail": "92% full" }],
  "reportedAt": "2026-01-15T12:00:00Z"
}
```

Answer: `200 {"ok": true, "receivedAt": 1768478400000}`.

| Status | Meaning |
| --- | --- |
| 400 | `{"error", "code": "invalid_report", "field"}`, or `{"error"}` for JSON that does not parse. |
| 403 | `code: "local_only"` (not sent from this computer), `code: "machine_mismatch"` (a satellite reporting under a name that is not its own), or a refused `Host` or `Origin`. |
| 413 | Body over the size limit. |
| 415 | `Content-Type` is not `application/json`. |
| 429 | `{"code": "rate_limited", "retryAfter"}` and a `Retry-After` header: more than 10 reports a minute for one machine. |
| 503 | A satellite could not reach its central. |

`GET /api/machines` answers `{ now, staleAfterMs, machines: [...] }`: the latest report of each machine with
`receivedAt`, `stale`, `badSince`, `card` and up to 20 history entries. It is readable where your tasks are: this
computer, or the remote port with a login that has a control feature.

## Scheduling

Report often enough to stay under 26 h; every hour is a good choice.

### systemd user timer

`~/.config/systemd/user/machine-health.service`:

```ini
[Unit]
Description=Report machine health to Busybits

[Service]
Type=oneshot
Environment=MH_HOOK=%h/.config/machine-health.sh
ExecStart=/bin/sh %h/.local/bin/machine-health-report.sh
```

`~/.config/systemd/user/machine-health.timer`:

```ini
[Unit]
Description=Report machine health every hour

[Timer]
OnBootSec=2min
OnUnitActiveSec=1h

[Install]
WantedBy=timers.target
```

Then `systemctl --user enable --now machine-health.timer`.

### launchd (macOS)

`~/Library/LaunchAgents/com.example.machine-health.plist` (launchd does not expand `~`, so use full paths):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key><string>com.example.machine-health</string>
  <key>ProgramArguments</key>
  <array>
    <string>/bin/sh</string>
    <string>/Users/you/.local/bin/machine-health-report.sh</string>
  </array>
  <key>EnvironmentVariables</key>
  <dict><key>MH_HOOK</key><string>/Users/you/.config/machine-health.sh</string></dict>
  <key>RunAtLoad</key><true/>
  <key>StartInterval</key><integer>3600</integer>
</dict>
</plist>
```

Then `launchctl load ~/Library/LaunchAgents/com.example.machine-health.plist`.

### cron

```
0 * * * * MH_HOOK=$HOME/.config/machine-health.sh sh $HOME/.local/bin/machine-health-report.sh >/dev/null
```

## Example integration: ai-configs

Sync scripts such as ai-sync (a script that pulls and applies a chezmoi repository) are one reporter
among others.

- With no extra setup, Busybits reads `~/.local/state/ai-sync/status` of its own computer (a line with state, ISO time and
  detail, tab separated) and reports it under this computer's name. `source-dirty` shows as `drift` and `init-failed` as `apply-failed`. No file, no
  report.
- To add drifted files, commits and checks, or to report from a satellite, have the sync script POST the contract above
  with `source: "ai-configs"` and the name from `GET /api/machines/self`. While such a report is fresh, the built-in one
  stays quiet; under any other name it shows as a second machine.
- A script that used to open its own task for a stuck sync should stop doing it. While a card titled
  `ai-configs sync stuck on <machine>: ...` is open, Busybits does not open a second one.
