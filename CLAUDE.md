# herdr-routines

A [Herdr](https://herdr.dev) plugin that runs coding agents on a schedule,
each run in its own tab. What it does and how users install it:
[README.md](README.md). Why it is built this way:
[docs/decisions.md](docs/decisions.md).

## Stack

- Rust (edition 2021), one binary built by `scripts/build.sh` into the plugin
  root, where `herdr-plugin.toml` starts it.
- `ratatui` for the list, `chrono` for local time, `serde`, `serde_json` and
  `toml` for the files.
- Everything goes through the `herdr` command line (`HERDR_BIN_PATH`); the
  plugin never starts an agent itself and never reads a login or token.
- Needs Herdr 0.9.0 or newer (`min_herdr_version` in `herdr-plugin.toml`).

## Layout

- `main.rs`: the commands, the JSON they print and the list's screen.
- `scheduler.rs`: the background loop, when a routine is due, the queue for
  a free place (`max_parallel`), the pid file.
- `runner.rs`: starting a run and following it (states, closing finished
  tabs), the check command, results and memory, and what follows a run's
  end (`ended`: telling the owner, runs in a row that went wrong, the
  command after a run).
- `herdr.rs`: the Herdr calls. `routine.rs`: routines and settings.
  `agent.rs`: permission modes, models and effort per agent and their
  flags. `models.rs`: model lists the agents print. `store.rs`: run
  records. `schedule.rs`: cron, `@once`, `@every` and `@start`; `cron.rs`:
  cron itself, with `L`, `LW`, `mon#1` and `friL`. `shell.rs`: commands in the login shell with a time limit.
  `autostart.rs`: Herdr at login. `paths.rs`: where files go, and reading
  and writing them safely.
  `approval.rs`: the owner's approval of routines changed outside the
  list. `alert.rs`: notifications and the popup pane about a run.
  `crontab.rs`: the user's crontab, managed cron jobs and their wrapper.
  `awake.rs`: keeping the computer awake. `accounts.rs`: the Multiaccount
  plugin's accounts. `diff.rs`: what changed between two texts, for the
  marks in the approval view.
- `app.rs`: the list's state, keys and mouse. `ui.rs`: drawing, in the look
  of the Git Panel and Multiaccount plugins (keep them alike).
  `theme.rs`: colours, icons and the look of keys in a text. `form.rs`:
  the edit form. `editor.rs`: the prompt editor. `clipboard.rs`: the
  system clipboard for it. `pane.rs`: the `open` action.

## Conventions

- Code, comments and docs are in English. Texts in the list are English too.
- Notable technical decisions go into `docs/decisions.md` (decision, why,
  date).
- The repository is public: no personal data, no secrets, no private setup.
  Examples and tests use made-up routines and folders.
- Deleting a routine, running one by hand and closing the list ask for `y`
  first. Switching a routine on or off does not, since the same key undoes it.
- Files that other processes read are written through `paths::write_atomic`
  (owner-only, never through a link). New folders use
  `paths::create_private_dir`.
- A routine runs only when `Routine::can_run` holds: no problem and
  approved (`approval.rs`). Anything the list saves for the owner goes
  through `Routine::save_approved` or `approval::approve_file`; plain
  `Routine::save` leaves the routine waiting for approval.
- What runs or decides without the owner looking (the cron wrapper,
  alerts, pruning the history, the time limit of a run that is going) uses
  the routine as approved (`Approvals::routine`), never the files on disk.
  While a change waits, the end of a run in a tab leaves out what the
  routine's settings add: memory, a retry, the command after a run and
  switching off after failures. The cron wrapper keeps to the approved
  settings, but never switches off a routine with a waiting change.
- A change something else made to a routine's files is approved only with
  `a` in the list. What the owner does themselves approves too: saving a
  new routine in the form, copying an approved one, taking over crontab
  jobs, and a managed job's line in the crontab, edited by hand or left
  without its routine (`crontab::pull`; see "Managed cron jobs stay real
  crontab lines"). The form and the editor keep an approval only for what
  they opened (`App::opened_approved`).
- The crontab changes only through `crontab::change` (lock, fresh read,
  bytes kept), and `crontab::write_job` writes nothing for a routine that
  waits for approval.
- Files a routine or a run can put something else in place of (routine
  files, memory, output) are read with `paths::read_limited` or
  `read_tail_lossy`: plain files, a size limit, no failing on bytes that
  are not UTF-8.
- Commands that come from a routine or the crontab, and the `herdr` and
  `crontab` tools, are started through `shell.rs` (own process group,
  time limit); `herdr` only through `herdr.rs`. Two do not: a shell
  routine's command is typed into its tab, where `runner::watch` looks at
  the time limit (and ends it only with `stop_at_limit`), and a cron job without an approved routine runs as cron
  would, with no limit (`crontab::wrapper_main`). Text that came back from
  a run goes into a prompt through `runner::as_data`.
- A tab with Claude that the list opens (`open_claude_tab`: "Describe it
  to Claude", chat about a run) gets a brief that names files by path.
  Nothing a run wrote is part of the brief, and a session that reads a
  run's output starts in permission mode `manual`.
- A key the list names is bold and in the accent colour (`key_style`),
  and nothing else in a text has that look. Inside a sentence, write the
  key between backticks and pass the text through `theme::keys`
  ("`a` shows it"); draw it with `keyed` or `with_keys`. Only texts
  written in the code go through `theme::keys`, never text from outside.
- Every way a run ends goes through `runner::ended`, once; alerts about
  an ending are sent only there. Two get no alert: a run the owner stopped
  in the list, and times at which nothing ran ("Skipped", "Nothing to do").
  Times missed while Herdr was off are told together by the scheduler.
- Herdr calls about a run's agent use `Run::agent_target`; calls about its
  pane check `own_pane` first: the same terminal, or the same tab for
  older records without one. A pane moved to another tab stays the run's
  own, but a tab is closed only while the run's pane is still in the tab
  it opened in.
- The scheduler and a `fire` process both write run records: a record in
  `Starting` belongs to the process that launches it; the scheduler only
  takes over records that are `Running` or `NeedsYou`, or `Starting` for
  longer than 10 minutes.
- Pane, tab and workspace ids only mean something on the Herdr server that
  made them. Every run records its server (`Run::server`); only that
  server's scheduler touches its tab.

## Checks

```sh
./scripts/check.sh            # default stage: merge
./scripts/check.sh --stage quick
```

Every stage runs the same steps: gitleaks secret scan, `cargo audit` when
it is installed, `cargo fmt --check`, `cargo clippy` with warnings as
errors, the unit tests and the release build.
There are no integration tests in the checks, since they need a running
Herdr server and an agent that is logged in. The unit tests cannot reach
Herdr or the crontab: both are stand-ins a test sets for its own thread
(`herdr::use_fake`, `crontab::use_fake`), and without one there is none.
Regression tests for the approval rules live in
`src/app_security_tests.rs`.

There is no CI workflow: the checks run locally, since GitHub's runners
would add nothing the local run does not cover.

To try a change by hand without touching your own Herdr session, use a
throwaway session and separate config and state folders:

```sh
herdr --session rttest server &          # headless test server
export HERDR_SOCKET_PATH=~/.config/herdr/sessions/rttest/herdr.sock
export HERDR_PLUGIN_CONFIG_DIR=/tmp/rt/config HERDR_PLUGIN_STATE_DIR=/tmp/rt/state
target/debug/herdr-routines start        # scheduler for the test server
```

Create a routine with a cheap prompt ("Reply with OK"), open the list in a
pane of the test session (`herdr pane run`, `herdr pane read`), and stop
everything afterwards with `herdr-routines stop`,
`herdr session stop rttest` and `herdr session delete rttest`.

Two things are not separate in such a test:

- **The crontab is the real one.** The list reads it, takes a managed job
  it finds there into the test's config folder, and every cron action
  (`space`, edit, delete, take over on the Cron jobs tab) would change the
  real crontab. Leave the Cron jobs tab alone, and remove the test folders
  with `rm`, not with `d` in the list.
- **Multiaccount's session files are keyed by pane id**, which a test
  session hands out again: starting a real Claude Code agent there can
  overwrite the entry of a pane in your own session.

## Non-goals

- No headless agent runs: every agent run is an interactive agent in a
  tab. Only one-line shell commands can be cron jobs
  (`runs_in = "cron"`), which the system's cron starts through the
  plugin's wrapper (`SHELL=<state>/bin/cron/<id>`, see `crontab.rs`).
- No scheduler of its own outside Herdr: routines run while the Herdr
  server runs; cron jobs use the system's cron. The optional "start at
  login" entry (`autostart.rs`) starts `herdr server`, not the plugin.
- The plugin changes only its managed jobs' groups in the crontab (marker,
  `SHELL` lines and the job's own line), and comments other lines out only
  when the person moves that job here. Every change keeps a backup first.
  Tests never reach the real crontab: they use `crontab::use_fake`.
  `herdr-routines release-cron` hands the managed jobs back as plain lines.

## Releasing

**Version.** It lives in two places that must always match: `version` in
`herdr-plugin.toml` and `[package] version` in `Cargo.toml`. After changing
it, run `cargo build --release` once (without `--locked`) so `Cargo.lock`
picks up the new version, then `./scripts/check.sh --stage release`.

**What ships.** Users install from GitHub, and `herdr plugin update` fetches
the newest commit of the ref recorded at install and builds it. A merge to
`main` is therefore what reaches users at their next update. After an update,
the plugin action "herdr-routines: restart the scheduler" (or a Herdr restart)
starts the new scheduler; an open list keeps the old binary until it is
closed and opened again.

**Try a release before it reaches users.** Build a local checkout with
`sh scripts/build.sh` and `herdr plugin link "$PWD"`, or install a pushed
branch with `herdr plugin install nolvane/herdr-routines --ref <branch> --yes`.
Back to the normal install: `herdr plugin unlink herdr-routines`, then
`herdr plugin install nolvane/herdr-routines --yes`.

**Changelog and GitHub release.** `CHANGELOG.md` follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/). A release ends with
an annotated tag `vX.Y.Z` on the released commit and a GitHub release whose
notes are the version's section of `CHANGELOG.md`.
