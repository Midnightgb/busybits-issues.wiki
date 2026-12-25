# Guided install: open the office on my phone

Two options. The agent explains both and asks you to choose; the **phone login with HTTPS** is the recommended one.

| Option | Good for | Cost |
| --- | --- | --- |
| Same Wi-Fi, no login | A quick look at home | Anyone on the network sees the office; the terminal, answering and messages turn off |
| Phone login with HTTPS | Approving requests from the phone | Needs a clone of the repository for one setup step |

## The prompt

```text
Help me open Busybits on my phone. Follow these rules strictly:

RULES
- Use only the commands below. Do not invent flags.
- Never print or paste secrets (passwords, hashes, tokens, or the contents of ~/.config/habblaud/env). I type any password
  myself in my own terminal; never ask me to type one into this chat.
- Ask me before changing any service, before editing ~/.config/habblaud/env, and before anything that opens a network port.
  Wait for my yes each time.
- If a command fails, show me the one error line and stop.

STEPS
1. Confirm Busybits runs: `curl -s http://127.0.0.1:4747/api/health` returns "ok":true. If not, stop.
2. Explain the two options in plain words and ask me to choose ONE:
   A) Same Wi-Fi, no login: sets HABBLAUD_HOST=0.0.0.0. Say clearly that any device on the network can then see the agents'
      activity (commands, files, session titles), and that the terminal, answering permissions, messages and New agent stay
      OFF while the port is exposed. Recommend it only on a trusted home network.
   B) Phone login with HTTPS (recommended): a second port with username, password and HTTPS; the main port stays local.
3. If I chose A:
   - Ask me to confirm once more ("This opens Busybits to everyone on your network. Continue?"). Wait for yes.
   - Replace any existing line, never duplicate:
       mkdir -p ~/.config/habblaud && touch ~/.config/habblaud/env
       sed -i '/^HABBLAUD_HOST=/d' ~/.config/habblaud/env && echo 'HABBLAUD_HOST=0.0.0.0' >> ~/.config/habblaud/env
     (macOS: `sed -i ''`.) Ask before restarting, then `systemctl --user restart busybits` (macOS:
     `launchctl kickstart -k gui/$UID/com.busybits.server`).
   - Find the computer's address: `hostname -I` on Linux, `ipconfig getifaddr en0` on macOS. Tell me to open
     http://<that address>:4747 on the phone, on the same Wi-Fi.
   - Verify: `ss -ltn | grep ':4747'` shows it listening on 0.0.0.0, and `curl -s http://127.0.0.1:4747/api/health` still works.
   - Tell me how to undo it: `sed -i '/^HABBLAUD_HOST=/d' ~/.config/habblaud/env` and restart.
4. If I chose B:
   - The setup script is not in the npm package: ask me for the path of a clone of the Busybits repository. If I have none,
     stop and tell me to clone it first.
   - Tell me to run this in MY OWN terminal inside the clone (in Claude Code, with a leading "!"), because it asks me to choose
     a password: `npm run remote:setup`. Optional flags: `--user <name>`, `--name <name>` (the address becomes <name>.local),
     `--no-service`. Do not run it yourself and do not ask for the password.
   - After I say it finished, ask before restarting, then `systemctl --user restart busybits` (macOS:
     `launchctl kickstart -k gui/$UID/com.busybits.server`).
   - Verify: `ss -ltn | grep -E ':(4748|443)[[:space:]]'` shows the remote port listening, and the main port still answers
     `curl -s http://127.0.0.1:4747/api/health`.
   - Tell me to open https://<name>.local on the phone (add :4748 if port 443 was taken), accept the warning, tap "Install the
     Busybits certificate", trust it and compare the fingerprint the setup printed. Say that by default the phone can only
     approve and deny permission requests; more is allowed only with HABBLAUD_REMOTE_ALLOW (permissions, messages, terminal,
     spawn, demo, wallet), which I should add myself only if I want it. `wallet` lets the phone spend my coins (casino,
     purchases, chip-ins) and is off unless I list it, which I should add myself only if I want it.
5. Summarize what changed, what is now exposed, and how to turn it off (A: delete the HABBLAUD_HOST line and restart;
   B: `npm run remote:setup -- --off` in the clone, then restart).
```

## Notes

Away from home, use Tailscale with option B; see [[Phone and Remote Access]].
