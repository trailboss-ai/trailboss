# Doctor, actions and version

`trailboss doctor` checks what's working and what isn't, one line each with the command that fixes it: the version and the one the installed Herdr mod needs, the index, each source's folder, the Herdr mod's files (unchanged since it was installed), layout block and key bindings, tmux, whether `gh` is signed in, whether each provider's quota sign-in is there (by the file's presence only, never reading it), each `checkpoints.auto` folder, recent failed automatic checkpoints, and whether the actions record is intact. It also points out agent settings that make a run riskier than it looks: permission checks skipped by default (Claude Code's `bypassPermissions`, Codex never asking with the sandbox off), allow rules that cover every shell command or file, and MCP servers started from a package with no pinned version (`npx pkg`, `npx pkg@latest`, `uvx pkg`), for Claude Code, Codex, Gemini CLI, Copilot CLI and opencode. Each line names the file and the rule only. It only reads, never an agent's settings included, and exits 1 when a check fails.

An agent that can check its own work finishes far more often, so `doctor` also names each repository agents worked in lately where it finds nothing to check with: no test or build command, no `verify` skill in the repository, and no check in the [config](config.md). The fix is one of the last two. It never runs a check, and never writes a skill or a check for you.

## What Trailboss did

`trailboss actions` lists what Trailboss itself did, newest first: each agent it started, message it typed, merge, removal, stop, restore, delete and resume, whether you ran the command or a trigger did, with the session, and how it went. What was typed is never kept. `--since` and `-n` narrow it, `--json` for scripts. `doctor` notices an edited or removed line and says which, and says when the newest actions or the whole record are gone.

`trailboss version --json` gives `{version, api}`. `api` goes up only when a `--json` field is renamed or removed, so a frontend can check it works with the CLI it found.
