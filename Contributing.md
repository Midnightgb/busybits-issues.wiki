# Contributing

Busybits is developed from a clone of the repository (the source is private; issues are public at
[busybits-issues](https://github.com/Midnightgb/busybits-issues/issues)).

## Development

The source repository is private for now; this section is for people with access to it. Bugs and ideas go to the
[issue tracker](https://github.com/Midnightgb/busybits-issues/issues).

```bash
git clone https://github.com/Midnightgb/busybits.git
cd busybits
npm ci
npm run dev        # server + Vite at http://localhost:4747 with hot reload
```

| Command | What it does |
| --- | --- |
| `npm run dev` / `npm run dev:client` / `npm run demo` | Server + Vite, Vite only (open with `?mock=1`), or dev with demo mode on |
| `npm run build` / `npm start` | Builds and runs the production version |
| `npm test` | Tests (Vitest) |
| `npm run typecheck` | Type checking for client, server and scripts |
| `npm run i18n:check` | Checks the translations |
| `npm run audit` | `npm audit` of production dependencies |
| `npm run mod:status` | Per account: marketplace, plugins and versions |
| `npm run wiki:publish` | Syncs `docs/wiki/` to the GitHub wiki (dry run by default; see below) |
| `npm run release` | Publishes the `package.json` version on GitHub (`-- --local` when Actions cannot run: checks here, then npm publish from this machine) |

**Git hooks** (Husky, dev-only): `commit-msg` runs commitlint (Conventional Commits), `pre-commit` runs typecheck, `i18n:check`
and `version:check`, `pre-push` runs the tests, the build and `pack:check`. Skip with `HUSKY=0` in an emergency; CI runs the
same checks.

**CSS names:** every UI module's styles land in one global stylesheet, so a module owns its `ui-<block>__<element>` class names.
`client/src/ui/css-collision.test.ts` (part of `npm test`) fails when two modules emit the same block or one module restyles
another's block; fix it by renaming the classes of the less central module (`ui-<family>-<name>`).

## Writing and editing the wiki

The wiki sources are Markdown files in `docs/wiki/`, reviewed like code in the same pull request as the feature they describe.
The GitHub wiki is a **synced copy**: never edit it on GitHub, because the next sync overwrites it.

- **File names are page names:** `Task-Board.md` is the page "Task Board". Link with `[[Task Board]]`, `[[the board|Task-Board]]`
  or `[x](Task-Board#anchor)`. Images go in `docs/wiki/images/` and are linked as `![alt](images/name.png)`.
- Write in **English**, readable for non-developers. Each feature page says what it is, how to turn it on, how to use it and
  its limits. Use real commands only: check them against `busybits --help` and the subcommand's help.
- Every page must be linked from `_Sidebar.md`. `server/test/wiki.test.ts` fails when a `[[link]]`, relative link, anchor or
  image does not resolve, when a page is missing from the sidebar, or when `README.md` links to a wiki page that does not
  exist.
- Keep screenshots small (about 960 px wide, quantized PNG) and use demo mode so no real project names appear.
- The README is only the overview and quick start: put detail in the wiki, and keep the README anchors the app links to
  (`#settings-for-an-npm-install`, `#one-office-for-all-your-machines-optional`).

### Publishing the wiki

```bash
npm run wiki:publish             # dry run: clones the wiki, syncs docs/wiki/, shows what would change, pushes nothing
npm run wiki:publish -- --push   # commits "docs: sync wiki from <sha>" and pushes (maintainers only)
```

It clones `https://github.com/Midnightgb/busybits-issues.wiki.git` into a temporary folder, copies `docs/wiki/` over it (removing
pages that no longer exist), runs the link check first (it refuses to publish a broken wiki) and, with `--push`, commits and
pushes to the wiki's default branch. GitHub only creates the wiki repository after the first page exists: create the first page
once by hand in the GitHub UI, then publish.

## Releasing

Every version has its own section in `CHANGELOG.md`. While working, note changes under **Unreleased**. To release:

1. `npm version minor --no-git-tag-version` (or `patch` for a bug-fix-only version): bumps and syncs the version files.
2. Replace Unreleased with the version and date (`## [0.3.0] - YYYY-MM-DD`), leave an empty Unreleased above it and update the
   links at the end. `npm test` fails if the version has no section.
3. Merge into `main`, wait for CI to pass on that commit, then `npm run release` (needs an authenticated `gh`;
   `-- --dry-run` only prints the notes, exactly as they would be sent, and their length; `-- --notes-only` republishes the
   public notes). A section of more than 60,000 characters goes out in short, every entry with its title and first sentence;
   if even that is more than the 125,000 characters GitHub takes, the command stops before the tag. It also stops while the section still holds
   `<!-- opening -->`, the place for its opening paragraph. It refuses to run until the `ci.yml`
   workflow succeeded for that exact commit. It creates the `vX.Y.Z` tag and release and the same notes in the public notes
   repository. Pushing the tag runs `.github/workflows/release.yml`, which publishes to npm (needs the `NPM_TOKEN` secret).

**When GitHub Actions cannot run** (billing, outage), release from your machine: `npm run release -- --local`. It does not read
the `ci.yml` result. Instead it first requires a clean `main` equal to `origin/main`, an authenticated `gh` and a working
`npm whoami` (otherwise it says to run `npm login` and stops), then runs what the `verificar` job runs (lockfile check,
typecheck, tests, build, i18n, version, protocol and pack checks, audit) on your current Node and on CI's Node 24 (fetched with
`npx` into npm's cache; nothing global changes), printing one pass or fail line per step. Any failure aborts before git,
GitHub or npm are touched. Only then does it tag, create the GitHub release and the public notes, and run `npm publish
--access public` from your machine. That tarball has **no provenance attestation** and the Windows CI job was **not run**
(the command says so). `release.yml` skips its own publish when the version is already on npm, so the tag push cannot publish
twice if Actions comes back. `-- --local --dry-run` runs the checks and prints the plan, changing nothing (it reports, and
exits 1, when a real run would refuse, for example from a branch other than `main`).

## Screenshots and timelapse (made-up data only)

`scripts/shot.mjs` takes screenshots with an isolated headless Chromium (Playwright):
`node scripts/shot.mjs 'http://localhost:4747/?mock=1&speed=3' /tmp/busybits.png --size 1400x900 --wait 4000`. For a timelapse
with made-up data run `npm run demo:timeline`. In the browser console, `habblaud.world.debug.setHour(21)` tests the night.

To measure CPU and frames with many agents, run `node scripts/profile-office.mjs` against a demo server
(`HABBLAUD_DEMO=1 HABBLAUD_DEMO_SESSIONS=230 HABBLAUD_DEMO_HOLD=1`, on a throwaway `HABBLAUD_DATA_DIR`; see [[Settings Reference]]).

## How it works (short)

Busybits follows each open session's files (for Claude Code: `sessions/<pid>.json` for presence and status, and the
transcripts for activity), turns them into an office model on a Node server (no runtime dependencies), and streams it over SSE
to a canvas in the browser. Characters, furniture and floors are pixel art generated by code. Code layout: `shared/` (protocol,
demo simulator), `server/` (HTTP + SSE, sources), `client/` (Vite: `src/art`, `src/world`, `src/ui`), `scripts/` (installers,
release) and `mod/` (the Claude Code mod and plugins). Server details: `server/README.md` in the source repository.

## License

MIT (the `LICENSE` file ships in the npm package). The images in `client/public/assets` were generated with AI for
this project and converted to pixel art by the scripts in `scripts/assets/`. The pixel-art emoji are from
[SerenityOS](https://github.com/SerenityOS/serenity) (BSD 2-Clause).
