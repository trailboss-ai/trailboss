# Send

`trailboss send --to <who> <message>` types one message, then Enter, into agents' terminals (Herdr or tmux). Without `--yes` it only shows who would get it. It types only where the agent is idle or done and still in front; everyone else is skipped with the reason: working, stuck, waiting on its own dialog, no terminal to type into, or `your draft is in the input` (in Claude Code, Codex, Gemini CLI, pi and opencode, Trailboss never types over text you left in the input box). In tmux it also skips an agent whose pane you typed in a moment ago, `you were just typing there`: send it again once you're done. In Herdr, the message waits until you pause.

`--to` takes:

- a terminal, with or without its host (`t3`, `herdr:t3`, `tmux:work:2.1`), or `all`;
- `agent:<kind>`: every agent of that kind, e.g. `agent:codex`;
- `needs:you`: every agent waiting on you, as in `trailboss live --board`. One waiting on its own dialog is still skipped: typing would answer it;
- `folder:<name>`: every agent in that folder of `trailboss folders`, or in a folder inside it. A Herdr space you filed by hand counts where you put it; otherwise the folders' rules decide, by the folder the agent works in. If two folders have the same name, use the id (`folder:f3`);
- `group:<name>`: a group saved in the [config](config.md), a list of any of the above.

Several in one `--to` must all match, and repeating `--to` adds more agents:

```sh
trailboss send --to 'agent:codex folder:api' "rebase on main"    # the Codex agents in api
trailboss send --to agent:codex --to t3 "rebase on main"         # every Codex agent, and t3
```

Without `--yes` you see each agent that matched, and why any of them would be skipped. A selector that matches no agent gets a line saying so; a folder or group that doesn't exist is an error, and nothing is typed. With `--yes` the selectors are matched again, so an agent that started or changed since the preview is counted as it is then.

Shortly after typing it checks and says what came of it: `sent` (a turn started), `held` (the agent queued it for later; Trailboss never presses "send now" for you) or `no reaction`. `--no-wait` skips the check. The message itself is never logged or printed.

