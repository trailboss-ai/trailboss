# Cost, plans and spend alerts

`cost_usd` is what the usage would cost at **API list prices**: what you'd pay per token, not what a Pro/Max plan charges you.

- **Cache tiers:** cache reads, 5-minute cache writes and 1-hour cache writes are priced separately.
- **Long prompts:** a response whose prompt is long enough for a model's long-context rate is priced entirely at that higher rate.
- **Fast mode:** a Claude Code response made in fast mode is billed at the model's fast multiplier (LiteLLM's fast-mode multiplier, e.g. 2× for Opus 5.5; the `fast` field in a price file). A model with no multiplier is priced at its standard rates.
- **Days** are in your local time.
- **Prices** come from [LiteLLM's table](https://github.com/BerriAI/litellm), bundled in the binary.
- **Newer prices without a release:** `trailboss prices --refresh` downloads LiteLLM's current table (a plain GET to `raw.githubusercontent.com/BerriAI/litellm/main/model_prices_and_context_window.json`, nothing sent but the request) into `~/.config/trailboss/prices-litellm.json`, which then replaces the bundled prices. It never runs on its own. `trailboss prices` lists the layers and their dates; delete that file to go back to the bundled table.
- **Overrides:** to change or add a model, put the same shape in `~/.config/trailboss/prices.json`, in $ per million tokens. It wins over both tables, and a refresh never touches it:

  ```json
  {"models": {"my-local-model": {"input": 0, "output": 0}}}
  ```

  When there's no price for a model, the agent's own cost figure is used if it records one (opencode and pi do). Otherwise the response is counted in `unpriced` and left out of `cost_usd`.

**Against your plan:** `trailboss plans` compares each subscription you add with what its agents' usage would have cost at API prices: so far this billing cycle (and as a multiple of the price), projected to the cycle's end, and last cycle. A plan covers the agents you list, since a subscription pays for, say, Claude Code but not an API key used from another agent. Its cycle renews on `--renews` (1–28), else the 1st. The Herdr dashboard's Usage tab shows the same table.

**For Claude Code, this is a floor.** Claude Code also makes calls it doesn't write into transcripts (compaction, away summaries, titles), so its own `/cost` figure runs a few percent higher. `trailboss sessions` and `trailboss live` show Claude Code's own figure beside Trailboss's as `reported_cost_usd`: the total it records in its transcript, at its own prices. It's empty for other agents and for sessions Claude Code didn't record one in.

- **Resumed sessions:** Claude Code's running total isn't consistent across a resume; it sometimes restarts lower. So after a resume, `reported_cost_usd` can be an undercount.
- **Sub-agents** aren't added in: Claude Code's total for the main session is shown as is.

## Spend alerts

Set `alerts.session_usd` (a session's cost), `alerts.folder_usd` (a folder's spend today) or `alerts.day_usd` (everything today) in the config. Crossing a session or folder limit marks the session's row in `live` (`alert`); every crossing, the day's included, sends one `spend_alert` event through `events` and `watch` (`watch --desktop` notifies), once per crossing. Crossings are kept beside the index.

To hear before a limit is crossed, set `alerts.warn_at` to a share of it, e.g. `0.8`. Reaching that share sends one `spend_alert` with `level` `warn` (the crossing's is `limit`), and the row's `alert` says `warn` until the limit is crossed. Each limit warns once and is announced once more when crossed.
