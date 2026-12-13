# Quotas

`trailboss quota` shows how much of each plan window you've used (Claude's 5-hour and weekly, Codex's), when each resets, and the **pace**: where usage ends up by the reset at the rate so far, flagged ⚠ over 100%. Pace appears once a quarter of the window has passed; before that a single busy session would skew it. Over 100%, `limit_in` estimates when you'll hit the limit at this rate. In Herdr, the status block warns once per window when that happens.

This is one of two commands that use the network (the other is the opt-in `trailboss prices --refresh`, under [Cost](cost.md)). It calls each provider's own usage endpoint with the sign-in token its CLI already stored. The token goes only to that provider and is never logged or saved. An expired token is reported, not refreshed: open the agent once and run it again. If the live call fails, Codex falls back to the last limits it logged in a session, marked with their age.
