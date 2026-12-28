# Checkpoints

A checkpoint is a session's folder saved as a git commit, to go back to.

- **`trailboss checkpoint save AGENT:ID`** (`--label` to name it) commits the folder's tracked files as they are on disk, and untracked ones git doesn't ignore, under `refs/trailboss/`, so your index, `HEAD`, branches and stash don't change. Nothing changed since the last one: nothing is saved. Nothing is ever pushed.
- **`checkpoint list AGENT:ID`** lists a session's checkpoints; **`checkpoint diff AGENT:ID N`** shows what N changed.
- **`checkpoint restore AGENT:ID N`** shows which files putting the folder back as N would write and remove. With `--yes` it saves a safety checkpoint first, keeps every file it replaces or removes in `~/.local/share/trailboss/undo/<time>/`, then restores. Ignored files, your index, `HEAD`, branches and stash are left alone. It's refused unless the session is at rest; `--force` overrides that, with a warning that the agent may still be writing.
- **Automatically:** list folders in the config, `"checkpoints": {"auto": ["~/code/shop"]}`, and a checkpoint is saved whenever a session working there finishes a turn, as `events` or `watch` sees it (so one must be running). Each save runs in the background, gives up after 30 seconds, and is labelled with the turn's number only; a session keeps its newest 50. Off by default. `doctor` reports saves that failed or timed out; what's recorded about them never includes transcript text.
- **`checkpoint prune [FOLDER] --yes`** drops the checkpoints of sessions that ran in a git worktree since removed (automatic saves do it too).
