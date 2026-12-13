<h1><img src="docs/brand/logo.svg" alt="Trailboss" height="64"></h1>

**Drive your coding-agent herd.** Watch, recover, run.

Trailboss works across Claude Code, Codex, opencode, pi, Gemini CLI and Copilot CLI, lists sessions from about 20 more agents, and takes any JSONL-writing agent through a config mapping. It's a headless core with a CLI whose `--json` output any frontend can use. Terminal apps plug in as *hosts*: [Herdr](https://herdr.dev) and tmux (and tuios, experimental and untested).

**[User guide](https://trailboss-ai.github.io/docs/)**, also in [docs/](docs/introduction.md).

## What it does

- **Live fleet:** which agents are running where, grouped by folder, their status, which agent started which, and what needs you, with no hooks in any agent's settings.
- **Notifications:** when an agent needs you or finishes a turn, and why it needs you, on the desktop or in Herdr.
- **Send and keep going:** type a message into idle agents, queue one for an agent mid-turn, or keep a session going until a check like `cargo test` passes.
- **Tasks:** start an agent on a brief in its own git worktree and branch, see what it did, and merge it when you accept it.
- **Teams:** a lead agent and its members (implementers, reviewers, investigators) on one task, started within a plan you approve, with a dollar and hour cap.
- **Checkpoints:** save a session's folder as a git commit, by hand or after every turn, and put it back.
- **Resume:** bring sessions back after a reboot or Herdr restart, in the same folder with the same flags.
- **Session history and search:** full-text search across every agent's transcripts (optionally their thinking and tool output too), then resume any hit in place, or read it as a conversation.
- **Usage, cost and insights:** tokens and API-equivalent $ by day, model, provider, project and session (cache read/write, tiered and fast-mode pricing included), next to Claude Code's own figure; streaks, a year heatmap, a model leaderboard.
- **Plans and quotas:** each subscription against what its usage would cost at API prices; 5-hour and weekly windows, reset times and pace for Claude, Codex and Cursor.
- **Delivery stats:** merged PRs, time to merge, AI-attributed share, and $ per merged PR, exact and estimated.
- **Which agent changed what:** every changed file attributed to the agent session that changed it, exactly or probably; review a session's changes and undo them.
- **Local server:** `trailboss serve` gives other frontends the same JSON the CLI prints, on `127.0.0.1`, behind a token, and streams what changes as it happens.
- **Status line:** `trailboss statusline`, one short line for Claude Code's status line, tmux or a shell prompt: who needs you, today's cost, Claude's 5-hour window.
- **In Herdr:** a status block, a dashboard, and opt-in agent-aware Files, editor and Changes panels ([in Herdr](docs/user/herdr.md)).

## Install

Linux for now (x86_64 and aarch64): live, resume and quotas rely on Linux.

**Release binary:** a static binary from the [latest release](https://github.com/trailboss-ai/trailboss/releases/latest), checked against its `SHA256SUMS`:

```sh
t=trailboss-$(uname -m)-unknown-linux-musl
curl -fsSLO https://github.com/trailboss-ai/trailboss/releases/latest/download/$t.tar.gz
curl -fsSL https://github.com/trailboss-ai/trailboss/releases/latest/download/SHA256SUMS | sha256sum -c --ignore-missing
tar xzf $t.tar.gz && install -m 755 $t/trailboss ~/.local/bin/
```

**With Herdr:** install the [Trailboss mod](https://github.com/trailboss-ai/trailboss-herdr) (through Herdr's package manager, or its `install.py`); its dashboard offers **Install** when the CLI is missing.

`stats` needs the GitHub CLI (`gh`), signed in. `trailboss doctor` then says what's working and what isn't.

Then: [Getting started](docs/user/getting-started.md).

## The parts

| Repository | What | License |
|---|---|---|
| **trailboss** (here) | Issues, discussions, releases and these docs | |
| [trailboss-herdr](https://github.com/trailboss-ai/trailboss-herdr) | The Herdr mod | MIT |
| [trailboss-adapters](https://github.com/trailboss-ai/trailboss-adapters) | Reading each agent's transcripts; the Herdr and tmux hosts | MIT |
| [trailboss-specification](https://github.com/trailboss-ai/trailboss-specification) | The `--json` output of every command, as JSON Schemas, and how it may change | MIT |

The CLI itself is built from a private core and free to use; see [License](#license).

## Issues and contributing

Report bugs and ask for features [here](https://github.com/trailboss-ai/trailboss/issues), wherever the problem seems to be: in the CLI, an adapter or the mod. Questions and ideas go in [Discussions](https://github.com/trailboss-ai/trailboss/discussions). Pull requests are welcome in the public repositories above; see [CONTRIBUTING.md](CONTRIBUTING.md). Security problems: [SECURITY.md](SECURITY.md).

What changed in each version: [Releases](https://github.com/trailboss-ai/trailboss/releases).

## Prior art

Built from the Herdr mods agent-resume-plus, insights, session-history, usage-bar and stats.

## License

- **The `trailboss` binary** is free to use under the [PolyForm Strict License 1.0.0](LICENSE.md) with [additional permissions](PERMISSIONS.md): in your company's own operations, for personal use, learning and evaluation, and by contractors working for you. It may not be distributed or modified, and its source isn't public. The terms and [notices](NOTICE.md) also ship with each release. Earlier versions keep the terms they came with: 0.1.0 to 0.3.0 the MIT License.
- **The adapters, the specification and the Herdr mod** are MIT; see each repository.
- **The name and logo** are trademarks; see [TRADEMARKS.md](TRADEMARKS.md).
