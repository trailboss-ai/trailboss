# Teams

A team is a lead agent and the members it may start, for one task: `trailboss team start <team> --task "…"` shows the plan (each role, the agent definition it starts, how many of each, the folder, a dollar and hour cap, and an estimated cost). With `--yes` it starts the lead alone, in a new terminal; the lead starts members as it needs them with `task add --role`, `task review --role` or `start --role`, and anything outside the plan you approved (another role or definition, more members than a role allows, another folder, past the cap) is refused, as is any start by a member. Members' work is ordinary tasks: you review, accept or remove it as always.

```sh
trailboss team ls                  # teams you can start: built in, yours, and the repository's
trailboss team start build --task "Add CSV export to the reports page" --yes
trailboss team status              # members, their states and cost against the cap
trailboss team stop 1 --yes        # no more members start; queued ones are taken back
```

- **Built in:** `build` (a lead, two implementers in worktrees of their own, two reviewers) and `investigate` (a lead and three read-only investigators).
- **Yours and the repository's:** `~/.config/trailboss/teams/<name>.json` and `.trailboss/teams/<name>.json`. A repository's team starts only once you trust it (`trailboss team trust <name> --yes`), and each repository agent definition it names needs approving too.
- **The cap** (default $20 and 4 hours; `--dollars`, `--hours`) stops new members from starting, never a running agent. `team stop` closes the team and names the members still open for you to close; it types nothing and removes no work.
