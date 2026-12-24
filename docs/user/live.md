# Live agents and resume

`live` finds running agents, with no hooks in any agent. It shows each one's status (such as idle, working, done, or `suspended` for a Ctrl+Z'd agent), the session's title and its cost so far. Agents in [Herdr](https://herdr.dev) terminals and tmux panes are listed by terminal (`host` says which); others by process. An agent started by another gets `parent`, the starter's `where`.

Each agent also gets, where known (null otherwise):

- **Its turn:** `turn` and `turn_ended_ms`, and `status_since` (shown as `for`, "12m").
- **Why it needs you:** `needs`, also a column: "Plan to approve", a question's first words, the command or edit it asks permission for ("Run: npm test", "Edit README.md"), "Rate limited", or the error its turn ended on. `needs_kind` says which kind (`run`, `edit`, `plan`, `question`, `reply`, …). An agent that seems to spin rather than work needs you too, even while it works, with the reason. Claude Code, Codex, pi and Copilot CLI for now; nothing is typed into the agent.
- **Model and context:** `model`, `effort`, and how full its context window is (`context_tokens`, `context_window`, `context_pct`).
- **Load:** `cpu_pct`, `rss_bytes` and `procs` across all its processes (the `cpu` and `mem` columns). An agent making no progress for a while is `stuck` only when it isn't busy either; a busy one (a long build, a test run) is `quiet_busy`.
- **Background jobs** it left running (`background`, the `jobs` column): shells and processes it started that outlive its turn. Only listed; nothing is stopped.

The table lists agents that need you first, sub-agents under the agent that started them. `trailboss live --pin <terminal|session>` keeps one at the top (`pinned`); `--unpin` with either its terminal or its session lets it go. A pin goes by itself once its terminal is gone from a running host, or its session is deleted or hasn't run for 30 days. The `--json` order doesn't change.

**Gemini CLI and Copilot CLI** agents show up too, with their session, status, turn and what they need, older Gemini CLI versions included. Copilot CLI doesn't report a running session's tokens, so `live` shows them as null with `tokens_note: "not until it ends"`, not 0. Copilot CLI support in `live` and `send` is new and largely untested: treat it as experimental.

`live`, `track` and `resume` remember which session ran where, in `tracked.json` next to the index. This file can't be rebuilt, so keep it. After a reboot:

- **In Herdr**, terminals come back as bare shells. `trailboss resume` types each lost session's resume command into its own terminal, in its folder, with the launch flags worth keeping (never prompts or secrets). Then it checks that each agent came up. `--auto` resumes only what a reboot lost, once the shells are back; after a Herdr restart alone, run it by hand. A parent agent whose sub-agents were resumed is told so.
- **In tmux** with [tmux-resurrect](https://github.com/tmux-plugins/tmux-resurrect), panes come back as shells at the same `session:window.pane`, and `trailboss resume` types into them the same way. Without it the panes are gone, so it prints the commands (it only uses tmux's default server).
- **In [tuios](https://github.com/Gaurav-Gosain/tuios)** (experimental), `trailboss resume` types into the panes tuios brings back. It uses your default tuios server, or the one you name with `TUIOS_SERVER=<name>`, as for tuios's own commands; one server at a time, and never a socket that isn't yours.
- **Elsewhere**, there's no terminal to type into, so `trailboss resume` prints the commands to run. A session you then resume by hand somewhere else is dropped from the lost list.

Tracking has to happen *before* the reboot. In Herdr the mod does it (and runs `resume --auto` when Herdr starts). Elsewhere, run `trailboss track` every minute or so from a systemd user timer or cron. Sessions skipped come with a reason: open elsewhere, folder gone, no saved conversation, or a folder name that can't be typed safely. A lost session that can never come back is forgotten instead, once, with why: its folder was removed, its conversation was never saved, or it was lost more than 14 days ago. A folder on a drive that isn't mounted yet counts as gone only after those 14 days. To forget one sooner, `trailboss resume --forget <where>` names the lost sessions shown at that place; add `--yes` to forget them. Every resume, failure, skip and forgotten session is logged; `trailboss log` shows the latest.
