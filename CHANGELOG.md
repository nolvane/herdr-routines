# Changelog

All notable changes to this plugin. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Fixed

- A run that is going keeps its approved time limit, and whether reaching it
  stops the run, while a change to its routine waits for approval. Until now
  it got 120 minutes and was never stopped.
- The scheduler reads a run's exit code and kept prompt only as plain files
  within a size limit, so something else in their place cannot hold it up.

## [1.0.0] - 2026-11-12

First release.

### Added

- Scheduler that starts with Herdr and runs routines on five-field cron
  schedules in local time, each run as an interactive agent in its own tab.
- Any agent kind Herdr can start (Claude, Codex, Gemini, OpenCode and more).
- "Needs you" detection with a notification, also for questions before the
  agent is ready; the prompt follows once answered.
- Missed times caught up once or skipped, per routine; no overlapping runs;
  time limit per routine; finished tabs closed after an hour.
- List of routines and runs with a form to create and edit routines, run
  now, on and off, delete, and saved output; the same look and the same
  keys and mouse use as the other Herdr plugins of this author, with all
  keys under `?`.
- Permission mode, model and effort per routine, picked from a list, for
  Claude Code, Codex and Gemini; new routines start in Auto.
- Prompt editor inside the list (arrows, mouse, paste, undo), and `Ctrl+O`
  for your own editor.
- Shell commands as routines, like cron jobs without AI: exit code 0
  finishes the run, anything else marks it failed and notifies.
- On and off at a glance: a green dot for on, a red one for off.
- A model choice for every agent that takes one, from the agent's own list
  where it prints one; long lists filter by typing.
- Create a routine by describing it to Claude.
- Retries for failed runs, stopping a run at its time limit, single runs on
  a date, runs when Herdr starts, and starting Herdr at login.
- Check command before an agent run; the agent's summary saved with each
  run, and optionally given to the next runs.
- Whole output of shell commands in a file; agent tabs saved every minute;
  `f` opens a run's output file; the runs of one routine with "n runs".
- `routines` (JSON) and `fire <id>` commands for scripts and other agents.
- Every run that went wrong is told, not only a command's error and the
  time limit: an agent that could not be started, a check command that
  broke, a tab closed before the run was done. When Herdr is closed (a
  cron job), the system's own notification is used.
- "No result": an agent run that ends without the summary it was asked for
  (a usage limit, an agent that gave up) no longer shows as finished.
- A row of failed runs is told at the first run, at every tenth and when it
  works again; a routine can switch itself off after a number of them.
- "After the run": a command of your own when a run went wrong, or after
  every run, with the run's status and result in `HERDR_ROUTINES_…`
  variables.
- "awake" at the top: the computer does not sleep in the middle of a run
  (or not at all while Herdr runs, or as its own settings say). Time slept
  does not count towards a run's time limit.
- At most three runs start side by side (`max_parallel`); further ones
  wait for a free place.
- A missed time can be caught up only when less than some hours late; a
  skipped missed time shows in Runs, and one notification says what was
  caught up and what was skipped after a break.
- Schedules without cron syntax: every so many minutes or hours, chosen
  weekdays, every two weeks, monthly on a day, the last day or last
  working day of the month, the first Monday; with the next three times
  shown. In the file also `L`, `LW`, `mon#1`, `friL`,
  `@every 2 weeks from …` and cron's `@daily` and the like.
- Stop a run from the list (`x`, asks first).
- The Routines tab starts with what needs you: a line with how many runs
  need you, went wrong or are running and what runs next, and the list
  sorted the same way (`s` sorts by name; the choice is remembered). A
  routine that waits for a free place or went wrong several times in a row
  says so.
- Runs: `p` shows only runs that went wrong or need you, `/` searches, and
  `⏎` opens a run's own page with its reason, result, the end of its
  output and what can be done with it. `o` goes to the run's tab.
- With the Multiaccount plugin installed, a Claude Code routine can name
  the account it runs with.
- Chat about a run (`t` on a run that ended, or on a routine for its last
  run): a tab with Claude Code that has the run's record and output and
  the routine's files to read, says what happened, answers questions and
  changes the routine when asked. A change waits for approval in the list.
- A routine that was changed outside the list shows what changed since
  you approved it: the details under the list name the changed settings
  and mark their rows in yellow, and the approval view (`a`) marks new
  and changed lines, with the new words in yellow and the line as it was
  above them. `n` goes to the next change.
- `routines` (JSON) also prints the new settings and how many runs went
  wrong in a row; `runs` says whether a run counts as a problem.

- Cron jobs: a shell command can run from the system's crontab
  instead of Herdr ("Runs in: Cron", or `n` then "Cron job"), also
  when Herdr is closed. They have their own tab "Cron jobs", are edited
  like routines, and their runs, output, exit code, retries and alerts
  show in Runs. Each stays a real line in your crontab, edited in place
  by the list; its name and other settings live in the plugin, and edits
  made to the line by hand win. `r` runs one now, in the background.
- The rest of the crontab shows in the Cron jobs tab too, marked "only in
  your crontab"; `⏎` takes a job over: keeps it as a cron job (its line
  stays where it is), moves it to Herdr or copies it. Keeping and moving
  change the crontab and ask first.
- "Run history" per routine and cron job: how many runs stay in Runs, by default
  the last 30 and none older than 90 days. Replaces the global `history`
  setting.
- "routines on/off" at the top (or `S`) switches all routines and cron jobs
  on or off, after asking; off stays off across Herdr restarts.
- Runs of one routine (`h` or "n runs ›") show as a filter line in the Runs
  view; the tab itself stays "Runs". `Esc` goes back to the routine the
  filter came from, or to all runs when it was set in Runs.
- A right click on a routine, cron job or run opens a menu (the list asks
  Herdr to pass right clicks on to it; the entry under the mouse is
  marked) of what can be
  done with it (edit, run, switch, copy, runs, output, delete and more),
  each entry with its key.

- "Alerts" per routine: a notification (as before), a popup that
  stays in front until OK when a run fails, runs too long or needs you, or
  a popup for every run. The popup can go to the run's tab.
- `c` duplicates a routine; the copy starts switched off, without runs or
  memory, and waits for approval when the original does.
- The selected routine's details show under the list whenever rows are
  free: schedule, last run and why it failed, what it runs with, folder,
  limits, run history and the start of the prompt. They say what the list
  says: no next time for a routine with a problem or one that waits for
  approval.
- Lists, lists to choose from, the form, the help and the output view say
  which part shows ("1–10 of 23", "↓ 8 more below", "lines 1–17 of 58").
- Text fields in the form have a cursor: `←` `→` `Home` `End` move it,
  `Del` deletes at it, and a value longer than its row scrolls sideways.
- `Ctrl+D` in the prompt editor leaves without keeping what was written
  since it opened, after asking. The footer says what `Esc` does there:
  "save and close" for a routine's prompt, "back to the form" in a form.
- The row under the mouse is lit; `‹` and `›` of a choice in the form can
  be clicked; a click on an entry of a list chooses it; a click beside a
  dialog closes it.
- The list asks once whether Herdr should start at login; the header chip
  shows it and a click switches it. Turning it off asks too.

- Approval of routines changed outside the list: a routine runs only as
  saved in the list or approved there with `a`, which shows everything it
  would run, the whole prompt or command included, and approves with `y`
  once read to the end. Routines created by an agent, "Describe it to
  Claude" included, wait for this approval, also when saved again in the
  form. Routines that existed before this version wait for one approval
  too. Herdr notifies once when a waiting routine's time comes.
- Routines whose name, folder, model, arguments or prompt hold hidden
  characters (zero-width, direction overrides and the like) show a problem
  and do not run.
- The list shows a routine's extra options under its name, and "run now"
  shows the full options.
- `herdr-routines release-cron` hands every managed cron job back to cron
  as a plain crontab line, for before the plugin or its state folder is
  removed (README, "Uninstall").
- `herdr-routines runs [<id>]` prints the run history as JSON, and
  `routines` now prints every setting of a routine.
- The crontab as it was before the plugin first changed it is kept for
  good (`crontab-backups/crontab-first.txt`), besides the last five
  backups.
- The approval view warns whenever a routine has extra arguments, shows
  how many runs it keeps, and says for a cron job that its line goes into
  the crontab and runs in the home folder, also when Herdr is closed.

### Changed

- A key looks the same everywhere, bold and in the accent colour: in the
  footer, in the help, in menus, on grey buttons and inside a sentence
  ("Changed outside the list · a shows it for approval"). The headings in
  the help are white, so only keys have that colour.
- The choice behind "awake" says that only the computer is kept awake:
  the screen still goes dark as its settings say, and runs go on.
- The form starts with what a routine needs: name, what it runs with, the
  prompt (up to eight lines, with "…" when it goes on), when and where.
  Everything else is under "More settings", with the same defaults as
  before, both for a new routine and when editing. The save button stays
  in sight and says whether the routine can be saved.
- The lists have no empty row between routines or runs any more; the form
  has one after each part and above the footer.
- The footer belongs to what is open: the list's keys in the list, a
  dialog's own keys while a dialog is open, the field's keys in the form.
  Nothing of the list can be clicked under a dialog.
- A narrow window keeps the last run: from 80 columns in its own column,
  below that in the routine's second line. The header drops its title
  first, then shortens the chips; a tab is never cut and "routines off"
  always shows. What is cut ends in "…", and the Schedule column is as
  wide as its longest schedule where the window allows.
- A list scrolls only when the cursor would leave the window; the wheel
  scrolls the view and a click never moves the rows. The cursor stays on
  its routine, cron job or run when the list reloads, when runs come in
  and when the runs filter is removed.
- One click marks a row and a click on the marked row opens it (no double
  click). Only the "n runs ›" text links to a routine's runs, not the
  whole cell.
- A message takes the whole footer when it is long, over up to three rows,
  and is never cut without "…". A problem stays until the next key or
  click.
- Questions are even: `y` has a button named after what it does, and `⏎`
  answers yes where the same key undoes it (all routines on or off,
  autostart, taking over cron jobs). Deleting, discarding and running by
  hand still ask for `y`. `C` then `m` or `k` asks before it changes the
  crontab.
- A key that does not apply says so: `h` on a routine without runs, and
  the keys of a routine on a job that is only in the crontab.
- The help wraps at any width, lists every key by where it works (the
  list's keys first) and scrolls with a position.
- One name per thing: "cron job" (was also "classic cron job"), "Runs
  with" (was "Agent"), "Extra options" (was "Extra arguments"), "Alerts"
  (was "Tell me by" and "Alert"), "Run history" (was "Keep"), "Switched"
  (was "Enabled"), "duplicate" (was "copy"), "take over" (was "manage
  here"), "autostart" (was also "start at login"), "output" (was also
  "result and output").
- Symbols differ by shape, not only by colour: `●` on, `○` off, `!` a
  problem, `◐` waits for approval; "Starting" and "Running", "Skipped" and
  "Closed early" have their own signs.
- "scheduler on/off" at the top is now "routines on/off".
- Deleting a routine asks whether its runs stay (they show in Runs as of a
  deleted routine) or go too; `d` in Runs deletes a single run.
- Extra options may no longer set permissions for Claude Code, Codex or
  Gemini; use the permission mode.
- Routine folder names must be lower case letters, digits and dashes.
- The plugin's folders and files are readable only by you (0700 and
  0600), also folders an older version created.
- The build stops when `Cargo.lock` does not match instead of resolving
  newer dependency versions at install time. Building needs Rust 1.89 or
  newer.
- Long lines in the output view wrap instead of being cut off.
- `fire <id>` on a cron job starts it in the background as cron
  would run it (as `r` in the list does) instead of opening a tab.
- A routine's numbers have bounds: at most 3 retries at least a minute
  apart, a time limit of at most a year, at most 100,000 runs and 36,500
  days kept. A cron job's folder must be `~`. Routine files must be plain
  text files of at most 1 MB. A routine outside these shows the problem
  and does not run.
- Extra arguments for Claude Code, Codex and Gemini may no longer hold
  options known to start other programs, load code or settings, switch
  safeguards off or widen the sandbox (such as `--mcp-config`,
  `--plugin-dir`, `--bare`, Codex `-c mcp_servers.…`, Gemini
  `--extensions`).
- A routine too long to show in full (more than 65,535 rows) cannot be
  approved in the list.
- "Skipped" and "Nothing to do" notes are kept besides the runs (as many
  again) and no longer count as runs in "Keep".
- The scheduler no longer gives up when Herdr does not answer for ten
  minutes: it tries once a minute until Herdr answers or its server is
  gone, and then hands over to another Herdr session that waits for one.
- `routines.log` is moved to `routines.log.1` at 2 MB. The output view
  shows the end of a very long output.
- A result is kept up to 2,000 characters, a check command's output up to
  8,000; both go into later prompts marked as data.

### Fixed

- A click on the footer under an open dialog no longer reaches the list:
  with the delete question open, a click where "r run now" was could
  delete the routine with all its runs.
- A click in a scrolled list no longer moves the rows under the mouse, so
  a second click cannot land on another row.
- Dialogs that are taller or wider than the window scroll or shrink instead
  of losing their buttons; the right-click menu stays inside the window.
- Why a run failed shows also when it has output: in the runs list, in the
  details and above the output.
- A run's prompt goes to the run's own agent by name, and tabs are closed,
  read and shown only when Herdr confirms they are still the run's own, so
  a reused pane or tab id after a Herdr restart cannot hit another tab.
- A prompt handed over late (after a question at start) is the one
  approved when the run started, not a later change.
- Two processes can no longer start the same routine at the same moment.
- Control characters are removed from a prompt before it is typed into the
  agent, and hidden direction and zero-width characters from shown output.
- Run records that name another folder than their own are ignored.
- A shell routine refuses to run from a state folder whose path has a quote
  or backslash, which some shells would read differently.
- A cron job set for one date no longer runs again a year later.
- Crontab lines that are not UTF-8, and Windows line ends, stay as they
  are when the plugin changes the crontab; a cron job whose command is not
  UTF-8 runs; output that is not UTF-8 shows instead of an empty view.
- A cron job's errors are joined to its output without shell text, so a
  crontab `SHELL` such as csh or fish works.
- Text after a `%` in a managed cron job's line reaches the command as its
  input again.
- A time limit stops a cron job or check command together with everything
  it started, not only its shell.
- A huge `keep_days` no longer stops the scheduler.
- Pane ids of the list are kept per Herdr server; "stop at the limit"
  closes a tab only when the run's pane is still in it.
- Calls to `herdr` and `crontab` have a time limit, so one that hangs
  cannot hang the scheduler or the list.

### Security

- A carriage return in a command or prompt is refused, so what the list
  shows is what runs (#1).
- A cron job that waits for approval is never written into the crontab,
  whichever key is pressed: its approved line stays until `a` approves the
  change. `space` only switches that line on or off.
- The cron wrapper never approves anything, and uses only the settings
  the owner approved (name, time limit, retries, alerts, runs kept). So do
  alerts and the pruning of the run history; a routine file that no longer
  reads deletes no history.
- Saving in the form or the editor keeps a routine approved only when it
  was approved when opened and unchanged since; "run now" reads the
  routine again after the `y`.
- Two changes to the crontab at the same time can no longer lose one: they
  wait for each other, and a crontab that changed while it was read is
  read again instead of being overwritten.
- A scheduler or cron run is recognised by its pid and start time, not by
  the process name.
- The `fire`, `status` and other commands print text from routine files
  without control characters.
- The unit tests cannot reach a real Herdr any more.
