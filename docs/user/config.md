# Sources and config

Trailboss reads Claude Code, Codex (including compressed `.jsonl.zst` rollouts), opencode, pi, Gemini CLI and Copilot CLI with full usage. A Copilot CLI session's tokens are recorded only when it ends. It also lists sessions from about 20 more agents (Cursor, Droid, Kiro, Cline, …). `~/.config/trailboss/config.json` (shown and saved, after checking, with `trailboss config [--set '<json>']`) can:

- switch a source off or point it elsewhere: `"sources": {"pi": {"enabled": false}}`;
- add any agent that writes JSONL with token usage, by mapping its fields: `"custom_sources"` (see [trailboss-adapters](https://github.com/trailboss-ai/trailboss-adapters));
- set the GitHub accounts and work branches `stats` counts: `"github": {"logins": [...], "work_branch": {"owner/repo": "develop"}}`;
- save checkpoints after every turn in some folders (`"checkpoints": {"auto": [...]}`), put task worktrees elsewhere (`"tasks": {"worktrees": "..."}`), or put commands and paths in notifications (`"notifications": {"details": true}`).
