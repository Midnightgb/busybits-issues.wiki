# Guided install: Windows tray launcher and autostart

For an npm install on Windows (no clone). Opt-in, per user, no administrator rights and no scheduled task.

```powershell
busybits setup --windows-tray              # tray + "Busybits" in the Start menu
busybits setup --windows-tray --autostart  # the same, and the tray also opens when you sign in to Windows
busybits setup --windows-tray --dry-run    # shows what it would do
busybits uninstall                         # on Windows: closes the tray and removes what the installer wrote
```

The tray menu has **Open office**, **Start server**, **Stop server**, **Restart server**, **Logs**, **Autostart on login** and
**Quit** (the server keeps running; use **Stop server** first to stop it). The server reads the same env file as always
(`%USERPROFILE%\.config\habblaud\env`, or `HABBLAUD_ENV_FILE`); the tray only reads `HABBLAUD_PORT` and `HABBLAUD_HOST`. Nothing fails
silently: errors show as a balloon and as **Last error** at the top of the menu, and a click opens the log
(`server.log`, `tray.log` in `%LOCALAPPDATA%\Busybits\tray`). Re-run `busybits setup --windows-tray` after `npm i -g busybits`.

If `busybits uninstall` says a file is in use, the server is still running: stop it (tray menu) and run it again.

Other Windows options: use WSL with [[Guided Install Basic]], or the satellite install in [[Multiple Machines]]. `busybits setup`
(without `--windows-tray`) and `busybits update` do not run natively on Windows.
