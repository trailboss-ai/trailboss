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

## Run your own command

`trailboss watch --on <event>[,<event>…] -- <command> [args…]` runs your command once for each matching event, with the event's JSON on its standard input (one line, as `watch --json` prints it):

```sh
trailboss watch --on needs_you,finished -- ~/bin/push-to-phone
trailboss watch --on ended -- tee -a agents.log
```

The events are `needs_you`, `finished`, `turn_finished`, `ended`, `same_folder`, `stuck` and `spend_alert`. `--on` gets those of every agent, whichever terminal app it runs in; `host_notifies` in the JSON says whether that app notifies too. An `ended` event also carries the agent's session, its folder and `last_status`, what it was doing when last seen.

- Your command runs with its arguments exactly as given, never through a shell. For pipes or `$VARIABLES`, put them in a script, or give `sh -c '…'`.
- One run at a time: events seen together run one after another, and an event that comes while earlier ones are still being handled is skipped, which `watch` says. A run is stopped after 30 seconds, with whatever it started.
- What your command prints goes to `watch`'s error output, so `watch --json` still prints only events.
- `trailboss actions` lists each run and each skipped event: the kind of event, the agent and session, and how it went. Never the event's text, your command or what it printed.
- Trailboss starts nothing besides your command and types nothing into an agent. It runs only while `watch` does; a run under way when you stop `watch` finishes on its own.

The JSON can hold what an agent asks to run or edit, whatever `notifications.details` says: mind where your command sends it.
