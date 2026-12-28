# Start one agent

`trailboss start <definition>` starts one agent in a new Herdr or tmux terminal, outside a task: no worktree, no branch, no git. Use it for work in the folder as it is (a question, an investigation, a reviewer you'll talk to).

```sh
trailboss start codex --task "Find why the login test is flaky" --in ~/src/app --name flaky
```

Without `--yes` it shows the command it would run. `--task` or `--task-file` is its first prompt (at least two words), after the definition's `rules`; with neither it gets the rules alone, or waits for you. `--name` labels it (default the definition's name): `live` and `resume` show the label. An agent that `resume` brings back in its own terminal after a reboot keeps it, if `live` or `track` saw its session before. The prompt is never kept. A repository's definition needs approving first, as for tasks. The plan also says when the folder's repository has [nothing the agent could check its work with](doctor.md); it starts all the same.
