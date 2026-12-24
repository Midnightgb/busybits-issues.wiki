# Reviewing changes

Busybits has one diff viewer. It shows up in two places: the **Changes** tab of an agent's terminal (what the agent has
changed in its folder, against `HEAD`) and the **Code** tab of a pull request (see [[Pull Requests]]). Both read the diff
as plain text, never run anything from it and never write to your repository or to GitHub.

## What you see

- **A file tree** on the left, with folders, a status letter per file (`A` added, `M` modified, `D` deleted, `R` renamed),
  the `+added -removed` counts and a filter box. Type in the filter to narrow the tree; click a file to jump to it.
- **Unified or split.** Unified is one column; split puts the old file on the left and the new one on the right, with
  changed lines side by side. Your choice is remembered in this browser. With no choice yet, a window at least 1100 px wide
  starts in split and a narrower one in unified.
- **Line numbers** on both sides, a `+` or `-` mark in front of each changed line (so colour is never the only clue), and
  the words that changed highlighted inside a changed line.
- **Syntax colours** for TypeScript, JavaScript, JSON, CSS, Markdown, Python, shell, YAML, Go and Rust. The colouring is done
  locally by a small scanner, with no network and nothing loaded from outside; an unknown file type or a very long line is
  simply shown plain.
- **Folded unchanged lines.** A long stretch of unchanged lines inside a change becomes a **Show N unchanged lines** row;
  click it to open the stretch.
- **A pinned file header** that keeps the name of the file you are reading at the top while you scroll.

Lockfiles (`package-lock.json`, `pnpm-lock.yaml`...), minified files, snapshots and build output start folded because they
are rarely worth reading. Click the file header to open one.

## Keyboard

Click inside the diff (or tab to it) and use:

| Key | What it does |
| --- | --- |
| `j` / `k` | Next / previous change (hunk) |
| `n` / `p` | Next / previous file |
| `u` / `s` | Unified / split |
| `/` | Focus the file filter (`Esc` clears it, then returns to the diff) |

Keys typed in the filter box are just text.

## On a phone

Under 600 px wide the tree becomes a drawer: press **Files (N)** to open it, pick a file and it closes. The diff is always
unified, the gutter shows one line number, rows you tap are 44 px tall and text is never under 13 px.

## Big diffs

Only the rows on screen are drawn, so a 20,000-line file scrolls as lightly as a short one. The server sends up to **20,000
lines per file** (and about 8 MB per agent diff). Past a limit the viewer says so in a **Diff cut** banner on the file (and a
notice at the top when whole files are missing) instead of silently dropping lines. For a pull request the banner has an
**Open on GitHub** link to the rest.

## Worktrees

The Changes tab has a switch: **Agent folder** (the default) and **Worktrees**.

- **Agent folder** shows the changes in the folder the agent really works in. If a session enters a git worktree (for
  example with EnterWorktree, or an Agent Hub job started in one), the tab follows it and shows that worktree's changes,
  not the main checkout's.
- **When that folder is not a git repository** (for example a folder that holds many repositories), the tab looks for the
  repository the agent works in: first the files it (and its subagents) edited recently, newest first; with none, the
  direct subfolders that have uncommitted changes (up to 50 repositories are checked, symlinks are not followed). Only a
  repository that is entirely inside that folder is shown, its git directory included: an edit elsewhere, or a `.git`
  pointing outside, is ignored. Changes inside submodules are not shown in any diff or count. With one
  repository its diff opens with a note naming it; with several, a list with the number of changed files lets you pick. With
  none, the tab says no repository with changes was found. Paths stay on this computer: the page only gets the names. A
  remote office shows the first repository only, without the list.
- **Worktrees** lists every worktree of the agent's repository (what `git worktree list` prints): the branch (or
  `detached at <commit>`), `↑N` commits ahead and `↓N` behind its upstream, `✎N` files with uncommitted changes, the agents
  working there, and a **locked** or **folder gone** mark when git says so. The row of the agent you opened is tagged
  **this agent**. Click a row to see that worktree's uncommitted changes (against its `HEAD`) in the same viewer.

It is read-only and only for you on this computer: a phone with remote access does not see worktrees, and nothing is
relayed between machines. The server never reads a folder you type: it only opens one that `git worktree list` itself
reports for that repository and that really belongs to it (a symlink to another repo is refused). Reading the status of
many worktrees is limited to four at a time with a 5 second deadline each; a worktree that times out shows no counts.

## Good to know

- The Changes tab shows the folder's changes against `HEAD`, including new (untracked) files. If another live agent works
  in the same folder, a note says its changes are mixed in.
- A diff is untrusted text: markup in it (`<script>`, `<img onerror=...>`) is shown as text and never runs.
- Expanding context beyond the lines git sends, per-commit views and diffing against a base branch are not part of this viewer yet. Creating or removing worktrees is not either: the view only reads.
