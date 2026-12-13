# Which agent changed what

Trailboss indexes every file edit agents make with their own edit tools (Claude Code, Codex and opencode). `trailboss changes` lists the latest per file, with the session it came from. `--worktree DIR` goes through every file git sees changed in that repository and says who changed it since the last commit:

- **exact:** an agent's edit tool touched it;
- **probably:** no edit tool recorded it (agents also change files from the shell), but one session is the likely author. Always labelled as a guess;
- **unknown:** otherwise, with how many sessions it could have been.

## Review and undo by session

`trailboss review AGENT:ID` lists every file a session changed, with:
- what it was before: a backup, or "created by the session";
- whether it still differs;
- which other sessions changed it afterwards.

`--diff PATH` shows the change from before the session to now.

`--undo` puts the session's files back as they were before it (or one file, with `--path`). It shows the plan first; `--yes` does it.
- **Which agents:** Claude Code sessions can be undone. Codex and opencode keep no file history, so their sessions can be reviewed but not undone.
- **What it changes:** it restores modified files and moves files the session created to the trash.
- **What it skips:** files another session changed later (`--force` to include them, losing that work too), and anything inside an agent's own folder.
- **Undoing the undo:** what it replaces is kept in `~/.local/share/trailboss/undo/<time>/` first.
