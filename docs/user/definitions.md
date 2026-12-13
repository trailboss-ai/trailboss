# Agent definitions

`task add --agent <name>` and `trailboss start <name>` start a named definition: a small JSON file, `<name>.json`.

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

A repository's definitions come with the code you cloned and can set flags, including ones that skip an agent's permission prompts. So each must be approved before its first use, and again after it changes: `trailboss agents trust <name>` shows it and the command it runs, and `--yes` approves it. Until then `task add` refuses it and says which file to read. `agents` shows each one's approval and which definition it replaces. Yours and the built-in ones need no approval.

`"permission": "read-only" | "ask" | "auto"` sets the agent's own permission flags (Claude Code only; other kinds refuse it). None of them skips permission prompts. `trailboss agents new <name> --kind <kind> [--model …] [--arg …] [--rules …] [--permission …] [--repo]` writes a definition (shown first; `--yes` writes it, never over an existing file; a repository's still needs `agents trust`), and `trailboss agents check` lists every definition with its problems, exiting 1 if there are any (`doctor` checks them too). Three read-only starters are built in: `investigate`, `review` and `test`.
