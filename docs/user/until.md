# Until a check passes

`trailboss until <session> -- <check…>` keeps one agent going until a check passes. The session is `AGENT:ID`, a session id or its terminal. After each turn it finishes, Trailboss runs the check in the session's folder, without a shell (`-- sh -c '…'` for a pipeline). On a failure it types the check's last lines into the session and asks the agent to keep going; on a pass it stops.

```sh
trailboss until --max-rounds 5 t3 -- cargo test   # Trailboss's flags go before --
trailboss until --max-cost 2 --detach claude:<id> -- npm test
```

- **Limits:** it stops at 10 rounds, $5 spent by the session since the loop started, or 2 hours (`--max-rounds`, `--max-cost`, `--max-hours`); when it stops making progress; or when the session ends.
- **Slow checks:** a check still running after 10 minutes (`--check-timeout`) is killed with everything it started, and counts as a failed round.
- **Limits on your plan:** when a Claude or Codex quota is used up it waits for the reset. A turn that ended on a rate limit isn't a round: it waits for the retry time its error gave (`retry_at_ms` on `live` rows), then checks once without counting it.
- **Your draft:** it never types over text in a Claude Code, Codex, Gemini CLI, pi or opencode input box; it waits and tries again.
- **Steering:** `trailboss until ls` lists the loops on this machine; `until pause|resume|stop <loop|session|terminal|all>` steers them from any terminal. A paused loop runs nothing and types nothing, and its time doesn't count. `stop` kills a running check. A second loop on the same session is refused.
- **In the background:** `--detach` keeps the loop going after the terminal closes, logging to a file (`until ls` says where). `--json` prints one line per round.

The check is your command and runs as you, in the agent's folder: give it one you'd run there yourself.
