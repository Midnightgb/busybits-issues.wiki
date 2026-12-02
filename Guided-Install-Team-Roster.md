# Guided install: set up a team roster

Gives your agents fixed names and roles instead of generated ones, by writing `team.json` in the Busybits data folder. (You can
also do this from the app: **Pin to the team** in an agent's details card, or Settings › Agents and sources › Team.) The
prompt interviews you, writes and validates the file, and checks it in the office.

## The prompt

```text
Set up a Busybits team roster for me. Follow these rules strictly:

RULES
- Never invent names, roles, folders or titles: use only what I tell you.
- Never print secrets and never open any file other than ~/.habblaud/team.json (and its backup).
- Before overwriting an existing ~/.habblaud/team.json, show me its current members and ask for my yes; back it up first
  (`cp ~/.habblaud/team.json ~/.habblaud/team.json.bak-$(date +%Y%m%d%H%M%S)`).
- Do not restart anything: Busybits re-reads the file within about 2 seconds of saving.
- If a command fails, show me the one error line and stop.

FORMAT (from the Busybits docs)
{"members": [ {"name": "Renato", "role": "Tech lead", "folder": "/work/shop"},
              {"name": "Tati", "role": "Product owner", "title": "Roadmap planning"},
              {"name": "Gus", "role": "Reviewer", "agent": "code-reviewer"} ]}
- Each member needs a unique "name" and at least one matching key: "folder" (an ABSOLUTE folder; matches main sessions in or
  inside it), "title" (the session title, ignoring case) or "agent" (a subagent type such as Explore or code-reviewer; an
  entry with "agent" matches only subagents). Every key given must match. "role" is optional, at most 32 characters.
- Optional look: "look" ("f" or "m"), "seed" (a 32-bit integer), "parts".
- Invalid entries are ignored by Busybits (one line in the server log); a file that is not {"members": [...]} is ignored whole.

STEPS
1. Ask me, one question at a time, for each team member: name, role, and how to match it (folder, session title or subagent
   type). Stop asking when I say that is all. Check names are unique and folders are absolute; if not, ask me to fix them.
2. Show me the final JSON and ask "Write this to ~/.habblaud/team.json?" Wait for my yes.
3. Make sure the folder exists (`mkdir -p ~/.habblaud`), back up any existing file as described above, then write the file.
4. Validate it: `node -e 'const j=JSON.parse(require("fs").readFileSync(process.env.HOME+"/.habblaud/team.json","utf8")); if(!Array.isArray(j.members)) throw new Error("no members array"); console.log(j.members.length+" members, "+new Set(j.members.map(m=>m.name)).size+" unique names")'`
   and report the output. If it throws, fix the file or restore the backup.
5. Verify in the office: tell me to wait a few seconds, open http://localhost:4747 and start (or look at) a session that
   matches one entry; the character should carry the declared name, and the role shows in the sidebar badge and the details
   card. Explain that a character I pick in the editor beats the roster, that "Back to random" gives the declared name back,
   and that an entry is held by one agent at a time.
6. Summarize: where the file is, how many members, how to edit it later (edit the file; it is re-read within about 2 seconds),
   and how to undo (delete the file, or restore the backup).
```

## Notes

The roster lives only in the data folder; there is no per-project file. Matching rules, precedence and validation:
[[Floor Editor and My Office]].
