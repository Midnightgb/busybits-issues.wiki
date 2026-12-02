# Guided install: Windows tray launcher, agent extensions and autostart

For an npm install on Windows (`npm i -g busybits`, no clone). Opt-in, per user, no administrator rights and no scheduled task.

## Messages and permissions for your Windows agents

An agent only receives messages and permission answers from the office when its extension is installed. On Windows,
`busybits setup` installs just that part (there is no service to install):

```powershell
busybits setup               # Claude Code plugins (messages, permissions, tasks), Codex hooks, Pi extension
busybits setup --no-codex    # skip an agent: --no-claude, --no-codex, --no-pi (--grok adds the Grok hook)
busybits setup --dry-run     # shows what it would do, writes nothing
busybits status              # which plugins and hooks are installed, and whether the tray is
```

It copies the plugins from the npm package to `%USERPROFILE%\.busybits\marketplace` (so an `npm i -g busybits` swap never moves
a path Claude Code or Codex registered) and registers them through the `claude` command, which must be on your PATH. Open new
Claude Code sessions afterwards (and approve the new Codex hooks in `/hooks`). After `npm i -g busybits`, run
`busybits setup` again to refresh them. `busybits uninstall` removes the extensions it installed (and the tray, below).
The service options (`--service`, `--linger`, `--port`) do not exist on Windows: the server runs through the tray or the
satellite install.

## Tray

```powershell
busybits setup --windows-tray              # tray + "Busybits" in the Start menu, and the agent extensions above
busybits setup --windows-tray --autostart  # the same, and the tray also opens when you sign in to Windows
busybits setup --windows-tray --dry-run    # shows what it would do
busybits setup --windows-tray --no-claude --no-codex --no-pi   # the tray alone
busybits uninstall                         # on Windows: closes the tray and removes what the installer wrote, extensions included
```

The tray menu has **Open office**, **Start server**, **Stop server**, **Restart server**, **Logs**, **Autostart on login** and
**Quit** (the server keeps running; use **Stop server** first to stop it). The server reads the same env file as always
(`%USERPROFILE%\.config\habblaud\env`, or `HABBLAUD_ENV_FILE`); the tray only reads `HABBLAUD_PORT` and `HABBLAUD_HOST`. A port other than 4747 set there is found on its own by the plugins, the hooks and the `busybits` commands (the server records it in `%USERPROFILE%\.habblaud\server.json`); `busybits status` shows which server answers on it. Nothing fails
silently: errors show as a balloon and as **Last error** at the top of the menu, and a click opens the log
(`server.log`, `tray.log` in `%LOCALAPPDATA%\Busybits\tray`). Re-run `busybits setup --windows-tray` after `npm i -g busybits`.

If `busybits uninstall` says a file is in use, the server is still running: stop it (tray menu) and run it again.

Other Windows options: use WSL with [[Guided Install Basic]], or the satellite install in [[Multiple Machines]]. `busybits update`
does not run natively on Windows: update with `npm i -g busybits` and run `busybits setup` again.
