# Send

`trailboss send --to <terminal|all> <message>` types one message, then Enter, into agents' terminals (Herdr or tmux). Without `--yes` it only shows who would get it. It types only where the agent is idle or done and still in front; everyone else is skipped with the reason: working, stuck, waiting on its own dialog, no terminal to type into, or `your draft is in the input` (in Claude Code, Codex, Gemini CLI, pi and opencode, Trailboss never types over text you left in the input box).

Shortly after typing it checks and says what came of it: `sent` (a turn started), `held` (the agent queued it for later; Trailboss never presses "send now" for you) or `no reaction`. `--no-wait` skips the check. The message itself is never logged or printed.

