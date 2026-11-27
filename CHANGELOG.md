# Changelog

All notable changes to this project are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.11.2] - 2026-11-27

### Fixed

- **A run cut off by a daemon stop is recorded `interrupted` again.** The
  startup scan paired a run's `started` record with the record that ended it by
  the `workspace <id>` wording, but since 0.9.0 agent records name the run's
  tab (`tab <id>`), so nothing matched and a cut-off run stayed `started` for
  good. The scan now pairs by the tab, still reads history written in the old
  wording, and the `interrupted` record names the run's tab.

## [0.11.1] - 2026-11-17

### Added

- **An action can choose the workspace its runs open in** (#1). The optional
  key `workspace = "<label>"` on an agent action opens each run's tab in the
  workspace carrying exactly that label, so a project's scheduled passes show
  up under the project's own workspace. When no workspace carries the label,
  one is created in the action's `directory` and its first tab is used for the
  run. With the key unset, runs open in `scheduled` as before. `auto_close`
  still closes only the run's own tab. The board's form, `fields`, `get` and
  `apply` carry the key, so the desktop mod shows it too. A script action
  opens no tab and refuses the key.

## [0.11.0] - 2026-11-15

0.10.0 was not published as a release, so this release carries both: its
section below is part of this update.

### Added

- **A mod for the Herdr desktop app** (`mods/shepherd/`): a window that lists
  the actions with their state, last and next run, pauses, enables and wakes
  them, shows an action's recent runs, and edits or creates one with a form drawn
  from `fields` or as text. It runs only the command-line verbs and writes no
  files itself. Install by copying the folder into the app's mods folder.

- **Machine-readable verbs for other front ends.** `list --json`, `get <name>`,
  `fields`, `apply`, `put-toml <name>`, `enable <name>`, `disable <name>`,
  `runs` and `run <name> --json` let a desktop app, a phone app or a script
  list, create, edit, pause, resume and run actions without reading
  shepherd's files. With `--json` each prints one JSON object, and a failure
  prints `{"error", "fields"}` with the field to change and exits 1. `apply`
  runs the board form's validation and writes the file the way the form does
  (a new action starts disabled; an existing file is never replaced by a
  create or a rename); `put-toml` is the board's raw edit, comments kept;
  `enable` and `disable` change only the `enabled` line. `fields` describes
  the board's form, field by field, so a client can draw it. The shapes are
  in the README, "Scripting and other front ends". Without `--json` the
  existing commands print what they always did.

## [0.10.0] - 2026-11-12

### Added

- **Runs on the Herdr desktop app (herdr-core) as well as the terminal
  Herdr.** One binary drives either. The backend is `HERDR_SHEPHERD_BACKEND`,
  else `backend = "core"` (or `"herdr"`) in `config.toml` in
  `~/.config/herdr-shepherd`, else whichever is installed: the plugin
  environment or an answering `herdr` means the terminal Herdr, otherwise `hc`
  means the core. Under the terminal Herdr nothing changes. On the core,
  agent runs are tabs in a `scheduled` space, started through `hc` without
  taking the screen; config and state live in `~/.config/herdr-shepherd` and
  `~/.local/state/herdr-shepherd`; the board runs in the calling terminal;
  and a notification is a JSON file in the state directory's `notify/` folder,
  kept for a day, for a mod to show (none ships yet).
- **`herdr-shepherd start`** (herdr-core only) starts the daemon in a kept
  herdr-core terminal named `shepherd`, so it has the core's macOS privacy
  grants and you can attach to it. It does nothing when the daemon is already
  running and clears a `shepherd` terminal a dead daemon left behind, so it is
  safe at login and every few minutes. `examples/launchd/` has a LaunchAgent
  that does that.
- **`status` names the backend** in use on a third line, `backend: herdr` or
  `backend: core`.

### Fixed

- **A frequent schedule no longer bursts after a restart, wake or enable.**
  A routine or script whose schedule is shorter than the ten-minute catch-up
  window ran every occurrence in that window, one per tick (a two-minute cron
  ran seven times in three minutes). Catch-up now runs the latest missed
  occurrence once and then follows the schedule.
- **A time inside the repeated hour runs once when the clocks go back.** The
  fall-back guard compared each occurrence only with the last one run, so a
  schedule with two or more times in the repeated hour (`0,30 1 * * *` in
  `Europe/London`) ran each of them again on the second pass. Schedules now
  match only the first pass of a repeated hour, and the scan runs in the
  current local zone even when the last run was read back from the state file.
- **A slow agent start is no longer typed into the pane a second time.** A
  start command was sent again after 20 seconds without a working agent,
  whatever the reason, so a session that was merely slow to start got its own
  command line as a second instruction. The command now carries a short
  `printf` marker, and it is sent again only when herdr never detected an
  agent, answered every call, and a read of the pane shows a prompt with no
  trace of the line. A start that times out is recorded as `startup
  uncertain`, saying what was seen. Every resend is logged with the pane's
  text. The pane read finds the marker even when the terminal soft-wraps the
  line at one of its spaces or pads a wrapped row.
- **A failed final check of an idle session is no longer recorded as
  success.** When the last probe after a confirmed idle found no agent, no
  pane, or no answer from herdr, the run was recorded `completed` (and closed
  with `auto_close`). Those answers now go through the same handling as
  anywhere else in the watch: an exited agent is `attention`, a closed pane
  `cancelled`, and a herdr that keeps failing an `error`.
- **A deferred script whose retry window closed unretried no longer runs
  late.** If nothing retried the script before its `defer_retry_minutes`
  window closed (the machine slept, or a long run held the action), the next
  tick ran it anyway, hours outside the window. It now records
  `deferred-expired` with the "never ran" notification instead, and runs
  nothing.
- **An unreadable state file is no longer treated as an empty one.** A
  `state.json` that exists but cannot be read (permissions, an I/O error) made
  the daemon start with no history, re-run routines that had already run, and
  save over the file. The daemon now holds: it runs and saves nothing,
  notifies once, and retries the file every tick until it reads. `status`,
  `list` and the board warn that they cannot read it.

### Changed

- **The README describes the run lock and the shutdown wait as they behave.**
  It promised that an action never fires while its previous run is going; an
  agent run's lock ends with its watch window and a manual agent run's once
  its tab opens. It also said a script still going after the shutdown wait is
  left to finish, when it is left with no time limit and dies at its next
  write.

## [0.9.0] - 2026-09-29

### Changed

- **Agent runs open as tabs in one `scheduled` workspace** instead of a
  workspace each. A run's tab is labelled `<action> <YYYY-MM-DD HH:MM>`. The
  workspace is found by its exact label (the lowest-numbered when several
  carry it) or created, and a new workspace's first tab is used for the run,
  so no empty shell tab is left. `auto_close`, and a launch whose command could
  not be submitted, close the run's tab only; herdr closes the workspace with
  its last tab. Run records, the board and `run` name the tab id where they
  named the workspace id.
- **Requires herdr 0.8.0 or later** (was 0.7.0). Closing a run's tab relies on
  herdr closing a workspace together with its last tab through the API, which
  herdr 0.7.x refuses.

This changes what you see: the sidebar holds one `scheduled` entry instead of
a `Shepherd · <action>` workspace per run, and a run record's `detail` reads
`tab <id>` where it read `workspace <id>`. Anything that matched on either
needs updating.

## [0.8.3] - 2026-09-13

### Added

- **A discovered model picker for `pi` actions, and a `thinking` level.** When
  `cli = "pi"`, the board's new-action form asks pi for its live catalog
  (`pi --list-models`, run against the action's own `PI_CODING_AGENT_DIR` when
  it sets one) and offers a `provider` filter, a `model` picker showing that
  provider's real models, and a `thinking` field. So the choices are the models
  and providers that machine actually has, not a fixed table; the `custom…` step
  still types any id, and if pi cannot be reached the field degrades to free
  text. `cli = "claude"` keeps its curated preset list and `codex` its free-text
  id, since neither CLI exposes a comparable catalog.
- **`thinking = "..."` for `pi` agent actions**, one of `off`, `minimal`, `low`,
  `medium`, `high`, `xhigh`, `max`, passed as pi's `--thinking` flag to set the
  run's reasoning level. pi only: validation rejects it for `claude`/`codex` and
  on script actions. Blank leaves the model's own default.

## [0.8.1] - 2026-09-12

### Added

- **An `[env]` table for every action.** Extra environment variables for the
  run: an agent action's pane gets them through the workspace herdr opens
  (beside `SHEPHERD_ACTION` and `SHEPHERD_TRIGGER`, which win), a script and a
  gate get them in the child process. Values expand `~` and `$VARS` like
  `directory`. Keys must be variable names; the board form carries the table
  through an edit. The case that asked for it: pointing a scheduled pi agent at
  a config directory of its own with `PI_CODING_AGENT_DIR`, so it never shares
  settings, models or trust with the interactive pi on the same machine.

## [0.8.0] - 2026-09-05

### Added

- **A `gate` for agent actions.** `gate = "<command>"` on a heartbeat or routine
  runs that command before the workspace opens, with `SHEPHERD_ACTION` and
  `SHEPHERD_TRIGGER` in its environment. Exit 0 runs the agent; exit 75 skips
  the occurrence (a new `skipped` run status, no workspace, no notification, the
  heartbeat clock advancing as after a completed run); any other exit or a
  timeout (`gate_timeout_minutes`, default 10) is notified once and the agent
  runs anyway. Manual runs from the CLI and the board honour it too. The
  cheap way to run an agent only when a mailbox, a queue or a file says there
  is something to do.
- **`append_system_prompt` for agent actions.** Passed verbatim to the CLI's
  `--append-system-prompt` flag (`claude` and `pi`; rejected for `codex`, which
  has no such flag). pi inlines a value that names an existing file, so a large
  stable instruction block can live in the system prompt, where an inference
  server's prefix cache re-serves it instead of re-reading it every run.

### Fixed

- **A form save no longer strips `gate`, `gate_timeout_minutes`, or
  `append_system_prompt` from an action's file.** The board form has no UI for
  them yet; they are now carried through an edit instead of silently dropped
  (the same class of loss as the 0.6.0 `working_hours` fix).

## [0.7.4] - 2026-08-26

### Fixed

- **The shutdown wait no longer blocks the daemon that replaces this one.** In
  0.7.3 a signalled daemon kept its own lock file while it waited for runs
  still going, so the documented restart (stop, then start the new build)
  failed with "daemon already running" for up to ten minutes, and a second
  signal was swallowed for the same wait. The signal handler now comes off
  first, the daemon lock is released next, and only then are the runs given
  their chance to finish; a second signal ends the process at once.
- **A pid left in a run lock file by a daemon killed outright can no longer
  lock its action for ever.** The recorded pid is believed only while the file
  is younger than the action's timeout plus five minutes; after that the number
  belongs to whatever process was handed it, and the action runs again.
- **The pid record is written whole.** A reader that lands mid-write sees the
  old pid or the new one, never an empty file.

## [0.7.3] - 2026-08-26

### Fixed

- **A run that outlives its daemon no longer runs twice.** The run lock is a
  kernel flock, so it goes the moment the daemon holding it does: a daemon
  killed or restarted mid-run left the action unlocked while the run itself was
  still going, and the next daemon fired it again. The lock file now records the
  pid of the run's own process, and an action counts as busy while either the
  flock is held or the recorded process is alive. The pid is cleared when the
  run ends, so a finished run never keeps its action locked, and a lock file
  with no pid in it behaves exactly as it did before. Script actions are what
  this covers: an agent session runs in a herdr pane rather than in a process
  of the daemon's own, so a heartbeat or routine still relies on the flock.

### Added

- **A signalled shutdown waits for runs that are still going.** On SIGINT or
  SIGTERM the daemon logs how many runs are in flight and gives them up to ten
  minutes to finish before it returns and drops its lock, instead of walking out
  on them straight away. A run still going at the end of the wait is named in
  the log and left to finish; its lock file's pid is what stops the next daemon
  from starting the same action over the top of it.

## [0.7.2] - 2026-08-26

### Added

- **`herdr-shepherd wake <name> --at <when>`: ask for a wake at an instant, not
  just on the next tick.** The instant is RFC3339 or `YYYY-MM-DD HH:MM[:SS]` read
  as local time, and the request is a file beside the ordinary wake; the daemon
  promotes it to a normal wake on the first tick at or after the instant, which
  then fires under the same run lock, debounce and `trigger: "wake"` stamping as
  any other wake. This is for a producer that already knows when it will want a
  run, such as a calendar alarm asking for a session 25 minutes before a call.
  At most one schedule per action: the latest one replaces the last, so a plan
  that moves is one more request. A schedule left more than an hour behind its
  instant, say because the daemon was down, is dropped rather than fired late; an
  instant already past by less than that is simply queued now. A disabled or
  unknown action refuses as it always did, and a schedule for a deleted action is
  pruned with its wake file.

## [0.7.1] - 2026-08-25

### Changed

- **A scheduled run absorbs a wake queued for the same action.** A request that
  arrived just before an occurrence used to wait for the scheduled run to finish
  and then buy a second full run of its own. Now the due occurrence claims the
  wake file under its run lock, records `trigger: "wake"` and hands
  `SHEPHERD_TRIGGER=wake` to the pane, so the session knows it is serving the
  request, while the schedule stamp advances exactly as it would for any
  scheduled occurrence. If the wake was already claimed elsewhere, the scheduled
  run still runs, as a scheduled one.

## [0.7.0] - 2026-08-25

### Added

- **`herdr-shepherd wake <name>`: fire an action outside its schedule, safely.**
  The command writes a request into the state directory and returns; the daemon
  fires it on its next tick under the action's run lock, so a wake never overlaps
  a running run (it waits behind it) and never launches from the CLI's own process
  the way `run` does. Requests are debounced (a second one inside 20 seconds is
  `already queued`), at most one is ever pending per action, a request older than
  an hour is dropped rather than fired late, and a disabled action refuses. A
  woken heartbeat restamps its schedule exactly like a scheduled one. Run history
  records `trigger: "wake"` on the `started` and terminal records; the board shows
  `wake` beside an action with a request pending.
- **`SHEPHERD_TRIGGER` in the pane.** Agent sessions now receive `SHEPHERD_TRIGGER`
  (`schedule`, `wake`, or `manual`) beside `SHEPHERD_ACTION`.

## [0.6.5] - 2026-08-18

### Added

- **`pi` is a supported agent CLI** for heartbeat and routine actions, alongside
  `claude` and `codex`. The prompt is passed as a bare argument, which opens an
  interactive pi session in the run's workspace (never `-p`, pi's headless print
  mode), and `model` maps to pi's `--model`. pi has no permission flags, so
  `permission_mode` must stay `default` — `auto`/`skip` are rejected with a clear
  error rather than silently dropped, and the form pins the field. herdr detects
  pi panes natively, so blocked-detection and the watch window work as they do
  for the other CLIs.
- **Exit 75 is a first-class deferral for scripts.** A script exiting 75
  (`EX_TEMPFAIL`, "not now, retry later") records `deferred` instead of `error`
  and raises no notification. A new `defer_retry_minutes` key (default 0 = no
  retries) makes the daemon retry the script every tick until it runs or the
  window closes; the window closing records `deferred-expired` and notifies,
  since the run never happened. Only the first deferral and the final outcome
  reach the run history. The board shows the new statuses (`…` / `!`) and the
  detail view shows the retry window.

## [0.6.1] - 2026-08-08

### Added

- The new-action form is friendlier to fill in without knowing the TOML:
  - **Model picker.** For `cli = "claude"` the `model` field is a `‹ ›` list of
    common ids (opus 4.8 1M, opus 5, sonnet 5, haiku 4.5, fable 5), with a
    `custom…` step that drops to free text so any id still works. No allowlist is
    added: a typed id is never rejected. `codex` keeps the free-text field.
  - **Live next-run preview.** A `next run:` line under the fields shows the next
    three fire times for the schedule as typed (heartbeats and scripts too),
    recomputed as you edit and blank while a field is half-typed.
  - **Weekday chips.** The `days` and working-hours day pickers are Mon–Sun chips
    (`←/→` to move, space to toggle) instead of a `0=Sun..6=Sat` CSV. The value on
    disk is unchanged.
  - **Skip caution.** `permission_mode = "skip"` shows in amber with a one-line
    reminder that the run has no permission prompts and is unattended.
- Run records carry the run's wall-clock duration (`duration_secs`), written on
  the record that ends a run: scheduled scripts and agent sessions, and manual
  script runs from the CLI or the board. Started records, interrupted markers,
  and manual agent runs (unwatched by design) record none. The board's Recent
  runs list shows the duration next to each run.

## [0.6.0] - 2026-07-31

### Added

- Per-action run locks, held as kernel file locks in the state directory, so the
  no-overlap guarantee holds across processes: the board and `run <name>` refuse an
  action the daemon is already running, and the schedule skips an action you are
  running by hand. Board rows show `running…` for scheduled runs too.
- Run history records a `trigger` field, so manual runs are distinguishable from
  scheduled ones, and manual runs (which the daemon never watched) now appear in
  the history at all.
- Two run statuses: `started`, written when an agent session is launched, and
  `interrupted`, written at daemon start for a run that was still `started` when the
  daemon or the machine went down. A crash mid-run leaves a record instead of a gap.
- The heartbeat form round-trips working hours: days, start hour, and end hour are
  editable fields, and an existing `[heartbeat.working_hours]` block survives an
  unrelated edit and save.
- Rejects more unrunnable configurations up front: names containing `/`, `\`, or a
  leading `.`; `timeout_minutes` or `watch_minutes` over 1440; working hours whose
  start hour equals its end hour.
- `scripts/install.sh` downloads a checksum-verified prebuilt binary for the host OS
  and architecture, and `scripts/build.sh` falls back to it when no Go toolchain is
  present, so installing the plugin no longer requires Go.
- `scripts/check.sh` runs the release gate: `gofmt -l`, `go vet`, `go test -race`.

### Changed

- Schedules render in plain language everywhere they are shown. A heartbeat that can
  only fire once per working-hours window reads `weekdays ~06:00` instead of
  `every 1200m (06-16h)`; hour lists collapse to ranges (`weekdays hourly
  08:40-16:40` instead of `days 8,9,10,11,12,13,14,15,16:40`); day sets read
  `weekdays`, `weekends`, or `Mon,Wed,Fri`. The board's detail view also states the
  firing semantics: heartbeats note that a missed run fires late rather than being
  skipped, routines and scripts note the missed-run grace after which an occurrence
  is dropped.
- Paths under the home directory render as `~/…` in the board's header and detail
  view.
- `go.mod` no longer pins a patch release of Go.
- Both manifest actions declare `contexts = ["global"]`.
- README: corrected the plugin-menu, log-rotation, `auto_close`, and `$PATH` claims;
  added a first-run walkthrough, a defaults table, the board's key list, where config
  and state live, how errors surface, and the platform and filesystem caveats.

### Fixed

- A brief `idle` no longer ends a run. Agents report `idle` between turns, so the
  watcher could log a still-working session `completed` and stop watching, silencing
  every later notification. Idle is now confirmed before it is believed terminal.
- Missed occurrences are clamped to the catch-up grace instead of walked forward one
  tick at a time. An action added to a long-running daemon fires its next occurrence
  promptly rather than after a walk, and a machine waking from sleep still never
  backfills.
- A transient TOML parse error no longer prunes that action's saved state, so a typo
  saved and fixed within a tick can't make a heartbeat fire early.
- Scripts run through one runner shared by the daemon, the CLI, and the board:
  process-group kill on timeout, and a bounded wait so a daemonized grandchild
  holding the output pipe cannot hang the run forever. The board's manual script runs
  gain the timeout they were missing.
- Agent launches go through one shared path. A workspace whose command could not be
  submitted is closed again instead of being left empty, a pane that disappears
  before the agent starts reports `cancelled` rather than an error, transport hiccups
  during startup no longer tear down a healthy run, and a command that produced no
  agent within 20 seconds is re-sent once.
- The run log is safe for concurrent writers: appends, size checks, and rotation all
  happen under one file lock, and append failures are logged instead of dropped.
- Log rotation happens inside the running daemon, not only when a detached daemon is
  spawned, so a long-lived daemon keeps `shepherd.log` bounded without a restart.
- `SIGTERM` and `SIGINT` shut the daemon down cleanly and release its lock.
- Config-error notifications are rebuilt each tick, so the set can't grow without
  bound and a recurring error notifies again after it was fixed.
- The board and the CLI no longer quarantine a corrupt `state.json`; only the daemon
  does. Reading the board can't cost you your schedule state.
- The board reads only the tail of the run log, falls back to the rotated file when
  the current one is short, and caches on size and modification time, so the two-second
  refresh stops re-parsing history.
- Rendering and input fixes: truncation and padding respect display width instead of
  bytes, rows clamp to the terminal width and scroll to keep the selection visible,
  `ctrl+c` quits from anywhere including mid-edit, and a field error clears when you
  edit that field.
- Resolving the herdr config directory can no longer hang: the lookup has a deadline,
  and when it falls back to the XDG path shepherd says so on stderr instead of quietly
  reading a different directory than the daemon.
- The board's next-run column is computed by the same code the daemon schedules with.
- The form's temporary files are suffixed `.tmp`, so one left behind by a killed
  board session no longer shows up as a broken action row.

## [0.5.1] - 2026-07-28

### Fixed

- Startup detection required `working` or `blocked` before treating a run as started.
  A freshly launched agent reports `idle` for a few seconds before its first turn
  registers, and accepting `idle` or `done` there ended the watch seconds into a real
  run, masking stalls and skipping every later notification. A short `done`-only
  probe keeps runs that finish inside one wait slice from being misreported, and a
  pane that never starts working reports `attention` instead of success.
- The daemon's herdr client became an interface, with scripted-fake regression tests
  covering the launch and watch paths.

## [0.5.0] - 2026-07-27

### Added

- Edit any action in the guided form: `e`, or the detail view's `[ edit ]` button,
  opens it pre-filled. Renames move the file, enabled state is preserved, and other
  actions are never clobbered. `E` still opens the raw TOML, as do broken files.
- A button bar in the detail view: `[ edit ] [ run now ] [ pause/resume ] [ back ]`.
- A trailing `+ new action…` row, so creating an action is discoverable by click alone.
- `enabled` is a form field.

### Removed

- Right-click gestures: herdr owns the pane context menu, so those clicks never
  reached the TUI.

## [0.4.0] - 2026-07-27

### Added

- Full mouse and touch control on the board: the wheel scrolls, a click selects, a
  second click or a right-click opens details, and the footer hints are buttons.
- `n` opens a guided form instead of a file template: the kind and schedule presets
  cycle, integers and text edit inline, and the result passes the daemon's own
  validation before anything is written. New actions are created paused for review,
  and existing files are never overwritten.

### Changed

- `e` falls back to nano when `$VISUAL` and `$EDITOR` are unset, with on-screen exit
  keys, instead of stranding you in vi.

## [0.3.0] - 2026-07-27

### Added

- The status board: a live TUI listing every action with its schedule, last run, next
  run, and daemon liveness. `board` opens it as a zoomed herdr plugin pane from an
  action, or inline when run from a shell.
- Pause and resume as a line-preserving atomic edit of the action's TOML, so comments
  and formatting survive.
- Run now, with manual-run semantics, and a detail view with recent run history.
- `e` edits the action's TOML in `$EDITOR`; `n` scaffolds a new action from a template.
- Broken TOML files surface as rows carrying their parse error.

### Removed

- The CI workflow; the repository is checked locally.

## [0.2.0] - 2026-07-26

### Added

- Per-file config loading, so one broken TOML disables only itself. Unknown keys and
  out-of-range or unsatisfiable schedules are rejected rather than clamped.
- A one-shot startup hook (`daemon --detach`) that spawns the scheduler and exits,
  with logs in the plugin state directory.
- Config-directory resolution via `herdr plugin config-dir`, so the CLI reads the same
  actions from a plain shell that the daemon runs.
- Socket deadlines, DST fall-back deduplication, a backwards-clock guard, and log
  rotation.
- State, daemon, and socket-client tests.

### Fixed

- Shared state is guarded by a mutex and per-save temporary files, and the pid lock
  became a kernel flock, so a killed daemon leaves no stale lock.
- Panics in the tick loop and in individual fires are recovered.
- `agent_not_found` around agent detection is handled, and `blocked` is no longer
  re-armed in the wait set (it returned instantly and spun the socket).
- Routine occurrences older than a ten-minute grace are dropped, so waking from sleep
  never backfills. Routines are stamped with their occurrence time and heartbeats at
  completion, and occurrences that fail before their agent starts are retried.
- Script process groups are killed on timeout, and captured output is bounded.

### Changed

- `[routine]` became `[schedule]`, with the old name kept as an alias.
- `auto_close` defaults to `false`, matching herdr's review-the-finished-session flow.

## [0.1.0] - 2026-07-26

### Added

- Heartbeat, routine, and script actions from per-action TOML files.
- Agent sessions run as herdr workspaces over the socket API, with agent-state
  watching, notifications when a session is blocked, and optional auto-close.
- Scripts run headless with timeouts.
- A five-field cron engine, working-hours windows, no-backfill scheduling, a lock
  against double daemons, and a JSONL run log.
- The plugin manifest, the CLI, and the MIT license.
