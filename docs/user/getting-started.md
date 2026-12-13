# Getting started

```sh
# Sessions
trailboss sessions                 # recent sessions, newest first
trailboss sessions --under ~/code --filter login   # also --agent codex,pi
trailboss search flaky login test  # full-text search, best matches first
trailboss search --all ENOENT      # also thinking and tool output
trailboss thread claude:<id>       # one session as a conversation: each prompt, the reply, tokens, cost
trailboss thread claude:<id> --tree   # the session among its forks, sub-agents and the agents it started
trailboss thread tag claude:<id> 7 "auth refactor"   # label where a topic starts (--rm to take it off)
trailboss delete codex <id> --yes  # delete one session's transcript (shows what without --yes)

# Running agents
trailboss live                     # agents running now: where, status, why it needs you, model, context, cost
trailboss live --pin t3            # keep an agent at the top (--unpin to let it go)
trailboss live --board             # agents grouped by state; --settle <t> parks one until it needs you, --quiet <t> hushes a background worker
trailboss watch --desktop          # notify when an agent needs you or finishes a turn (30 s+)
trailboss events --json            # what changed since the last look, for scripts and frontends
trailboss track                    # record which session runs where (from a timer, outside Herdr)
trailboss resume --dry-run         # what a resume would type, and what it would skip and why
trailboss log                      # what resume did: resumed, failed, skipped, forgotten
trailboss actions                  # everything Trailboss itself started, typed, merged or removed, and how it went
trailboss serve                    # a local server for frontends: the same JSON, behind a token
trailboss statusline               # one line for a status bar: who needs you, today's cost, Claude's 5-hour use

# Talking to agents
trailboss send --to t3 "rebase on main"   # who would get it; --yes types it (--to all, repeatable)
trailboss send --to all --queue --yes "stop after this step"   # agents mid-turn get it when the turn ends
trailboss queue                    # queued messages and the last ones typed; queue rm q4 (or --all)
trailboss until t3 -- cargo test   # after each turn run the check; type the failure in until it passes
trailboss until ls                 # loops running now; until pause|resume|stop <id|session|all>

# Tasks: a brief, an agent, its own worktree
trailboss task add "Fix the login redirect. Done when: ..." --agent codex   # the plan; --yes starts it
trailboss task ls                  # each task: to do, working, needs you, ready, done
trailboss task show 3              # what it did: last message, commits, files, checks; then:
trailboss task accept 3 --yes      # fast-forward your branch to it (task rm 3 --yes: drop it)
trailboss task review 3 --yes      # a second agent reviews it (task add --review: wait for one)
trailboss task budget 3 15 --yes   # raise task 3's budget to $15 (task add --budget sets one)
trailboss agents                   # the definitions task add --agent <name> starts; agents show NAME
trailboss start codex --task "Look into the flaky login test"   # one agent, no worktree; --yes starts it
trailboss team start build --task "Add CSV export"   # a lead and its members within a plan; --yes starts the lead
trailboss team status             # each team: members, states, cost against its cap; team stop N --yes
trailboss sweep                    # what the agents and tasks you started are doing, then what's next

# Checkpoints
trailboss checkpoint save claude:<id>     # the session's folder as a git commit; list, diff N
trailboss checkpoint restore claude:<id> 2   # what it would write and remove; --yes does it

# Cost and limits
trailboss usage --by model         # tokens and $; also --by day|project|session|all, --since YYYY-MM-DD
trailboss insights --period month  # streaks, heatmap, top models, leaderboard vs the previous period
trailboss plans --add "Claude Max" --price 200 --agents claude --renews 15
trailboss plans                    # each plan: API-equivalent cost this cycle, ×price, projected, last cycle
trailboss quota                    # plan limits: % used per 5h / weekly window, reset time, pace
trailboss stats                    # merged PRs, time to merge, AI share, $ per PR (--prs: each one)
trailboss prices                   # where prices come from; --refresh downloads LiteLLM's current table

# Files agents changed
trailboss changes --worktree .     # each changed file in this repo: which agent, exactly or probably
trailboss changes --under ~/code/api --since 2026-10-01   # agents' file edits, latest per file
trailboss review --under .         # sessions that changed files here; then:
trailboss review claude:<id>       # its files; --diff PATH; --undo (a plan; --yes to do it)

# Spaces in folders (for Herdr's sidebar, or any frontend)
trailboss folders                  # the folder tree; add NAME [--parent ID], edit, move, remove
trailboss folders edit f1 --rule billing --rule '~/code/client-*' --rule 'machine:vm-*'
trailboss folders file <space> f1  # put a space in a folder by hand (--top: at the top level)

# Setup
trailboss doctor                   # what's working and what isn't, each with the command that fixes it
trailboss version                  # the version, and the --json api version frontends check
trailboss scan                     # what each source found
trailboss config                   # show ~/.config/trailboss/config.json; --set '<json>' to replace it
trailboss --json sessions          # any command as JSON, for scripts and the Herdr mod
trailboss skill                    # a short guide for coding agents that drive Trailboss
```

Sessions are read from Claude Code (`~/.claude/projects`), Codex (`~/.codex/sessions`, `archived_sessions`), opencode (`~/.local/share/opencode/opencode.db`, read-only), pi (`~/.pi/agent/sessions`), Gemini CLI (`~/.gemini/tmp`) and Copilot CLI (`~/.copilot/session-state`). Trailboss never writes to agents' folders, with one exception you name and confirm: `delete`.

`trailboss thread AGENT:ID` shows one session as a conversation: a turn per prompt, with its reply, model, tokens, cost, time and how many tool results it had. Slash commands are left out; a background task's report is marked `"from": "agent"`. With `--tree` it shows the work around the session instead, one line per turn like `git log --graph`: its Claude Code forks, sub-agents, and the agents and tasks started from it each branch off the turn that was running when they started. Naming any session in the tree shows the whole tree; `--json` gives the nodes in drawing order.

Every command first indexes whatever's new since the last run, into `~/.local/share/trailboss/index.db`, a private folder. The index holds transcript text, so it stays on your machine. It's only a cache: delete it and it's rebuilt. A new Trailboss version that changes its layout rebuilds it on the first run, which takes a few seconds. If you run Trailboss from more than one install (say Herdr's and your shell's), keep them on the same version, or each rebuilds the other's index.
