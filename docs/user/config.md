# Sources and config

Trailboss reads Claude Code, Codex (including compressed `.jsonl.zst` rollouts), opencode, pi, Gemini CLI and Copilot CLI with full usage. A Copilot CLI session's tokens are recorded only when it ends. It also lists sessions from about 20 more agents (Cursor, Droid, Kiro, Cline, …). `~/.config/trailboss/config.json` (shown and saved, after checking, with `trailboss config [--set '<json>']`) can:

- switch a source off or point it elsewhere: `"sources": {"pi": {"enabled": false}}`;
- add any agent that writes JSONL with token usage, by mapping its fields: `"custom_sources"` (see [trailboss-adapters](https://github.com/trailboss-ai/trailboss-adapters));
- set the GitHub accounts and work branches `stats` counts: `"github": {"logins": [...], "work_branch": {"owner/repo": "develop"}}`;
- save groups of agents for `send --to group:<name>`, each a list of [selectors](send.md): `"groups": {"api": ["agent:codex folder:api", "t3"]}` (a group can't hold another group);
- name the command that checks the work in a folder and those below it, for a repository where `doctor` finds none: `"checks": {"~/code/shop": "./run-checks"}` (`doctor` and the `start` plan then stop pointing it out; neither runs it);
- save checkpoints after every turn in some folders (`"checkpoints": {"auto": [...]}`), turn [memory](memory.md) on for some folders (`"memory": {"folders": [...]}`), or put commands and paths in notifications (`"notifications": {"details": true}`).
