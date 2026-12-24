# Notifications

`trailboss events` compares the agents running now with the last look and reports what changed:

- **needs you:** an agent is waiting for you, with the reason `live` shows;
- **finished:** a turn of 30 seconds or more ended (working → idle). `--json` also reports every finished turn, however short, as `turn_finished`;
- **ended:** the agent is gone;
- **same folder:** two or more agents are *working* at once in the same git worktree (or folder, outside git), where they can overwrite each other's changes. Announced once when it starts, or when another agent joins. Idle agents sharing a folder are normal, so `live` only marks them (`shares_with`).
- **stuck:** an agent has been working for a while without making progress and isn't busy (`live` shows `stuck` and `quiet_min`). It may be waiting on a long command, so it's worded as "no progress", not as an error. Announced once per stall.

`trailboss watch --desktop` keeps looking (`--interval`, 10 seconds by default) and sends desktop notifications through `notify-send`. For Claude Code sessions outside Herdr, "finished" works but "needs you" may show as idle. In Herdr, the status block notifies about agents **outside** Herdr's terminals (VS Code, plain terminals). Herdr already notifies about its own, so to avoid doubles the block doesn't; set shared state `trailboss.notify.herdr` to true to get them all.

Herdr and tuios notify about the agents in their own terminals, so `watch --desktop` leaves those to them; `--all` includes them. It still notifies about what they don't: agents sharing a folder, agents that are stuck or repeat themselves, and spend alerts. In `--json`, an event's `host_notifies` says whether the agent's terminal app notifies about its own agents (`in_herdr`: whether it's a Herdr terminal).

Run one watcher at a time: they share what was last seen.

Desktop notifications say only the kind of request ("Run a command", "Edit a file"), never the command or the path, unless you set `"notifications": {"details": true}` in the config.
