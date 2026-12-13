# Delivery stats

`trailboss stats` reads your pull requests from GitHub through `gh`, so `gh` handles sign-in and Trailboss never sees a GitHub token. For the last 30 days (`--days`) it shows merged PRs, median time to merge, open PRs and the oldest one's age. It also shows two measures of AI involvement:

- **`ai_marked`**: PRs whose commits, description or branch name say an AI tool made them. PR texts are read only for this and not kept.
- **`with_agent_sessions` and `cost_usd`**: PRs whose branch had agent work, and what it cost. `cost_per_pr_usd` is the cost spread over those PRs.

Some agent work can't be tied to a PR (say, work done on `main` and moved to a branch only at push time), so the matched cost is a lower bound. The `estimated_*` fields add an estimate of that work, marked "est." in Herdr, and no work counts for two PRs. Per PR, `estimated_cost_usd` is the exact cost plus its estimated share; the summary's `estimated_cost_usd` and `estimated_cost_per_pr_usd` total and average it. The exact fields stay as they are. `--prs` lists each PR with its cost; the `--json` summary also carries those rows under `prs`, so one call gets both.

Releases (`develop` → `main`) aren't counted, since their work was counted when it merged into `develop`.

Merged PRs from past weeks don't change, so only the current week is asked for again. The cache beside the index holds PR metadata only: repo, number, title, dates, branches and AI marks. Delete it to fetch everything again. In Herdr, the Stats tab shows the last result straight away, marked with its age, while it asks GitHub.
