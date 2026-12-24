# Pull requests

A window in the office with **your** open pull requests on GitHub: the ones you wrote, the ones waiting for your review
and the ones assigned to you, plus the ones merged or closed in the last 30 days. Open a PR and read it in full without
leaving Busybits: summary, checks, comments, timeline and code.

It is read-only. Busybits reads with the `gh` command line tool that is already signed in on your computer, **stores no
GitHub token** and writes nothing to GitHub.

## Turn it on

1. Install the [GitHub CLI](https://cli.github.com/) (`gh`) and sign in once: `gh auth login`.
2. Click the pull requests button in the top bar, or pick **Pull requests** in the command palette (`Ctrl/Cmd+K`).

Nothing else to configure. If `gh` is missing or not signed in, the list says so instead of staying empty. Busybits looks
for `gh` the same way it looks for `claude` (the service PATH, your login shell, the usual folders; `gh.exe` on Windows);
`HABBLAUD_GH_BIN` points at another one. Only github.com is supported.

## The list

Three groups, in this order, and a PR sits in the first one that applies:

| Group | What is in it |
| --- | --- |
| **Review requested** | Open PRs where your review was requested |
| **Yours** | Open PRs you wrote |
| **Assigned** | Open PRs assigned to you |

Each row shows the number and title, the author, the repository, **status chips**, the size (`+added −removed`), a stack
mark, labels and how long ago it was updated. The chips always carry text (colour is never the only clue) and a hover
tip with the longer explanation:

| Chip | Values |
| --- | --- |
| State | **Open**, **Draft**, **Merged**, **Closed** |
| CI | passed, failed, running (none: no chip) |
| Review | approved, changes requested, review needed (open PRs only) |
| Conflicts | **With conflicts** when GitHub cannot merge the branch (open PRs only) |

A **stack** mark such as `2/3` means the PR is based on the branch of another PR in the list.

Above the list: a search box (title, repository, number, author, branch), the **list** (**Open**, **Merged (30 days)**,
**Closed (30 days)**), the order (recently updated, **needs attention**, recently created, largest first, by
repository), filters by repository, GitHub account, CI, review, conflicts and drafts, and **Refresh**. *Needs
attention* puts failing CI, requested changes and conflicts first and finished PRs last.

Merged and closed PRs are read only when you pick that list (the same three relations over the last 30 days; for the
review relation that is "reviewed by me", because a review request disappears once the PR is finished), kept for 5
minutes and never polled in the background.

## A pull request in full

Clicking a row opens the PR as a tab on the right; several PRs stay open as tabs. The header has the `owner/repo#number`
link to GitHub, the state, `base ← head` branches, the number of files and `+/−`, and a `gh pr checkout` command to copy.

The header also shows the state and merge chips: **no conflicts**, **ready to merge**, **behind the base**, **blocked**,
**with conflicts**, optional checks failing, and **auto-merge** when it is switched on.

- **Summary:** reviewers and what each one decided, labels and the description.
- **Checks:** a count (failing, running, passed, skipped), then the checks grouped by workflow (or by app), the groups
  with failures first and the failing checks first inside each one, with how long each ran and a link to its run page
  (https only).
- **Comments:** the review threads on the code, by file and line, open ones first and resolved ones folded
  ("outdated" when the code moved), then the conversation with a **Changes requested** badge on a review that asked for
  them. Read-only: answer on GitHub.
- **Timeline:** commits, reviews, comments and force pushes, oldest first.
- **Code:** the changed files in a tree with a filter and the diff of each one, unified or split, with line numbers,
  changed words marked and syntax colours (see [[Reviewing Changes]]). A very long file or diff is cut with a visible
  banner and a link to open the rest on GitHub.

Descriptions and comments are shown as sanitized markdown: text, code, lists and http(s) links only. Raw HTML in a
description (a `<script>`, an `<img>`) is shown as text and never runs. A diff is plain text. Images inside a
description or comment are not loaded.

A person is shown as a round badge with their GitHub picture (list rows, reviewers, comments and reviews, in Summary
and Timeline). If the picture is not there (you are offline, the account is a bot, GitHub has no picture) the badge shows
the two-letter initials instead, as before.

## Two machines, two GitHub accounts

With [[Multiple Machines]], each machine reads with **its own** `gh`. If your laptop is signed in with a personal account
and another machine with a work account, the central shows both together:

- a PR both accounts see is **one row**, tagged with both accounts;
- the **account** filter narrows the list to one of them (it appears when there is more than one account);
- a machine that is offline, has no `gh` or is not signed in is named at the top of the list, with the reason;
- a PR only another machine can see is read on that machine when you open it.

The satellites answer over the same authenticated channel the central already uses to read their sessions; nothing new
is exposed and nothing is pushed.

## Freshness and GitHub's limits

- The list is read again when it is older than 3 minutes, while the window is open. With the window closed, Busybits asks
  GitHub nothing.
- **Refresh** reads now (at most once every 15 seconds).
- A PR's detail is kept for a minute.
- If GitHub answers with a rate limit (HTTP 403 or 429), Busybits stops asking for 2 minutes, then 4, 8 and so on up to 30,
  and the list says when it will try again.

## Privacy

- Only you: the list is served to this computer, or to a phone signed in through [[Phone and Remote Access]] with at least
  one control permission. Any other request is refused.
- Pull requests are never part of what a building or a teammate sees, and nothing about them is saved to disk.
- **Pictures:** the window never loads an image from GitHub directly (the page may only load images from Busybits
  itself). Instead, **this computer** fetches each person's public picture from `avatars.githubusercontent.com` (no
  token, no cookies; only the GitHub username and a small size leave your machine) and keeps a copy in the `pr-avatars`
  folder of the data folder (owner-only; at most 500 pictures or 20 MB; each is asked again after 24 hours). Demo mode
  never asks GitHub. To stop it, delete the folder; the badges then show initials once offline.
- Busybits never reads, stores, logs or relays your GitHub token: `gh` keeps it.

## Not yet

- Commenting, approving, requesting changes, re-running checks and merging from Busybits. Those publish as you, so for
  now use **Open on GitHub**. There is no write route at all.
- The last lines of a failing job's log, review comments drawn under their line inside the diff, a link from a pull
  request to the local worktree that has its branch, and more than 100 files in the file counts (the diff itself is
  complete).
