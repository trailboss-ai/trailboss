# Notifications

`trailboss events` compares the agents running now with the last look and reports what changed:

- **needs you:** an agent is waiting for you, with the reason `live` shows;
- **finished:** a turn ended (working → idle); very short turns are left out. `--json` also reports every finished turn, however short, as `turn_finished`;
- **ended:** the agent is gone;
- **same folder:** two or more agents are *working* at once in the same git worktree (or folder, outside git), where they can overwrite each other's changes. Announced once when it starts, or when another agent joins. Idle agents sharing a folder are normal, so `live` only marks them (`shares_with`).
- **clash:** two open tasks, or a task and a running agent, change the same lines in one repository ([Tasks](tasks.md)). Announced once per pair, and again when its files change.
- **stuck:** an agent has been working for a while without making progress and isn't busy (`live` shows `stuck` and `quiet_min`). It may be waiting on a long command, so it's worded as "no progress", not as an error. Announced once per stall.

`trailboss watch --desktop` keeps looking (`--interval`, 10 seconds by default) and sends desktop notifications through `notify-send`. For Claude Code sessions outside Herdr, "finished" works but "needs you" may show as idle. In Herdr, the status block notifies about agents **outside** Herdr's terminals (VS Code, plain terminals). Herdr already notifies about its own, so to avoid doubles Trailboss doesn't; set shared state `trailboss.notify.herdr` to true to get them all. Run one watcher at a time: they share what was last seen.

Desktop notifications say only the kind of request ("Run a command", "Edit a file"), never the command or the path, unless you set `"notifications": {"details": true}` in the config.
