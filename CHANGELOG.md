# Changelog

What changed in each Trailboss release, newest first. Each section is also that release's notes on GitHub.

## 0.7.12 - 2026-12-25

### Added

- Memory: turn it on for a folder (`"memory": {"folders": [...]}`) and Trailboss keeps the facts of each finished turn there (commands and their results, files changed, commits; never what was said) and how each session ended. `trailboss mcp` is an MCP server for your agents, giving them `brief`, `read`, `note` and `replay` over memory, and `recall` of what was said in past sessions in the same repository (that one works with memory off too). `trailboss memory brief`, `read` and `replay` show you what's kept, and `memory vouch`, `overturn`, `promote` and `demote` let you judge a finding; each shows it first and records nothing without `--yes`. See the Memory page of the guide.
- `watch --on <event>[,<event>...] -- <command> [args...]` runs your own command once per matching event, with the event's JSON on its stdin: never through a shell, one run at a time (an event arriving while one still runs is skipped, and said so), each stopped after 30 seconds. Each run and skip is a line in `trailboss actions`.
- `doctor` names each repository agents worked in lately that gives them no way to check their own work (a test or build command, a `verify` skill, or a check in the config), as `verify:<folder>`, with the fix; the `start` plan says the same. The config takes `"checks": {"<folder>": "<command>"}` for a folder's own check.
- `doctor` says which risky agent settings are new since its last run (a new allow-everything rule, a permission check newly skipped, an MCP server newly unpinned) and which went away, as `settings-changes`.
- `events` and `watch --json`: an `ended` event carries the agent's `session`, `cwd` and `last_status`, and every event says in `host_notifies` whether the terminal app the agent runs in (Herdr, tuios) notifies about its own agents.
- `send` doesn't type into a tmux pane you typed in within the last few seconds, even when nothing shows in the agent's input box yet: it skips it, saying `you were just typing there`.

### Fixed

- `sessions` is fast with many sessions: with tens of thousands it took many seconds, now well under one.
- `checkpoint save` (and automatic checkpoints) could miss an edit to a tracked file that kept its size right after a `git add` or commit, so restoring that checkpoint brought back the old content.
- tmux: terminals are found under a non-UTF-8 locale (`LC_ALL=C`, cron, some ssh logins), and names with non-ASCII characters show correctly.
- `watch --desktop` no longer notifies twice about agents in tuios terminals, which tuios notifies about itself; `--all` includes them.
- tuios: a named server is found with `TUIOS_SERVER` set to its name, and tuios is found when `XDG_RUNTIME_DIR` isn't set. On macOS a tuios socket owned by someone else is refused.
- pi's `/fork`, `/clone` and `--fork` sessions are sessions of their own: `sessions` lists them, their own usage and cost is theirs, and deleting the original keeps them. The index is rebuilt once on upgrade.
- An agent started with `trailboss start` keeps its label when `resume` brings it back in its tmux pane after a reboot with tmux-resurrect.

## 0.7.11 - 2026-12-23

### Added

- `send --to` chooses agents by kind, need, folder or group: `agent:codex`, `needs:you`, `folder:api` (a folder from `trailboss folders`, subfolders included) and `group:<name>` (a list of selectors you name in the config's `groups`), as well as a terminal or `all`. Several in one `--to` (`'agent:codex folder:api'`) must all match. A folder or group that doesn't exist is an error, and nothing is typed.
- Spend alerts can warn before a limit: set `alerts.warn_at` (for example `0.8`) and each session, folder or day limit sends one `spend_alert` with `level` `warn` at that share of it, before the one with `level` `limit` at the limit. `live` rows show the warning in `alert`.
- An agent definition's `permission` (`read-only`, `ask`, `auto`) now works for Codex, Gemini CLI and Copilot CLI too, and `read-only` for opencode and pi. A mode an agent can't express is refused when the definition is loaded.
- `doctor` says when the newest entries in the actions record, or the whole record, are gone, not only when a line inside it was edited or removed.

### Changed

- A definition with `permission` is refused when its `args` have a flag that would override it, such as Claude Code's `--dangerously-skip-permissions`. Remove the flag or the `permission` field, then run `trailboss agents check`.
- `quota` and `statusline` share Claude's latest figures, so together they ask Claude's usage endpoint less often. The status line shows the same 5-hour figure as `quota`.

### Fixed

- When Claude's usage endpoint refuses a request (rate limited) or can't be reached, `quota` shows its recent figures, with their age and the error in `note`, instead of only the error, and the status line keeps its 5-hour figure.
- `live` finds sessions of older Gemini CLI versions, with their status, turn and what they need from you.
- opencode sessions kept in its older database format get their turns and why they're waiting on you, and a working opencode agent's `status_since` is when its turn started.
- Gemini CLI and opencode agents that hit the same error, or make the same call with the same answer, again and again now need you, as other agents already did.
- A retry time given as a date and time ("try again at Oct 3rd, 2026 3:04 PM") is read, and a Claude Code API error reporting a 429 counts as a rate limit.
- Spend alerts no longer keep a session's crossing after the session is gone without `trailboss delete`.
- The serve protocol says which mistakes answer `400` and which `500`, as the server does.

## 0.7.10 - 2026-12-15

### Added

- `resume` forgets sessions that can never come back, instead of listing them at every start: one whose folder was removed, one whose conversation was never saved, and any lost more than 14 days ago. Each is reported once as `forgotten`, with why; `--dry-run` says `would forget`. A folder on a drive that isn't mounted yet is kept for the 14 days. `resume --forget <where>` forgets one by hand, showing which without `--yes`.
- `version --json` prints `token_file`, where `trailboss serve` keeps its token for the default index (or the one `--db` names), without starting a server, so a frontend can find a running server's token.
- The serve protocol states the longest a followed `/events` connection goes without sending anything (15 seconds), so a frontend can tell a quiet server from a dropped connection.

### Changed

- The license is now the PolyForm Strict License 1.0.0 with additional permissions (`LICENSE.md`, `PERMISSIONS.md`): free for personal use, learning, teaching and evaluation, and for a company's internal business operations, including contractors working for it; no distributing or modifying it. `NOTICE.md` holds the notices. Releases already out keep the terms they came with.
- The specification's `quota` and `stats` schemas allow the nulls those commands print, `usage`'s schema says what `key` holds for each `--by`, and `quota`'s documents `limit_in`, `limit_in_s` and `credits`. No output changes.

### Removed

- `trailboss task`, `team`, `until`, `queue`, `branch` and `report`, and `send --queue` and `start --role`, are no longer in this release: each says so and does nothing. `serve` answers `/task` and `/queue` with `404`. Tasks, teams and loops you made with an earlier release are left as they are.

### Fixed

- A session whose folder was removed while it ran could never be matched to that folder again.
- After a reboot, `resume --auto` no longer leaves out terminals whose shell is still starting up: it waits for them, and any still not ready are listed as not resumed.

## 0.7.9 - 2026-11-21

### Added

- `trailboss actions` lists what Trailboss itself did, newest first: every agent it started, message it typed, merge, removal, stop, restore, delete and resume, on your command or on its own, with the command or trigger, the session, terminal, task or team, and how it went (never what was typed). An edit to the record doesn't go unnoticed: `doctor` names the line it breaks. `--since` and `-n` narrow it.
- `trailboss doctor` points out agent settings that make a run riskier than it looks, each with its fix: permission checks skipped by default (Claude Code's `bypassPermissions`, Codex never asking with the sandbox off), allow rules that cover every shell command or every file, and MCP servers started from a package with no pinned version (`npx pkg`, `npx pkg@latest`, `uvx pkg`). It covers Claude Code, Codex, Gemini CLI, Copilot CLI and opencode and changes nothing; each line names the file and the rule only, never a server's arguments or environment
- A task keeps the version of its agent definition it was added with: `task show` shows its source and hash, and the reviewer's. A queued task whose definition changed since `task add` doesn't start: it stays queued, `task ls` and `task show` say why, and `task definition <n> --accept --yes` has it start with the new version; one whose definition is gone waits too, rather than failing

## 0.7.8 - 2026-11-21

### Added

- A budget per task: `task add --budget <usd>` (or the config's `tasks.budget`) counts what its agent and reviewers spend; over it the task is marked in `task ls`, `task show` and its agent's `live` row, a `spend_alert` is announced once, and its automatic reviewer and the tasks queued `--after` it wait until you raise it or clear it with `task budget`. Nothing is typed into the agent or stopped
- `trailboss statusline` prints one short line for Claude Code's status line, tmux's status bar or a shell prompt: how many agents need you and the first one's terminal, today's cost, and Claude's 5-hour window's use and pace; `--json` gives the same parts. It's cheap to run often; `--no-quota` leaves the quota out.
- `trailboss live`, `task ls` and `task show` say when two open task branches or running agents in one repository change the same lines (`clash`, naming the other and the files), or the same files in other lines (a weaker note); `events` and `watch` announce a clash once, and again when its files change. Read-only: nothing is stopped or changed.
- `trailboss serve` streams what `trailboss events` reports: `GET /events` sends each event as it's found, then the full `live` rows, as server-sent events. A client that reconnects with its last event's id gets what it missed. While a client follows, the server also does what `trailboss watch` does (typing queued messages, starting queued tasks, spend alerts, automatic checkpoints), never twice for the same change; with none following, it does none of that.

## 0.7.7 - 2026-11-19

### Added

- `trailboss live` says when an agent seems to spin rather than work, and puts it under needs you on the board even while it works: repeating an error or a call, announcing work without doing it, waiting on a sub-agent that has gone quiet, or an `until` check that keeps failing. Each is a `needs` reason with its own `needs_kind`, and `events` and `watch` announce it once as `needs_you`. Nothing is typed into the agent. Claude Code, Codex, pi and Copilot CLI for now.
- `trailboss serve` runs a local server for frontends on `127.0.0.1` (`--port`, default 7420): `GET /live`, `/live/board`, `/sessions`, `/search`, `/thread/<session>`, `/recap`, `/usage`, `/quota`, `/plans`, `/insights`, `/stats`, `/task`, `/queue`, `/doctor` and `/version` answer exactly what each command prints with `--json`, taking its flags as query options. Every request needs the token made on the first start (shown once, as a URL), and requests from other web pages are refused. It only reads, and keeps the index current on its own.
- Teams: `trailboss team start <team> --task "…"` shows a plan (the lead, each role's agent definition, how many of each may start, the folder, a dollar and hour cap and an estimated cost); with `--yes` it starts the lead alone, which starts the members within that plan with `task add --role`, `task review --role` or `start --role`. A start outside the plan (an unlisted role or definition, past a role's count, outside the team's folder, after the cap) is refused, as is any start by a member. Teams come from a repository's `.trailboss/teams/` (started once trusted with `team trust`), `~/.config/trailboss/teams/` or the built-in `build` and `investigate`; `team ls` and `team show` list them.
- `trailboss team status` shows the teams you started, each member's state and cost, and the cost against the cap; at the cap no more members start. `trailboss team stop <n> --yes` stops a team: no more members start, its tasks that haven't started are taken back, and the members still open are named for you to close; their work stays for `task accept` or `task rm`.
- `task add`, `task review` and `start` take `--role`, for a team's lead; their `--json` rows add `team` and `role` when it's given.

### Fixed

- `trailboss live` finds the session of a running Claude Code agent when the config's Claude Code root is outside `~/.claude`.

## 0.7.6 - 2026-11-15

### Added

- `trailboss live --board` groups the agents by state: needs you (with what each waits for), working, done, idle, failed, stopped. Agents long at rest fold into one "+N at rest" line (`--all` shows them), and sub-agents at work sit under their agent's row. `--json` gives `{groups, folded, settled}`.
- `trailboss live --settle <terminal|session>` takes an agent off the board until it needs you again (a question, an approval, an error, a finished turn, a message typed into it, or it exits); `--unsettle` brings it back. `live --quiet` marks a background worker: its finished turns and questions don't show on the board or in `events` and `watch`, but approvals and errors still do; `--unquiet` undoes it. `live --json` rows add `settled` and `quiet`.
- `trailboss branch <AGENT:ID> --worktree` runs the fork in a new git worktree of its own on a new branch `branch/<n>-<slug>`, kept as task N, so `task ls`, `task show`, `task review`, `task report`, `task accept` and `task rm` work on it. It starts from the checkpoint saved as turn N (`--at`, else the last turn) ended, with that turn's files left uncommitted in the worktree, else from the folder's HEAD, which the plan says. Without `--worktree`, the plan suggests it when the session has uncommitted changes in its folder. `branch --json` adds `task`, `worktree`, `branch`, `base`, `start`, `ignore` and `mid_edit`; `task ls` and `task show` add `from_branch`.
- `trailboss task add --queue` queues a task instead of starting it: nothing is made for it (no worktree, branch or agent) until `events`, `watch` or the Herdr block, while running, finds room for it and starts it. Set `tasks.max_parallel` in the config to queue every new task once that many task agents are working, and `tasks.max_load_pct` to hold queued tasks while the agents use that much of the machine's CPU. `task ls` shows them as `queued`; `task rm` takes one back. `--json` rows add `queued`, `after`, `at_ms` and `auto_review`.
- `trailboss task add --after <n>` starts a task once task n is accepted, off the branch with its work merged; it's dropped if task n is removed. `--at <time>` (`HH:MM`, or a date and time like `2026-11-20T09:00`) starts it once that time has come.
- `trailboss task add --auto-review` (or `tasks.auto_review: true` in the config, for reviewed tasks) starts a task's reviewer on its own, while `events`, `watch` or the Herdr block runs, once its agent comes to rest with commits no reviewer has seen yet: once per commit, as `task review <n> --yes` would.

### Changed

- Spend alerts: a session's crossing is never announced twice; the day limit (`alerts.day_usd`) is announced only as a `spend_alert` event and no longer marks every `trailboss live` row.
- `trailboss task show`'s evidence dates an `until` loop by when its last check ran, not when the loop ended, and marks a failure from before the branch's latest commit as stale too, not only a pass.

## 0.7.5 - 2026-11-15

### Added

- `trailboss task show` has an Evidence section: the latest run of each test or build the task's agent ran, with whether it passed and when, newest first, and the `until` loops that ended on it in the last 30 days. A pass from before the branch's latest commit is marked as such. `--json` adds `evidence`. `until` now remembers how each loop ended for this.
- `trailboss task add --brief-template <name>` puts each brief in a template from the repository's `.trailboss/briefs/<name>.md`, where it says `{{brief}}`, the rest (a folder's standing rules) copied as is; the plan shows the brief as the agent gets it. A template is text: nothing in it runs. `trailboss task templates` lists them. `task add --json` rows add `template` and `brief`.
- `trailboss send --queue --wait --yes` stays in the foreground until the messages it queued are typed, looking at the agents as `watch` does, so they go even with no `events`, `watch` or Herdr block running. It prints each delivery as it happens and stops when all are typed or taken back with `queue rm`, or after `--timeout` (default `30m`; what's left stays queued). It exits 1 unless every message was typed. `--json` adds `outcome` and `outcome_detail` to each queued row.
- Spend alerts: set `alerts.session_usd` (a session's cost), `alerts.folder_usd` (a folder's spend today) or `alerts.day_usd` (all spend today) in the config. A `trailboss live` row over one shows it (`--json` adds `alert`: which limit, what was spent and the limit), and `trailboss events` and `watch` announce each crossing once as a `spend_alert` event, again only on a new day or once the limit is raised and crossed again. None is set by default.
- `trailboss agents new <name> --kind <kind>` writes an agent definition file, in your definitions folder or with `--repo` in the repository's `.trailboss/agents/` (which still needs `agents trust`); without `--yes` it shows the file, and it never overwrites one.
- `trailboss agents check` lists every definition with its problem and exits 1 when one has one; `doctor` has a `definitions` check.
- A definition's `permission` (`read-only`, `ask` or `auto`) sets the agent's own permission flags; for now Claude Code only.
- Built-in read-only starter definitions: `investigate`, `review` and `test`.

## 0.7.4 - 2026-11-15

### Added

- `trailboss thread tag <AGENT:ID> <turn> <label>` labels the turn where a topic starts inside a session; `thread --tree` shows the label on that turn, and its `--json` nodes add `tag`. `--rm` takes a label off.
- `trailboss recap` also counts shell commands, tests and builds for Gemini CLI, Copilot CLI and opencode, with whether each test or build passed where the agent records it.
- `trailboss live --json` rows add `retry_at_ms` when an agent's turn ended on a rate limit that says when to try again (Claude Code, Codex, Gemini CLI, Copilot CLI, pi and opencode), and `trailboss until` now waits until then.
- `trailboss skill` prints a short guide for coding agents driving Trailboss: what it is, that every command has `--json`, which commands an agent may run on its own and which need your say-so, and where the fuller skills are (the trailboss-skills plugin). `--json` gives `{version, api, text}`.

### Fixed

- `trailboss live` finds the session of a running pi, Gemini CLI, Copilot CLI or opencode in the folders the config sets for that source (`roots`), not only the default ones, so its row no longer shows without a session.
- `trailboss live --unpin` takes either the terminal or the session of a pinned row, whichever was used to pin it, so one call unpins it. What `--pin` and `--unpin` print, and when `--pin` fails, is now written down in the help and the `live` JSON schema.
- `trailboss thread --tree` shows pi's `/fork` and `/clone` as `forked`, hanging from the turn they copied up to, instead of as sub-agents.
- Sub-agents that older Claude Code versions kept inside the session show in `thread --tree` as sub-agents of that session, and `search` finds what they said. What they spent still counts once, toward the session. The index is rebuilt once on upgrade.

## 0.7.3 - 2026-11-15

### Added

- `trailboss live` says which sessions finished a turn you haven't seen: one that ended after you last marked the session seen and after your last prompt to it (replying means you saw it). The table shows a badge; `--json` adds `unread`, `unread_turns` and `unread_since_ms`. Works for every agent, with no hooks to install.
- `trailboss seen <AGENT:ID | TERMINAL>` marks a session seen now; `--unread` marks its latest finished turn unread again. `--json` gives the session, when it was marked and whether it's unread.
- `trailboss recap [<AGENT:ID | TERMINAL>] [--since 30m | 2h | ISO time]` says what a session did while you were away, in one line: "api while you were away (42m): 3 turns, 6 files, 11 commands, cargo test passed, at prompt", then the last thing it said, its model, context and cost. Without a session, every session with unread turns. Shell commands, tests and builds are counted for Claude Code, Codex and pi. `--json` gives each recap with its counts and checks.
- `trailboss live` shows on a session's row how many branches and agents started from it (`branch`, `start`, ended ones included) have a turn you haven't seen; `--json` adds `branches_unread`.
- `trailboss sweep --json` task rows add `notes` (the task's review has written its notes) and `notes_current` (they're for the branch's latest commit, so `task report` would send them).

### Fixed

- `trailboss report <AGENT:ID>` works for a branch (or a `start` agent) whose terminal was closed, for 14 days after it closed, as long as the session it was started from is still running; `sweep` keeps showing such an agent with its session. Its label still never shows on a new terminal at the same place.

## 0.7.2 - 2026-11-15

### Added

- `trailboss until log <loop> [--follow]` prints a detached loop's log, taking the loop as `until stop` does (its id, session or terminal), also once the loop has ended. The log is printed as the loop wrote it: its `--json` lines when it was started with `--json`, otherwise its text lines. `--follow` keeps printing until the loop ends.
- `trailboss report <AGENT:ID> --yes` reports a branch back: the last reply of a session started with `branch` (or `start`) is queued for the session it was started from, after a line saying where it came from, and typed once that session is at rest and in front, with no draft of yours in its input box (see `trailboss queue`; `queue rm` takes it back). Without `--yes` it shows the exact text and queues nothing. Refused when the session has no recorded parent, nothing to report, or its parent has ended. `--json` gives what's queued.
- `trailboss task report <n> --yes` sends a task's latest review notes to the task's agent the same way, after a line saying they're review notes for it to weigh. Refused without notes, or when the notes are for an older commit than the branch's latest (run `task review` again).

### Fixed

- `trailboss task show` on a task you accepted lists the commits and files it merged, instead of reporting them unknown once its branch is deleted; `--json` adds `merged` (the commits before and after the merge). Tasks accepted before this release still show them as unknown.
- `trailboss thread` and `thread --tree` leave out a sub-agent's prompts and replies that older Claude Code versions kept inside the session; before, they showed as the session's turns. What the sub-agent spent still counts toward the turn that started it. The index is rebuilt once on upgrade.
- `trailboss thread --tree` hangs two Claude Code forks made from the same point of a session from that session; before, one could show as forked from the other.
- Usage, cost and insights count the responses a Claude Code fork (or a resume into a new file) copied from its session once, toward that session, the one `thread --tree` shows it forked from; before, they could count toward the fork.

## 0.7.1 - 2026-11-14

### Added

- `trailboss branch <AGENT:ID> [--at <turn>] [--prompt "…" | --prompt-file F] [--name LABEL] --yes` asks a side question in a fork of a Claude Code session, leaving the session itself alone: the agent's own fork runs in a new host terminal in the session's folder, with your question as its first prompt (with `--at`, picking up from that turn). Without `--yes` it shows the plan and starts nothing. The fork shows in `live`, `resume`, `sweep` and `thread --tree` as started from the session. Other agents are refused until their CLIs offer a fork. `--json` gives the plan or what started.

### Fixed

- `trailboss thread --tree` hangs an agent Trailboss started (with `start`, `branch` or a task) from the turn that was running when it started it. A fork of a compacted session no longer hangs far up the tree.
- In Herdr, `trailboss start --name` and `trailboss branch` start the agent even when its label has spaces or capitals, or another live terminal has the same one: the terminal gets a name Herdr accepts (`claude branch` becomes `claude-branch`, then `claude-branch-2`); the label shown by `live` and `resume` stays as given.
- `trailboss thread --tree` finds a Claude Code fork of a compacted session and shows it as `forked`; a fork made with `trailboss branch` shows once, as a fork, hanging from the turn `--at` named when it was given.
- `trailboss thread` keeps every turn of a session that was forked; before, some could go missing. The index is rebuilt once on upgrade.

## 0.7.0 - 2026-11-14

### Added

- `trailboss sweep --json` rows add `host` and `terminal`, as `live` names them (null when unknown or the terminal is gone), so a frontend can focus a row's terminal directly, also a task's just started whose session isn't known yet.
- `trailboss sweep` looks up the PR, CI and review threads of the branch checked out where an agent `start` started runs, when it isn't the default branch, as it does for a task's branch; `folder` and `branch` are set for those agents.
- `trailboss live --json` rows add `started`: how many agents and tasks that row's session started directly, the first level of `trailboss sweep --parent` for it, so a frontend can offer a sweep only where there's something to sweep.
- `trailboss thread <AGENT:ID> --tree` shows the work around a session as a tree, one line per turn like `git log --graph`: its turns in order, with its Claude Code forks, sub-agents and the agents and tasks started from it each branching off the turn that was running when they started. Naming any session in the tree shows the whole tree. `--json` gives the nodes in drawing order, with each running session's state, host and terminal.
- `trailboss live --json` rows add `transcript`: the transcript file the agent's session writes, when known.

### Fixed

- `trailboss sweep` shows each agent's latest message, including turns finished since the last other Trailboss command, still writing nothing.
- `trailboss sweep` shows the session and last message of an agent `start` started that has ended, and counts every unresolved review thread on a PR, not only the first 100.
- Several Trailboss commands opening an index from an older version at once (the Herdr mod, hooks and a command of yours, say) no longer fail with "database is locked": each waits for the others, as it already did once the index was up to date.
- `trailboss sweep` shows the session of each ended agent `start` started as the one it ran, even with two of one kind started in one folder at about the same time.
- `trailboss sweep` shows the last message of a running agent whose session the index hasn't read yet.
- Two changes to folders or the config at the same time (the Herdr mod placing spaces while you run `trailboss folders`, say) both stay: neither is lost, and neither fails with "No such file or directory".
- Two `review --undo` or `checkpoint restore` runs at the same moment no longer overwrite each other's copies of replaced files; and two `until --detach` started at the same moment each get a log rather than the second failing.

## 0.6.0 - 2026-11-14

### Changed

- `trailboss until` says "no progress" when it stops on a stall, `send` no longer adds a note when it had to finish typing a message, and an automatic checkpoint that timed out is reported without its time limit.
- `trailboss task add`'s plan says where the agent definition comes from (a repository's file, yours, or built-in) and the command it will run, the brief shown as `<brief>`; `--agent`'s help says it takes a definition's name. `--json` rows add `source`, `path`, `argv` and `command`.

### Fixed

- A reviewed task no longer shows ready on notes for an older commit: notes count for the commit they reviewed, and once the task's agent commits again, `task ls` and `task show` say `reviewing` (the notes are for an older commit, and the command to review again) and `task accept` refuses it unless `--force`. Tasks reviewed before this keep going by their notes alone. `--json`: `task review` adds `commit`, `task show`'s `reviewer` adds `commit` and `stale`.
- `trailboss sweep` changes nothing on disk: it no longer updates Trailboss's own files as `live` does, and creates none when there are none yet. Its agents' titles and last messages are as of the last other Trailboss command (`live`, `task ls`, the Herdr mod).
- `trailboss live` lets go of pins saved by older versions once their agent won't come back, as it does for newer ones. One that names nothing it can find goes once every terminal host you have installed (Herdr, tmux, tuios) is running and none has it.
- On macOS, `trailboss until` kills a check that runs too long together with everything it started, and `until ls` lists the loops that run.

## 0.5.0 - 2026-11-13

### Added

- `trailboss sweep [--parent <session>]`: one table of the agents and tasks started from a session (default: the one it runs in) and their children, from `live`'s parent, `task add --parent` and `start --parent`: each one's state, its last turn's end, the first line of its agent's last message (from the local index, shown only to you), a task's branch and commits ahead, and for a task branch with a PR, the PR's state, CI, mergeable state, conflicts and unresolved review threads (bots' included) through `gh`. Without `gh`, or signed out, those fields are null with a note and the sweep goes on. Then what's next: the decisions only you can make first (answer an agent, accept a task, merge a PR, failing CI, conflicts, review threads), then what agents are doing on their own, and last, agents at rest that ask nothing. Sweep only reads. `--json` (`sweep` in the specification).
- Tasks: a fresh-eyes review before a task is ready. `trailboss task add --review` (or `"tasks": {"review": true}` in the config; `--no-review` for one command) makes a task whose agent comes to rest with commits `reviewing` rather than ready. `trailboss task review <n> [--agent <definition>] --yes` starts a second agent with none of the first one's context in a new terminal in the task's worktree, to review the task's changes against its brief and write notes, changing nothing. Once the notes are there, `task ls` says ready and `task show` prints them; until then `task accept` refuses unless `--force`. `task review` turns the task's review on. Nothing starts a reviewer on its own; send the notes back with `trailboss send`. `--json`: `task ls|show` add `review` and `notes`, `task show` adds `reviewer`, `task add` adds `review`; `task review` has its own (`task-review`).
- `trailboss task add` and `trailboss doctor` say when the task worktrees' folder is inside the repository and not ignored, so your checkout lists it as untracked, and give the line to add to `.gitignore` or `.git/info/exclude` (Trailboss writes neither). `task add --json` rows add `ignore`.
- `trailboss start <definition> [--task "<brief>" | --task-file F] [--in DIR] [--name LABEL] [--parent <session>] --yes`: starts one agent from a definition (a repository's once trusted, yours, or a built-in kind) in a new Herdr or tmux terminal in a folder (default here), outside a task: no worktree, no branch. Without `--yes` it shows the plan: the definition and where it came from, the folder, the command (the brief as `<brief>`), the host and the parent. With no brief, the definition's rules alone are the first prompt (a single word is refused, as for a brief); with no rules either, there is no first prompt. Its label (`--name`, else the definition's name) names the terminal and is kept beside the index; `live` shows it (`label`, `definition`) and so does `resume` (`label`). `--json` (`start` in the specification).

### Fixed

- `trailboss live` lets go of pins whose agent won't come back: a session's once it's deleted from the index or hasn't run in a long time, a terminal's once its host runs and no longer lists it. A host that isn't running, or a source that's off, drops nothing.
- A label `trailboss start` kept no longer shows on a later terminal that gets the same address (tmux reuses pane addresses quickly), even when its host lists no other.
- `trailboss live` gives a working agent nobody looked at since its turn began a `status_since`: the time of the prompt that started the turn (Claude Code, Codex, pi, Gemini CLI, Copilot CLI), instead of null.

## 0.4.0 - 2026-11-12

### Added

- `trailboss agents trust <name> [--folder DIR] --yes`: a repository's agent definition (`.trailboss/agents/`) is started by `task add` only once you've trusted it, as its file is now; a change to the file needs trusting again. `task add` refuses an untrusted one, naming the file and the command it would run. Without `--yes`, `trust` shows what it would trust. Trust is kept beside the index, readable by you only. Yours and the built-in ones need none. `agents ls|show` say each one's `trust` (trusted, new, changed) and what it `shadows` (a repository's `claude.json` replaces the built-in claude).
- `trailboss live` says how hard each agent's processes work: `cpu_pct`, `rss_bytes` and `procs`; the table shows `cpu` and `mem`. An agent that's quiet but still busy (a long build, a test run) is now `quiet_busy` instead of `stuck`. Linux only, like the rest of `live`.
- `trailboss live` lists the background jobs each agent left running (`background: [{kind, label, since}]`): Claude Code's background shells (including ones you sent to the background) and monitors, and Codex's processes still running after their turn ended. The table shows `jobs` ("2 shells"). Read-only: nothing is stopped.
- `trailboss task show <n>`: the card to read before accepting a task: its state, the agent's last message (from the local index, shown only to you), the commits on its branch, each file changed with lines added and removed, a diff stat, the checks known to have run (`until` loops on it), and whether `task accept` would go through and why not. `--json` is one object (`task-show` in the specification).
- `trailboss task add` takes several briefs at once: repeat `--brief "<text>"` or `--brief-file F`, or give `--brief-file` a folder (its `.md` and `.txt` files, by name). Every worktree is made before any agent starts. A warning when two briefs, or a brief and an open task's in the same folder, name the same file; `--json` rows add `shares`. A start that fails takes its worktree and branch back and is a `failed` row.
- Task worktrees can go elsewhere: the config's `tasks.worktrees` (relative to the repository's top, e.g. `"../worktrees"` or `".worktrees"`, or absolute), or `task add --worktrees DIR` for one command; the default stays `worktrees/` beside the index. Never inside an agent's own folder.
- Agent definitions: `trailboss agents ls|show` lists the named recipes `task add --agent <name>` starts, from a repository's `.trailboss/agents/<name>.json`, your `~/.config/trailboss/agents/`, and one built in per agent kind (the first with a name wins). A definition sets the agent `kind`, `model`, `args` (from a list of allowed flags, each with its values) and `rules` put before the brief; a broken one is listed with its problem and refused. `--json` for both.
- `trailboss send --queue --yes` and `trailboss queue` say when nothing has looked at the agents lately (no `trailboss events`, `watch` or Herdr block running), since queued messages wait until one runs; `--json` rows add `nothing_looking`.
- `trailboss live` says which model each agent runs (`model`), the effort it runs at where the agent sets one (`effort`), and how full its context window is (`context_tokens`, `context_window`, `context_pct`; the price table adds `max_input_tokens`). Null where the agent doesn't say. The table shows `model`, `effort` and `context`.
- `trailboss live` says when each agent entered its status (`status_since`), shows it in the table as `for` ("12m"), and lists agents that need you first, then done, working and the rest, with sub-agents under the agent that started them. `trailboss live --pin <terminal|session>` keeps an agent at the top (`pinned`), `--unpin` lets it go. The JSON keeps its order.
- `trailboss task add "<brief>" [--brief-file F] [--agent claude|codex|gemini|copilot|opencode|pi] [--folder DIR] [--parent <session>] --yes`: start an agent on a brief in its own git worktree, on a new branch `work/<n>-<slug>` off the folder's current branch, in a new Herdr or tmux terminal (under the session it was added from, or `--parent`), the brief as its first prompt; your checkout isn't touched. Without `--yes`, shows the plan. `trailboss task ls`: each task's state (to do, working, needs you, ready, done), branch, commits ahead and files changed. `trailboss task accept <n> --yes` fast-forwards the branch it started from to the task's branch (refused if it can't, or the checkout has uncommitted changes), then removes the worktree and branch; `trailboss task rm <n> --yes` removes them, keeping unmerged commits and uncommitted changes unless `--force`. `--json` for all four.
- `trailboss live` gives Gemini CLI, Copilot CLI and opencode sessions `turn`, `turn_ended_ms`, `needs` and `needs_kind` so `events` reports their `turn_finished` and automatic checkpoints follow them. A Gemini CLI or Copilot CLI request for approval shows as the request ("Run: npm test") and makes the agent's status `waiting`. A Codex command asking to leave the sandbox reads "Run unsandboxed: …". A turn that ended on a question shows it, with the new `needs_kind` `reply`.
- `trailboss until <session> -- <check…>`: keep one session going until its check passes. After each finished turn it runs the check in the session's folder; on a failure it types the check's last lines into the session, asking it to keep going. Stops on a pass, at 10 rounds, $5 or 2 hours (`--max-rounds`, `--max-cost`, `--max-hours`), when it stops making progress, or when the session ends; waits for the reset when a Claude or Codex plan quota is used up. `--json`: one line per round.
- `trailboss until ls|pause|resume|stop`: list the `until` loops running on this machine and steer them from any terminal, by loop id, session or terminal (or `all`). A paused loop runs no check and types nothing, and its time doesn't count toward `--max-hours`; resumed with the agent at rest, it checks at once. A second loop on the same session is refused. `--json` for all four.
- `trailboss until --check-timeout <minutes>` (default 10, never more than what's left of `--max-hours`): a check still running then is killed with everything it started and counts as a failed round; `--json` lines say `timed_out`.
- `trailboss until --detach`: run the loop in the background, so closing the terminal doesn't end it. Its lines go to a log beside the index; `until ls` (and the new `log` field in its `--json`) shows where, and `until pause|resume|stop` steer it as before.
- `trailboss doctor`: what's working and what isn't, one line each with the command that fixes it: the version and the version the installed Herdr mod needs, the index (schema, last updated), each source's folder, the Herdr mod's files, layout block and key bindings, tmux, and whether `gh` is signed in. Reads only; `--json`; exit code 1 when a check fails.
- `trailboss version` (`--json`: `{version, api}`), so frontends can check they work with the CLI they found. `api` goes up only when a `--json` field is renamed or removed.
- `trailboss folders`: a tree of folders, up to four levels deep, for a host's spaces. Spaces are filed by hand (`folders file`) or by rules matched against where they work and their machine (`billing`, `~/code/client-*`, `machine:vm-*`); the most specific rule wins and a hand-filing beats any rule. `folders place` says where each space goes (spaces from `--spaces` or stdin). Kept beside the index.
- Herdr: spaces with folders. The mod's `spaces` view is Herdr's spaces list with folders up to four deep: drag spaces and folders, rules, a folder menu, Show only this folder, and next / previous space following the list. `install.py --take-over-spaces` puts it in a layout.
- `trailboss thread AGENT:ID`: one session as a conversation, a turn per prompt with its reply, model, tokens, cost, time and tool-result count. A background task's report is marked `"from": "agent"`; slash commands are left out.
- Herdr: the thread pane (Alt+Shift+C in an agent's terminal): the conversation beside the terminal, by day, with search, the turn as Markdown, copy, copy code, and quote into the prompt. `install.py --update` now binds keys a newer mod added.
- `trailboss checkpoint save | list | diff AGENT:ID`: save a session's folder as a git commit under `refs/trailboss/checkpoints/`, without changing your index, `HEAD`, branches or stash, then list the checkpoints and see what each one changed. Nothing is pushed.
- `trailboss checkpoint restore AGENT:ID N`: shows which files putting the session's folder back as checkpoint N would write and remove; with `--yes`, saves a safety checkpoint first, keeps every file it replaces or removes in the undo stash, then restores. Ignored files, your index, `HEAD`, branches and stash are left alone; refused while the session is working, needs you, or shows no status (Codex, opencode or pi outside a host) and isn't known to have finished its turn, unless you add `--force` (the output then warns that the agent may still be writing).
- Automatic checkpoints: list folders under `"checkpoints": { "auto": ["~/code/shop"] }` in the config, and a checkpoint is saved whenever a session working there finishes a turn (while `trailboss events` or `watch` runs). Each save runs in the background, labelled with the turn's number only; a session keeps its newest 50. Off by default.
- `trailboss checkpoint prune [FOLDER] [--yes]`: drop the checkpoints of sessions that ran in a git worktree since removed; automatic saves do it too.
- `trailboss doctor` checks more: the Herdr mod's files against what its installer recorded, and the keys it recorded binding; whether each provider's quota sign-in is there, by the file's presence only, never reading it; each folder under `checkpoints.auto` (there, in a git work tree, not in an agent's own folder); and recent failed or timed-out automatic checkpoints, or nothing having looked lately so none are saved.
- Automatic checkpoints record each outcome (saved, unchanged, failed, timed out) beside the index, for `doctor`: the session, the folder and Trailboss's own error, never transcript text.
- [trailboss-specification](https://github.com/trailboss-ai/trailboss-specification): a JSON Schema and an example for every command's `--json` output, and the rules for how that output may change (`VERSIONING.md`). The CLI is tested against them.
- Herdr: the mod checks the CLI's version and offers **Install** / **Update** when it's missing or too old, downloading the release to `~/.local/bin` only on that click; the dashboard offers **Add to layout** when the status-bar block isn't in the current layout; the block shows "Indexing…" until its first look is done. This works however the mod was installed, including through pkg.
- `trailboss send --to <terminal|all> [--yes] <message>`: type one message into chosen agents' terminals, only where the agent is idle (or done) and still in front; busy, stuck, blocked and terminal-less agents are skipped with the reason. Without `--yes` it shows who would get it. The message is never logged or printed.
- tuios as a host, beside Herdr and tmux: through tuios's Herdr-compatible socket, Trailboss lists its panes, tracks which session runs in each, resumes lost agents there and types `send` messages into them; tuios's own agent status (working, blocked, done, idle) shows in `live`. `trailboss doctor` says whether tuios's socket is there.
- `trailboss live` says which turn each agent is on and when it ended (`turn`, `turn_ended_ms`), and why one waits on you (`needs`, also a column): "Plan to approve", a question's first words, the command or edit it asks permission for ("Run: npm test", "Edit README.md"), "Rate limited" or the error its turn ended on. For Claude Code, Codex and pi. `needs_kind` says what kind of request it is (`run`, `edit`, `plan`, `question`, …). `trailboss events` adds `turn_finished` for every finished turn (however short) and the reason on `needs_you`; `watch` prints the reason. Desktop notifications say only the kind ("Run a command", "Edit a file"), never the command or path, unless `"notifications": { "details": true }` is set in the config.
- Gemini CLI sessions are read in full: prompts and replies for search, token usage and cost by model (`gemini-2.5-pro` and the like), the folder, file edits (`write_file`, `replace`), sub-agents rolled up into their parent, and older sessions. `resume_argv` is `gemini --resume <id>`, run in the session's folder. The index rebuilds once to pick up sessions it had only listed.
- GitHub Copilot CLI sessions are read in full from `~/.copilot` (or `$COPILOT_HOME`): prompts, replies, thinking and tool output for search, the folder, branch and title, file edits, and token usage and cost by model (a session still running shows its tokens once it ends). Claude models' dotted names (`claude-sonnet-4.5`) are priced like the dashed ones. `resume_argv` is `copilot --resume <id>`, run in the session's folder. `~/.copilot` is guarded from undo.
- `trailboss send --yes` looks at each agent again shortly after typing and says what came of it: `sent` when it started a turn, `held` when it holds the message for after its turn (Trailboss never sends it early), or `no reaction`. A message left unsent in the input box is sent. `--no-wait` skips the look. A terminal blocked on its own dialog is now recognized, and the skip says which dialog (`waiting on its own dialog (question)`).
- `trailboss live` shows running Gemini CLI and GitHub Copilot CLI agents, with their session, transcript and resume command. A running Copilot session's tokens show as null with `tokens_note: "not until it ends"` rather than 0.
- `trailboss send --queue`: an agent mid-turn (working, or waiting on you) gets the message once that turn ends instead of being skipped. With `--yes` it's kept beside the index (readable by you only, surviving a restart) and typed while `trailboss events`, `watch` or the Herdr block runs, with the same look afterwards as `send --yes`; only into the session it was queued for, one message per rest. `trailboss queue` lists queued messages and the last ones typed with what came of them; `trailboss queue rm <id>… | --all` takes them back.

### Changed

- `trailboss task add` refuses a one-word brief (after trimming, with no space in it), for every agent and every brief of a multi-brief add: an agent that takes its prompt as a bare argument would run a word such as `update` or `resume` as its own command (`claude update`, `codex resume`). Write at least two words.
- `send`, the send queue and `until` now read the input boxes of Codex, Gemini CLI, pi and opencode too, so none is typed into over your draft, and `send --yes` says `held` when one of them shows the message held for later: Codex's and pi's steering (`held for its next step in this turn`), Codex's, Gemini CLI's, pi's and opencode's queues (`held until its turn ends`).
- `send`, the send queue and `until` no longer type into a Claude Code session whose input box holds text you typed: the agent is skipped with `your draft is in the input`, and a queued or `until` message waits and is tried again at the next look.
- `trailboss until`: a turn that ended on a rate limit is no longer a round. The loop waits for the limit to lift, then runs the check once without counting it, so a rate limit neither uses up rounds nor counts as a stall. `--json` lines add `rate_limited` and `control`.
- `trailboss until stop` now ends a loop whose check is running at once, killing the check and everything it started, instead of waiting for the check to finish.
- `trailboss until`: after a rate-limited turn, the loop waits for the retry time the session reports when there is one.
- `trailboss config --set` refuses a `checkpoints.auto` that isn't a list of folders, or that lists one inside an agent's own folder.
- Trailboss is split into repositories: issues, discussions and releases in [trailboss](https://github.com/trailboss-ai/trailboss); the Herdr mod in [trailboss-herdr](https://github.com/trailboss-ai/trailboss-herdr); the adapters in [trailboss-adapters](https://github.com/trailboss-ai/trailboss-adapters); the `--json` formats in [trailboss-specification](https://github.com/trailboss-ai/trailboss-specification). Herdr's package manager installs the mod from its new home.
- The README covers what 0.3.0 added and explains when the index rebuilds itself.

### Removed

- Trailboss is no longer published to crates.io; 0.3.0 is the last version there. Install the release binary (`install.py --get-cli`, or the Herdr mod's **Install** button) instead of `cargo install trailboss`.

### Fixed

- A half-built index (two `trailboss` processes rebuilding it at once, e.g. after switching versions) no longer breaks every command with `no such table`, and `resume` no longer needs the index at all.
- `trailboss live` no longer understates how full Claude Code's context is: a session gets the 1M window only when it runs the 1M-context mode.
- Herdr: a file opened from Files opened in the editor pane of every space, not just the current one. Editor panes made before this fix still do; close them once and Files makes scoped ones.

## 0.3.0 - 2026-11-02

### Added

- `trailboss live` rows have `parent`: the `where` of the agent that started them.
- Codex sub-agents and forked pi sessions link to their parent session, so they're hidden from session lists and their cost rolls up into the parent. pi-subagents sessions are included.
- Fast mode: Claude Code's fast mode is billed at LiteLLM's fast multiplier (2× for Opus 5.5, Opus 5 and Opus 4.8).
- `trailboss prices` lists where prices come from. `trailboss prices --refresh` downloads LiteLLM's current table into `prices-litellm.json`, and your own `prices.json` still overrides it. This is Trailboss's second network call: one GET of a fixed URL, only when you run it.
- `reported_cost_usd` in `sessions` and `live`: Claude Code's own total, next to Trailboss's price-table cost.
- `trailboss search --all` also searches thinking and tool output for Claude Code, Codex and pi. Plain `search` is unchanged.
- Delivery stats estimate each PR's cost, including agent work that went into it before the PR was opened. The new fields are per-PR `estimated_cost_usd` and the summary's `estimated_cost_usd` and `estimated_cost_per_pr_usd`; exact figures are unchanged.
- The `stats` summary carries the per-PR rows under `prs`.
- Herdr: the Live tab groups agents by folder, with sub-agents indented under their parent and ⚠ when more than one agent is working in one folder. **List** keeps one row per agent.
- Herdr: Alt+Shift+I opens the Insights window.
- Herdr: the dashboard has a ✕ close button.
- Herdr: the Files menu has Copy name and Copy relative path.

### Changed

- Delivery stats ask GitHub only about the current week, keeping finished weeks from earlier runs. The Herdr Stats tab shows the last result straight away, marked with its age, while it refreshes.
- Herdr: the Search tab is now **Sessions**. An empty box lists recent sessions, typing searches after a short pause, and results show one row per session.
- Herdr: the Files menu's Copy path is now Copy full path.
- The index rebuilds itself on the first run. It's larger now that it holds thinking and tool text.

### Fixed

- A session whose file was rewritten is no longer missed.
- A forked pi session is linked to its parent, instead of hidden with its cost lost.
- Herdr: the Sessions tab said "No matches." before anything was typed.
- Herdr: the Stats tab asked GitHub for everything twice.

## 0.2.0 - 2026-11-02

### Added

- tmux as a second host: `live`, `track` and `resume` work with tmux panes (and tmux-resurrect).
- Stuck agents: working for a long time without making progress. `live` shows `stuck` and `quiet_min`, and `events` announces it.
- A warning when two or more agents are working in the same folder (`live`'s `shares_with`; an `events` notice).
- A warning when plan usage is on pace to run out before the window resets.
- Published to crates.io through trusted publishing.

### Fixed

- A Claude Code session with more than one copy of its transcript uses the newest.

## 0.1.0 - 2026-11-02

### Added

- First release: sessions, full-text search, live agents, notifications, resume after a reboot (Herdr), usage and API-equivalent cost, insights, plans and quotas, delivery stats, file changes by agent, and review and undo by session, with a Herdr mod.
- Static Linux binaries (x86_64 and aarch64) on each GitHub release.
