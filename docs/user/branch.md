# Branch a session

`trailboss branch <AGENT:ID>` asks a side question in a fork of a Claude Code session, leaving the session itself alone: the agent's own fork runs in a new terminal in the session's folder, with your question as its first prompt.

```sh
trailboss branch claude:<id> --at 12 --prompt "Why did we pick SQLite for the index?"
```

Without `--yes` it shows the plan. `--at` asks the fork to set aside what came after that turn (numbered as `thread` numbers them), quoting your prompt there; without it, the question follows the whole session. The fork shows in `live`, `resume`, `sweep` and `thread --tree`, hanging from the turn it was asked from. Other agents are refused until their CLIs offer a fork. In Herdr, the thread pane's **⑂ Branch from here** does the same from a turn.

`--worktree` runs the fork in a new git worktree of its own, on a new branch `branch/<n>-<slug>`, starting from turn N's automatic checkpoint when there is one (else the folder's `HEAD`), so it can change files without touching yours. It's kept as a task: `task show`, `task review`, `task accept` and `task rm` work on it. The plan suggests it when the session's folder has uncommitted changes.

`trailboss report <AGENT:ID>` sends the branch's last reply back to the session it came from, after a line marking it as quoted, not instructions from you. Without `--yes` it shows the exact text; with it, the message waits in the send queue until that session is at rest with no draft of yours in its input box, is typed once, and `trailboss queue rm` takes it back.
