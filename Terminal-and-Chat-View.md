# Terminal and chat view

Click an agent and use **Open terminal** (or press `T`) to read its session the way the tool shows it: prompts, replies, each
tool call with its command or diff, and the result, updated live. It works for main agents and subagents; in demo mode the
conversation is made up.

![The chat view: your prompts as bubbles on the right, the agent's answers on the left, and a card above the message box for what the agent is waiting on](images/chat-view.png)

## Turn it on

It is on by default, **only when Busybits is reachable only from your own computer** and you open it through
`http://localhost:4747` or `http://127.0.0.1:4747`. Opening the port to the network (`HABBLAUD_HOST=0.0.0.0`) turns the
terminal off, with no way to turn it back on over that port. `HABBLAUD_TERMINAL=0` turns it off for good. Why: [[Security and Privacy]].

## Chat or terminal

The terminal window has a **Chat | Terminal** switch. In **Chat** your prompts are bubbles on the right and the agent's
answers bubbles on the left; each run of tool calls and thinking between two messages folds into one chip ("Used 5 tools ·
Read, Grep, Bash"), and what the agent is waiting on shows as a card above the message box (a permission request, a
question, or Claude Desktop's next-step buttons). The choice is remembered per device; a phone opens Chat, a computer keeps
Terminal. Images pasted in a prompt or returned by a tool show as thumbnails in both views (tap to enlarge).

## Reading

- **Search:** `Ctrl+F` (`Cmd+F`) or the magnifier searches the conversation ignoring case and accents; the counter shows
  "3/17", `Enter` and `Shift+Enter` jump, collapsed blocks open where the term is.
- **Filter:** **All**, **Prompts only** (your prompts and the final replies) or **No tools**.
- **Copy:** hover over (or focus) a prompt, reply, command or result to copy it.
- **Session history:** the clock in the top bar lists the last 7 days across all accounts (up to 150), searchable. An ended
  session opens read-only.

## Writing to an agent

With the messages plugin installed (`busybits setup`), each main agent gets a **Send message** box (and the bottom of the
terminal becomes a text box). `Enter` sends, `Shift+Enter` adds a line. The text goes into the session **as if you had typed
it**; if the agent is busy it goes in when its turn ends. The box shows **queued**, **delivered** or **not delivered**, with
the reason. Subagents do not receive messages.

- **Slash commands:** a message starting with `/command args` runs that command in the session (`/compact focus on the
  tests`, `/review`). Typing `/` opens an explorer of every command and skill of the session. A `/...` that is not a command
  of that session (`/etc/hosts`, a typo) is not delivered and says why. Commands that open an interactive menu need
  arguments or the terminal.
- **Images and documents:** `Ctrl+V` pastes a screenshot or copied file, you can drag files onto the box, and the attach
  button opens the picker. Up to 8 attachments per message: images up to 15 MB (PNG, JPEG, GIF, WebP) and documents up to
  25 MB from a fixed list (PDF, TXT, MD, CSV, JSON, XML, YAML, LOG, SQL, DOCX, XLSX, PPTX, ODT, ZIP). The **content** is checked,
  not the name: a `.pdf` that is a program is refused. The agent receives your text plus the saved paths. Not available in
  Docker.
- **Dictation:** needs `whisper-cli` and `ffmpeg` and a multilingual model in `~/.local/share/whisper/`; without them the
  Dictate button does not show. The voice never leaves your computer.

## Answering from the office

With the permissions plugin, when an agent asks for permission (run a command, edit a file, open a page) the character
raises a hand, a notice with **Reply** pops up, and the details show the command or diff with **Approve**, **Approve and
don't ask again** (the same rule the terminal would offer), **Deny** (optionally with a reason, and interrupting) or **Answer
in terminal**. The terminal dialog stays too: whichever answer comes first wins. **Approve** stays off until the
request has been in view for a moment and, for a long command, until you have opened it to its end; a held key and the
second click of a double click do nothing. **Deny** and **Answer in terminal** also work while the details load or fail. A
request too long to show can only be approved in the terminal; a very long file says how much of it is not shown. When
anything is hidden because it looks like a secret, **Approve** stays off: read the request and answer in the terminal. This
protects you from your own finger, not from other programs on the same computer. The **need you** counter and `P` take you to
each request. **Agent questions** work the same way (pick options, or write your own under **Other**).

The hook only diverts a request when some Busybits page is open on this computer; with Busybits stopped it exits at once and
the terminal carries on. With no answer within 5 minutes (up to 24 hours with `HABBLAUD_PERMISSION_TIMEOUT=86400`) the request
goes back to the terminal only. Codex requests wait 25 seconds by default (see [[Agents and Sources]]).

## Interactive terminal and New agent

On by default on the local office (not in Docker, and not on a paired satellite unless `HABBLAUD_PTY=1`):

- **Session opened here:** the real Claude Code; type, answer, `Esc` interrupts.
- **Session opened in another terminal:** **Take over here** ends it there and continues the **same conversation** here
  (`claude --resume`, same folder and account). The character keeps its name.
- **Background session** (`claude --bg`, what New agent uses): **Open here** attaches with `claude attach`; closing the window
  only detaches. **End** stops it.
- **New session** (in the room's drawer) opens a new Claude Code in the project folder.
- Taking over and ending ask for a second click. The window can be dragged and resized; double-click the bar to reset it.
- On a phone-sized screen a bar of soft keys (Esc, Tab, a sticky Ctrl, arrows) appears.

## Find a closed session and resume it

Closed sessions do not stay in the office, but Busybits keeps its own **history** of the sessions it has seen (Claude Code and
Codex), so you can bring one back. Open the command palette (`Ctrl+K`), type part of a title, a character name, the room or
folder, or the first thing you asked: matching sessions show under **History**, below the agents that are open right now (an open
session just selects its agent). Pick one to see its card (machine, account, room and folder, tool, first and last activity, last
status, first request) and press **Resume**: the session starts again in the interactive terminal window, in its **original folder
and account**, with `claude --resume <id>` or `codex resume <id>`, and its agent shows up in the office as usual. On another
machine it starts there (that machine's terminal must be on). If the folder is gone, the account was removed, the CLI is missing
or the conversation is no longer on disk, the card says why instead.

- The history is a private file on each machine (`session-history.json` in the Busybits data folder): up to 2000 sessions or 180
  days, rebuilt from the conversations on disk, and kept across restarts. It never goes to the building server or teammates, and
  only you, on this computer, can search or resume (not through phone access).
- Other tools (Grok, Cursor, OpenCode, Agent Hub, Gentle Shell, Antigravity) are not in the history: their CLIs cannot resume by id.

**New agent** (the **+** button or `N`) starts a session with the request you wrote, in a folder you choose, with the tool
you pick (Claude Code, Gentle Shell, Codex or Antigravity) and where to open it: in the background (Claude Code only), in a
new terminal window (needs a graphical terminal; hidden otherwise), or in a herdr tab or split. With paired machines a
**Machine** selector starts it on another one ([[Multiple Machines]]). You can attach files and dictate the request.

## Limits

- The interactive terminal needs `node-pty` and `claude` on the PATH (`HABBLAUD_CLAUDE_BIN` for another one). At start-up
  Busybits opens a test terminal; if it fails, the terminal stays off with a one-line reason and **New agent** keeps working.
- **Restarting Busybits ends the sessions it opened.**
- Read-only tools (Grok, Cursor, OpenCode, Agent Hub) can be read but not written to ([[Agents and Sources]]).
- Any program on this machine that can reach `http://localhost:4747` has the same power as the page: on shared computers, set
  `HABBLAUD_PTY=0` and `HABBLAUD_MENSAGENS=0` in the env file ([[Settings Reference]]); from a clone you can also install the mod
  without the plugins that act (`npm run mod:install -- --sem-permissoes --sem-mensagens`). See [[Security and Privacy]].
