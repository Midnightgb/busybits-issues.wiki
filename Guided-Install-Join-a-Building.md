# Guided install: join a shared building

Links your Busybits to a building server so teammates can see that your agents are working, without seeing what on.

## Before you start

- The building's **server address** (an `https` URL), from whoever runs the building.
- A **link code**: sign in on the building server's web page and generate one. **Do not paste it into the chat.**
- Run this on the machine that is your **central** (never a satellite) with Busybits running.

## The prompt

Replace `<BUILDING URL>` with the server address.

```text
Join a shared Busybits building at <BUILDING URL>. Follow these rules strictly:

RULES
- Use only the commands below. Do not invent flags.
- NEVER ask me to paste the link code into this chat, and never print it, log it, put it in a command argument, or write it to a
  file. I will type it myself in my own terminal. Never print ~/.habblaud/buildings/links.json.
- Ask me before restarting anything. Linking needs no restart.
- If a command fails, show me the one error line and stop.

STEPS
1. Confirm Busybits runs and this is the central: `curl -s http://127.0.0.1:4747/api/health` returns "ok":true. If this machine
   is a satellite of another office (HABBLAUD_CENTRAL_URL is set), stop: only the central links to a building.
2. Check the address starts with https:// (a loopback address is the only exception). If not, stop and tell me.
3. Tell me to generate a link code on the building server's web page, then to run this in MY OWN terminal (in Claude Code, with
   a leading "!"), pasting the code when it asks:
       busybits building add <BUILDING URL>
   Say it reads the code from standard input so it stays out of the shell history. Wait until I say it finished. Do not run it
   yourself.
4. Verify and report what you saw: `busybits building list` shows the new link with its address, account and a state. The state
   should be `up`. If it says `down`, the server is unreachable (Busybits retries with growing waits); `revoked` means I must
   `busybits building remove <id>` and link again with a new code; `update` means I must run `busybits update` and restart.
5. Explain privacy in plain words, then tell me what to do in the app:
   - Everything is hidden by default: teammates see generic room names like "Private project 3" and agent states, never paths,
     chat, terminals, repository names or accounts.
   - To show a room in full, right-click it (or use its gear) and switch "Visible to the organization" on. This is per room and
     applies to every building I belong to.
   - The "Buildings" button opens the floors of other members and lets me send short requests; a request never reaches an
     agent until its owner forwards it.
   - I can try everything first without a server with Settings > Demo mode.
   - The coin economy: if this building's account keeps the wallet, Busybits moves this computer's coins, achievements and items into the
     account one time, and from then on the same coins show on every machine I link. The goals the agents collect for become pools on the
     building (when it runs pools), a "Buy now" button appears next to them, a chip-in with the account is final (no refund), and the casino
     plays on the building when it runs one. Nothing is moved or bought by this prompt. To keep the wallet on this computer only, I put
     HABBLAUD_ECONOMY_BACKEND=local in the env file myself (never print the env file).
   - To see what I have: the coin button opens Economy; the Rooms tab shows "In the building: ..." and Buy now when pools are on.
6. Summarize and tell me how to leave: `busybits building remove <id>`.
```

## Notes

Teammates only see what you switch on, room by room ([[Buildings and Teammates]]). More on what is shared:
[[Security and Privacy]]. How the building account changes your coins, pools and the casino: [[How the Economy Works]].
