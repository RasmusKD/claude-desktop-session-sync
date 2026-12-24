# claude-desktop-session-sync

![tests](https://github.com/RasmusKD/claude-desktop-session-sync/actions/workflows/tests.yml/badge.svg)

Keep your Claude Code chat list, its sidebar groups, and your scheduled tasks when switching accounts in the **Claude desktop app** on Windows.

## The problem

The Claude desktop app scopes its chat/session list to the logged-in account. Switch accounts (work/personal, Team to Personal) and your sidebar goes empty. The chats still exist on disk, but the app only shows the current account's slice. This is a widely reported limitation with no official solution:

- [Desktop app: session history lost when switching accounts (#48511)](https://github.com/anthropics/claude-code/issues/48511)
- [Desktop app needs multi-account support (#36821)](https://github.com/anthropics/claude-code/issues/36821)
- [Preserve conversation continuity when switching profiles, Team to Personal (#68441)](https://github.com/anthropics/claude-code/issues/68441)

Some community tools ([claude-swap](https://github.com/realiti4/claude-swap) and various profile launchers) address the CLI history layer or create isolated app instances. This tool shares the desktop app's own chat list across accounts on one machine.

## How it works

### Where the app keeps things (observed on Claude desktop 1.46388.4, MSIX build)

**Chat list.** One JSON file per chat:

```
%APPDATA%\Claude\claude-code-sessions\<account-uuid>\<org-uuid>\local_*.json
  (an MSIX install with no real %APPDATA%\Claude keeps all of this under
   %LOCALAPPDATA%\Packages\Claude_<id>\LocalCache\Roaming\Claude\ instead;
   the 3.x Store build moves all of it to %LOCALAPPDATA%\Claude-Data\claude_<id>\)
```

Every `%APPDATA%\Claude\...` path below sits under whichever of these data roots the app uses on your machine.

The first folder is the logged-in account, the second the organization it was using; that pair is the "scope key" (`<account>/<org>`) the app uses everywhere. The session files carry no account binding (their fields are things like `cliSessionId`, `cwd`, `title`, `titleSource`, `lastFocusedAt`, `worktreeName`, `worktreePath`, `bridgeSessionIds`; none names an account or org), so mirroring them between the accounts' folders makes every account show the same list. Observed layouts have exactly one org folder per account; chats from all your project directories share it. An account with several chat-bearing org folders is skipped with a logged warning rather than guessed at, because nothing in the files says which of its orgs should pair with the other account's.

**Sidebar groups.** Custom groups do NOT live in the session files and, since some build between 1.24 and 1.46, no longer live primarily in `claude_desktop_config.json` either. They live in the app's Electron Local Storage for the `https://claude.ai` origin:

```
%APPDATA%\Claude\Local Storage\leveldb\        (a LevelDB the app holds open while it runs)
```

Both accounts' groups sit in that one database (one Electron profile), under two keys:

- `dframe-store` (a zustand persist blob, `version: 1`): `state.customGroupsByScope` maps each scope key to `{ groups: [{ id: "cg-<uuid>", name }], assignments: { "code:local_<session>": "cg-<uuid>" }, order: { "cg-<uuid>": ["code:local_<session>", ...] } }`. The same blob holds `pinnedOrder`, `collapsedGroups` (`custom-<group id>`), `sidebarRowCountsByScope` and `lastSidebarScopeKey` (the scope the sidebar showed last).
- `LSS-persisted.dframe-group-scopes`: `{ value: <the same scope map>, tabId: "", timestamp: <ms> }`, the app's own mirror of the store slice.

No color field exists on groups in this build. `pinnedOrder` is global (not per scope), so pins are already shared between accounts and nothing needs to sync them.

**Local Storage is a cache; each account's group list is authoritative on claude.ai.** Current builds keep the store in step with a per-account row on the server (`/api/claude_code/organizations/<org>/user_settings`, key `ccd/dframe-store`, together with `pinnedOrder` and the rest of the sidebar prefs). At every app start, and again at every account switch, the store is reconciled with the current account's row: the server's group list replaces the local one, and assignments of local sessions to groups that are not on that list are dropped. Local edits are pushed instead of pulled only when the Local Storage key `ccd-sync-pending:ccd/dframe-store` names the account the app starts on (value `<account uuid>/<org uuid>`, the same shape as a scope key); the app writes that marker for its own unsent edits and clears it when it has pushed them, or when the account changes. `ccd-sync-owner` records the account whose row was reconciled last. A group written into Local Storage from outside therefore lasts exactly until the next reconcile, which is how a helper-added group vanished on the first relog and took its assignments with it.

`claude_desktop_config.json` -> `preferences.epitaxyPrefs.dframe-group-scopes` still holds a copy of that map, but the app writes it FROM Local Storage (every `LSS-persisted.*` key has a twin under `epitaxyPrefs`); it is an output, and treating it as the source, as this tool did until 0.5, silently reverted groups the app had already saved. The app also exposes the groups to Claude Code sessions running inside it through an MCP server named `ccd_sidebar` (`list_groups`, `create_group`, `rename_group`, `delete_group`, `move_sessions`, `set_pinned`, `set_unread`, `mark_completed`, `set_view`), gated "when available"; that is the app-supported way to change groups from inside a session and the future path for this tool if it ever becomes scriptable from outside a session. It is not reachable from a scheduled task today.

**Scheduled tasks.** The Scheduled list is per scope too, one file next to the chats:

```
%APPDATA%\Claude\claude-code-sessions\<account-uuid>\<org-uuid>\scheduled-tasks.json
%USERPROFILE%\.claude\scheduled-tasks\<task id>\SKILL.md      (the prompt; one per task, account-independent)
```

The file is `{ scheduledTasks: [...], recordedSkips: {...}, runRetries?: {...}, sundayAliasBoundaryStamped?, dayFieldsOrBoundaryStamped? }`. A task has `id`, `displayName`, `enabled`, `filePath`, `createdAt` (ms), `cwd`, optionally `notifySessionId` (a `local_*` chat in the same scope), and either `fireAt` (ms, one-time) or `cronExpression` (recurring), plus run state the app writes itself: `lastRunAt`, `lastScheduledFor`, `missedRunScanFloor` (ISO strings). What the app does with it, read from its bundle (1.46388.x): a one-time task is due while it is enabled, `fireAt` has passed and `lastRunAt` is absent; firing writes `lastRunAt` and then auto-disables it; changing `fireAt` clears the run state; a manual run before `fireAt` does not consume it. A recurring task catches up the newest missed slot of the last 7 days after `lastScheduledFor` (or `lastRunAt`, or `createdAt`) and `missedRunScanFloor`. `recordedSkips` is the 7-day history of dispatches the app skipped, `runRetries` is a retry cycle in flight in that account, and the two `*Stamped` flags are one-shot migration markers: while one is missing, the app stamps `lastScheduledFor` on matching cron tasks at load so a matcher upgrade cannot back-fill a run. Tasks run only while the app is open on that account; the account it runs on is `lastKnownAccountUuid` in `%APPDATA%\Claude\config.json`, updated live at every account switch.

### The sync

A scheduled task (`ClaudeChatSync`) runs a sync every 5 minutes:

- **Newest-healthy-wins, per chat file.** Renames and archive-status follow whichever account touched the chat last. Health beats timestamps: a copy that the app's startup scanner has damaged (stripped `cliSessionId` / `transcriptUnavailable: true`, see [#63082](https://github.com/anthropics/claude-code/issues/63082)) never overwrites a healthy copy, and a healthy copy heals a damaged one even when the damaged one is newer. An unreadable (locked, mid-write) copy neither wins nor loses protection, and a copy that is cut short counts as mid-write for two minutes and as damaged after that. Note this is per-file, not a field-level merge: if you rename a chat on one account and archive it on the other before a sync runs, the older of the two edits loses.
- **Atomic writes.** Every copy goes to a temp sibling, is verified (size + health), then renamed into place. The app can never observe a half-written session file.
- **Overwrites and deletions are mirrored, with a safety net.** Newer chat-list metadata overwrites older; that is the job. Deleting a chat on one account deletes it on the others too, tracked via a timestamped manifest of fully-synced chats so a deletion is never confused with a not-yet-synced new chat (a manifest older than 7 days is discarded and rebuilt, never trusted). Before a propagated deletion, the best surviving copy is stashed in `%LOCALAPPDATA%\ClaudeChatSync\deleted\` (named with its source account, kept 30 days), and the installer zips both session roots (and the Local Storage database) on first install and on every version upgrade. A deletion that partially fails (a copy held open by the app) is retried on the next run instead of being silently undone. Restore a stashed chat everywhere with `sync-claude-sessions.ps1 -Restore <name>`. Chat *transcripts* live elsewhere (`~/.claude/projects/`) and this tool never touches them; these files are list metadata (title, archive flag, model, working directory). Since version 2.9939.2 the app itself removes a chat's transcript when you delete the chat, so a restored entry can come back without its conversation.
- **Sidebar groups are merged three-way, only while the app is closed.** The group stage is a small Node.js helper (`group-sync\group-sync.mjs`) that opens the Local Storage database with a real LevelDB implementation (`classic-level`), never by byte-splicing. It merges every synced account's scope entry against the last synced result (kept in `groups-base.json`): a group the base never held is an addition and propagates; a rename propagates from the side that changed it; an account the base has never seen (a new account, or one whose storage the app wiped) contributes additions only. A group missing from a scope is a deletion only when that scope was last seen holding it in a state the app had reconciled with the server (the base records that state per scope as `published`, and what the helper itself wrote under the pending marker as `pending`, counted as published once the app has started on that account with no account switch since); a group the server merge dropped because the row never had it is re-added, not propagated as a deletion. A deleted id is tombstoned so a stale server row cannot hand it back on relog, and a group no account holds any more is not resurrected from the base. Without a base nothing is ever deleted, so the first run after install is a plain union. Ties (both sides changed the same thing) go to the account the sidebar showed last. The merged entry is written to both Local Storage keys, the database's size accounting is updated, and when the account the app will start on (`ccd-sync-owner`) now holds something its server row was not seen to hold, the helper sets the pending marker for it, so the app publishes the merged list to that account at its next start instead of pulling the old list over it. Each account is therefore updated on the server by starting the app on it once after a sync; that push is what makes the change survive the next relog. The config-file copy is then rewritten the way the app writes it (a raw splice: every byte outside that one value survives verbatim, the file is parse-validated before and after, the write is atomic, and a concurrent change by the app makes the sync skip and retry). The app holds the database's lock while it runs, so the helper can only get in when the app is closed; a locked database is reported as `groups deferred`, never as success. The flow is therefore: close the app, let a sync run (or run it yourself), start the app.
- **Scheduled tasks are merged three-way, and a task never fires twice.** These tasks can push to production, so the one property the merge is built around is that a task listed in several accounts still runs once. It is dependency-free PowerShell (`task-sync.ps1`), runs after the chat copies, and keeps its base in `tasks-base.json`: the last merged value of every task, and per account what that account's file held after the last sync. The rules:
  - **Union by id.** A task that exists in one account appears in all of them.
  - **Deletions only through the base.** A task is deleted everywhere when an account that held it at the last sync no longer does. The id is tombstoned (90 days), so a stale copy that turns up later is removed again, while a task recreated under the same id (a newer `createdAt`) counts as new. Without a base nothing is ever deleted, so the first run is a plain union.
  - **Run state is monotonic.** For the schedule the merge settles on, the newest `lastRunAt`, `lastScheduledFor` and `missedRunScanFloor` of any copy (or of the base) wins everywhere. A one-time task with a `lastRunAt` is disabled in every account, so no other account ever sees it due. A reschedule starts clean, as it does in the app.
  - **Edits, three-way.** The file has no modified timestamp, so each field (the schedule, `fireAt` and `cronExpression`, moves as one unit) is compared with what that account held at the last sync: the account that changed it wins; when several changed it, the account the app runs on or last ran on (`lastKnownAccountUuid`) wins, then the most recently written file.
  - **First-run rule.** For a task the base has never seen, the copy that is live (enabled, never run, recurring or with `fireAt` in the future) is taken over copies that are disabled, then the last-shown account, then the newest `createdAt`. A disabled copy with no `lastRunAt` is never read as a run. This covers a manual move: when tasks were recreated in the new account (same ids, new `createdAt`) and switched off in the old one, the first sync keeps the live copies enabled and enables the old account's copies too, instead of reading the old `enabled: false` as the newest edit and switching the live ones off. From the second run on a disable is an ordinary edit and propagates.
  - **Holds near `fireAt`.** A one-time task that is due within 15 minutes (or overdue) and has not run is enabled in exactly one account, the claimant: while the app runs, the account it runs on if that copy is live (otherwise the previous claimant); while it is closed, the account it will start on. Every other copy is written disabled until the task has run (then all copies carry the run) or is rescheduled further out (then all are live again). This closes the window in which the account that fires the task and the next account the app switches to would both see it due.
  - **Per-file state stays per file.** `runRetries` is never copied (it would make a second account retry the run), and the `*Stamped` flags are never set on a file that lacks them (that would switch off the app's own protective stamp for tasks brought in). `recordedSkips` is a union, deduplicated and pruned to 7 days as the app does. `notifySessionId` is kept in an account only if that chat exists there, which the chat stage has just ensured; otherwise it is dropped.
  - **Never the running account.** While the app runs, the file of the account it runs on is read but never written; the other accounts' files are updated. That account catches up after the app closes or switches away. When the app runs and `lastKnownAccountUuid` cannot be read, nothing is written. A file that is locked or does not parse stops the whole task stage for that run, and every write is atomic (temp sibling, parse-verified, and skipped if the app rewrote the file since it was read).
  - **Backup-first.** Every file about to be replaced is copied into `%LOCALAPPDATA%\ClaudeChatSync\tasks-backup-<stamp>\` first (five kept).
- **Backup-first, everywhere.** Before the helper opens the database for a write it copies the whole LevelDB directory into `%LOCALAPPDATA%\ClaudeChatSync\leveldb-backup-<stamp>\` (five kept); before it touches the config it copies that too (`config-backup-<stamp>.json`, five kept).
- **A fresh account is seeded.** A newly added account's empty workspace folder receives the shared list on the next run, before its first chat. An empty workspace is never treated as deletion evidence, and an account that held chats last run but is suddenly empty is **frozen**: recorded persistently (`frozen.txt`, survives reinstalls), excluded from seeding and deletion evidence while the rest of the sync continues. It thaws automatically when it gains a chat again (it is then reseeded; its pre-freeze clear-out is never applied as deletions) or explicitly via `-Unfreeze '<account>/<org>'`. An account that is not empty but lacks half or more of the synced chats (and at least two) is checked against the `deleted_<id>` files the app writes for every chat a user deletes: without them the account lost its list, so the chats are seeded back into it and deleted nowhere.
- **The data roots are discovered, not assumed.** Every run checks `%LOCALAPPDATA%\Claude-Data\claude_<id>` (the 3.x Store build, matched case-insensitively: the folder is lowercase `claude_` while the package family is `Claude_`), `%APPDATA%\Claude`, `%LOCALAPPDATA%\Claude-3p` (the migration target present in current app builds), and the 2.x packaged app's own mirror of Roaming at `%LOCALAPPDATA%\Packages\Claude_<id>\LocalCache\Roaming\Claude`. That mirror is where a 2.x MSIX install puts everything when the machine never had a real `%APPDATA%\Claude` to write into: the package turns on write virtualization and does not exempt Roaming, so on those machines the familiar path simply does not exist. When 3.x moves the data out, it leaves a `.user-data-left.claude_<id>` file in each old root; a root with that marker is never treated as live, even if it still holds files, so the tool works in Claude-Data and never repopulates the folder the app left. Claude-Data is not virtualized, so only the real folder counts and a package's `LocalCache\Local` copy of it is ignored. When more than one root holds accounts, only the most recently active is synced (a tie goes to Claude-Data), so a mid-migration abandoned root is never repopulated. A run that finds no root at all names the places it looked.
- **Every run writes a heartbeat** to `%LOCALAPPDATA%\ClaudeChatSync\sync-log.txt` (rolling, last 1000 lines), ending in the group stage's state, `groups updated | unchanged | mirrored | deferred | would-update | off | error`, and the task stage's, `tasks updated | unchanged | deferred | would-update | error` (`deferred`: something is waiting for the app to close or switch account, or a file was locked). A silently dead sync is therefore distinguishable from a quiet one. `sync-claude-sessions.ps1 -Status` prints roots, targets, group-sync and task-sync state, the log path and the last heartbeats.
- **Concurrent runs are serialized** by a lock file (scheduled task + manual run can't interleave, even across logon sessions), and the task is registered battery-safe and reboot-safe. Task Scheduler defaults would silently stop it on both counts: see the Microsoft docs on [battery conditions](https://learn.microsoft.com/en-us/windows/win32/taskschd/tasksettings-disallowstartifonbatteries) and [missed-start behavior](https://learn.microsoft.com/en-us/troubleshoot/windows-server/system-management-components/scheduled-task-not-run-upon-reboot-machine-off).

The app reads the sessions folder **at startup** (it does not watch it live), so the flow is: switch account, app starts, your full list is there. Groups need the app closed for one sync (see above).

### Do not run or inspect this from inside the Claude desktop app

A Claude Code session started by the desktop app is an MSIX-packaged process, and the shells it spawns get MSIX file-system virtualization: their writes under `%LOCALAPPDATA%` are redirected into `%LOCALAPPDATA%\Packages\Claude_<id>\LocalCache\Local\...`, and their reads show a merged view in which those redirected files shadow the real ones. An `install.ps1` run from such a session installs into that shadow (the scheduled task never runs it), and from then on every look from inside the app shows the shadow's stale script and dead log while the real task keeps running fine underneath. Nothing in the process identity APIs reports this, so the tool probes for it: it writes a file into its state directory and checks whether a package mirror shows it. The engine refuses to run when it sees a shadow (exit code 2, with the real path printed), `-Status` says so in red, and `install.ps1`/`uninstall.ps1` refuse too; an install from a normal terminal moves any stale shadow aside.

## Install

```powershell
git clone https://github.com/RasmusKD/claude-desktop-session-sync
cd claude-desktop-session-sync
powershell -ExecutionPolicy Bypass -File install.ps1
```

(No git? Download the ZIP from GitHub, extract it, and run the last line from the extracted folder. Use a normal terminal, not a Claude Code session inside the desktop app; see above.)

The installer copies the engine (`sync-claude-sessions.ps1`, `common.ps1`, `task-sync.ps1`, `group-sync\`) to `%LOCALAPPDATA%\ClaudeChatSync\` and registers the task against that copy, so the repo clone stays a repo and `git pull` can never silently change what the scheduled task executes. No admin rights required (per-user task). It refuses to replace a scheduled task it doesn't recognize as its own, and it verifies the first run by checking for a fresh heartbeat, not by trusting exit codes.

**Group sync needs Node.js** (18 or newer, [nodejs.org](https://nodejs.org)) on `PATH`: the installer runs `npm ci` in the installed `group-sync\` folder to fetch its one dependency (`classic-level`, pinned in `package-lock.json`, prebuilt for Windows x64, no compiler needed). Without Node.js the chat list still syncs and the heartbeat ends in `groups off`; install Node.js and re-run `install.ps1` to enable it. The trade taken: the chat sync stays dependency-free (Windows PowerShell 5.1 only), and the one feature that needs a real database engine pays for one npm package instead of a hand-rolled LevelDB writer that could corrupt the app's storage.

Preview what a sync would do without touching anything (groups included, reported as `groups would-update` when a merge is pending):

```powershell
powershell -File "$env:LOCALAPPDATA\ClaudeChatSync\sync-claude-sessions.ps1" -WhatIf
```

## Uninstall

```powershell
powershell -ExecutionPolicy Bypass -File uninstall.ps1
```

Stops and removes the task and the installed files, and tells you exactly what stays behind (backups, config copies, Local Storage snapshots, scheduled-task file snapshots, the deletion stash, the freeze list). Your chat files and the app's Local Storage are left exactly as they are. `uninstall.ps1 -Purge` deletes the kept data too.

## What this does NOT do

- **Regular claude.ai ("Home") conversations are not synced.** Those are stored server-side in each Claude account; the desktop app only displays them from the cloud. There is no local file to mirror, so no local tool can share them across accounts. Only Claude Code sessions have local files.
- **Connectors / MCP OAuth grants are not shared.** Those are bound to each Claude account server-side; no local tool can move them. Authorize connectors once per account.
- **Usage/quota is per account and stays per account.** This tool only mirrors local chat-list metadata; nothing server-side is touched or circumvented.
- **CLI history is out of scope.** The CLI (`claude --resume`) already reads its transcripts account-agnostically.

## Limitations

- Chats created less than ~5 minutes before an account switch may not have synced yet. Run the sync script manually before switching, or restart the app a few minutes later.
- Groups only merge while the app is closed (the app holds the database lock). Group changes made on one account become visible on the other after: close the app, one sync, start the app. While the app runs every heartbeat says `groups deferred`; that is expected.
- Scheduled-task changes reach the account the app is running on only after the app closes or switches away from it (its file is never written while it runs). A recurring task that ran on one account less than one sync interval (~5 minutes) before you switch to another may be caught up once more there, because the run has not reached that account's file yet; one-time tasks are covered by the hold near `fireAt`, provided a sync ran in the 15 minutes before it. A one-time task whose claimant you switch away from before it fires waits until the app is closed for one sync and started again (it is then claimed by the account the app starts on); it is delayed, never doubled.
- The helper holds the database lock for a fraction of a second. Starting the app inside that window would make the app find its storage locked; the process pre-check makes this a startup-race of milliseconds, not something the schedule can hit while the app is already running.
- A chat deletion wins over an edit made to the same chat on another account since the last sync (the deletion propagates; the healthiest, newest surviving copy is what lands in the `deleted\` stash). Likewise a group deleted on one account wins over a rename of the same group on the other.
- Emptying an account entirely freezes it out of the sync (see above); it stays frozen until it gains a chat again or you run `-Unfreeze`. This is deliberate, because both mass-reseed and mass-delete are wrong guesses about what you meant.
- Two timestamps within 2 seconds of each other count as equal (filesystem granularity); with equal sizes such copies are treated as identical.
- Persistent failure states escalate to marker files in the state dir (`GROUP-SYNC-BROKEN.txt` after three failed group runs, `SYNC-LOCK-STUCK.txt`); `-Status` prints them in red. `-Restore list` shows the deletion stash.
- `-RootsOverride`, `-ConfigPathOverride`, `-StateDirOverride`, `-LevelDbPathOverride`, `-GroupHelperOverride`, `-PackagesRootOverride`, `-AppConfigOverride` and `-AppStateOverride` exist for the test suite and are unsupported for any other use. A run with `-RootsOverride` never touches the real Local Storage or config unless the matching override is given too.
- The app must be restarted to reflect changes made while it was open (startup-read, no live watch).
- Windows only. The scheduled task runs on Windows PowerShell 5.1 (the built-in `powershell.exe`, present on every Windows machine); group sync additionally needs Node.js. The scripts are also verified against PowerShell 7 (test suite passes on both 5.1 and 7.6), so you can run or test them under `pwsh` too.
- This relies on **undocumented internals** of the Claude desktop app (folder layout and Local Storage keys observed in 1.46388.4; the config-file location of groups observed in 1.24012.x is gone). Any update may change the storage format or location and break the sync; the app has [changed this layout before](https://github.com/anthropics/claude-code/issues/29373). The failure mode is a no-op, and you can see it: the heartbeat line will report 0 roots, 1 workspace, or `groups off`/`groups error`.

## Safety notes

- Local file operations only. No network access after `npm ci` at install time; nothing is sent anywhere.
- **This tool deletes files by design** (that is what deletion propagation is), with three nets: the pre-deletion stash in `deleted\` (30 days), the install/upgrade backup zips, and the 7-day manifest trust window. It also keeps up to five rotating backups of `claude_desktop_config.json` and five snapshots of the app's Local Storage database in `%LOCALAPPDATA%\ClaudeChatSync\`; the config can contain MCP server definitions, which sometimes hold API keys, and the Local Storage holds the app's per-account browser state, so treat that folder as sensitive and delete it on uninstall if you don't want the copies.
- **Policy note for managed devices:** this tool copies chat metadata between accounts on your machine, including from a work account's folder to a personal account's folder. Under many employer acceptable-use/DLP policies that counts as moving corporate data, even though nothing leaves the device. Check your employer's policy before using it on a managed device.
- Not affiliated with or endorsed by Anthropic. Use at your own risk.

## Tests

```powershell
cd group-sync; npm ci; cd ..    # once, for the group-sync tests (skipped with a warning without it)
Invoke-Pester -Path tests       # requires Pester 5+
```

The suite runs the engine against fixture trees and fixture Local Storage databases (built by `tests\leveldb-fixture.mjs` with the same LevelDB library): cross-account propagation, fresh-account seeding, damaged-never-beats-healthy (and healing), locked-destination protection, multi-workspace device skip, deletion propagation with its fresh-account guard, the three-way group merge (propagation, deletion plus rename, first-run union, a wiped scope as seed target), the app-holds-the-lock refusal, the scheduled-task merge (union, a one-time run reaching every copy with and without a base, deletion with and without a base, recurring run state, concurrent edits and the tie rule, the first-run manual-move rule, the hold near `fireAt`, the running-app and locked-file deferrals, per-file state, byte-exact round trips), config-mirror byte fidelity with BOM and decoy anchors, data-root discovery (the 2.x and 3.x layouts, the moved-root marker mid-move, an end-to-end run inside Claude-Data), the MSIX shadow refusal, and `-WhatIf` inertness. CI runs it on Windows PowerShell 5.1 and PowerShell 7, under invariant and tr-TR/th-TH cultures, and fails on skipped tests.

## License

MIT
