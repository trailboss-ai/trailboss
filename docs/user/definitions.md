# Agent definitions

A named definition is what you start with `trailboss start <name>`: a small JSON file, `<name>.json`.

```json
{
  "kind": "codex",
  "description": "Reviews the branch, edits nothing",
  "model": "gpt-5",
  "args": ["--sandbox", "read-only"],
  "rules": "Review only: don't edit files. Report what you'd change and why."
}
```

They're read from a repository's `.trailboss/agents/` (shared with the repo), your `~/.config/trailboss/agents/`, and one built in per agent kind (`claude`, `codex`, `gemini`, `copilot`, `opencode`, `pi`, with no flags); the first with a name wins. `kind` is the agent, `model` its model, `args` its flags and `rules` go before the brief. Only flags Trailboss knows are allowed, so a brief can never become a flag. A broken definition (an unknown key, a flag that isn't allowed) is listed with its problem and refused. `trailboss agents` lists them all and which one each name starts; `agents show NAME` shows the command it would run.

A repository's definitions come with the code you cloned and can set flags, including ones that skip an agent's permission prompts. So each must be approved before its first use, and again after it changes: `trailboss agents trust <name>` shows it and the command it runs, and `--yes` approves it. Until then it's refused, naming the file to read. `agents` shows each one's approval and which definition it replaces. Yours and the built-in ones need no approval.

`"permission": "read-only" | "ask" | "auto"` sets the agent's own permission flags: look and change nothing, ask before each change, or make edits without asking. None of them skips every permission check, and a flag in `args` that would override it is refused. What each gives you is what the agent itself offers:

| Agent | `read-only` | `ask` | `auto` |
|---|---|---|---|
| Claude Code | `--permission-mode plan` | `--permission-mode manual` | `--permission-mode acceptEdits` |
| Codex | `--sandbox read-only --ask-for-approval never` | `--sandbox read-only --ask-for-approval on-request` | `--sandbox workspace-write --ask-for-approval on-request` |
| Gemini CLI | `--approval-mode plan` | `--approval-mode default` | `--approval-mode auto_edit` |
| Copilot CLI | `--deny-tool=write` | no flag: it asks by default | `--allow-tool=write` |
| opencode | `--agent plan` | refused | refused |
| pi | `--tools read,grep,find,ls` | refused | refused |

`read-only` isn't equally strict everywhere: Copilot CLI still asks to run shell commands that could change files, opencode's plan agent can't edit files but runs shell commands without asking, and pi keeps the tools of any MCP server you set up. Codex's `auto` also runs commands inside its sandbox without asking.

`trailboss agents new <name> --kind <kind> [--model …] [--arg …] [--rules …] [--permission …] [--repo]` writes a definition (shown first; `--yes` writes it, never over an existing file; a repository's still needs `agents trust`), and `trailboss agents check` lists every definition with its problems, exiting 1 if there are any (`doctor` checks them too). Three read-only starters are built in: `investigate`, `review` and `test`.
