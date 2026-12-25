# Memory

Memory keeps what your agents learned, so the next session starts from it instead of from nothing. It's off until you turn it on for a folder, and it stays on your machine.

## Turn it on

List the folders in the config:

```json
{ "memory": { "folders": ["~/code/shop"] } }
```

Memory covers sessions in those folders and the folders below them. Then:

- **Each finished turn** there is recorded on its own, as facts only: the session, agent, folder and time, the commands' names and results, the files changed and commits made. Never what was said, a command's arguments or output, or a file's contents. `events` or `watch` must be running to see turns end, as for automatic checkpoints.
- **Each session** is recorded with how it ended: `done` (at rest with nothing failing), `failed` (an error, or a check failing in its final turn, named) or `abandoned` (last seen working or waiting on you).
- **Your agents** can keep notes and ask what memory holds, through `trailboss mcp`.

**A kept note outlives `trailboss delete`.** Deleting a session removes it from Trailboss's index, but what memory recorded about it, and any note an agent kept, stays. Don't turn memory on for folders whose work you'd want to forget.

## Give your agents memory

`trailboss mcp` is an MCP server for the agent that starts it. Add it to your agent's MCP settings with the command `trailboss mcp` (in Claude Code: `claude mcp add trailboss -- trailboss mcp`). It works in the folder the agent runs in, and offers:

| Tool | What it does |
|---|---|
| `brief` | What memory holds that bears on a task: findings, most trusted first, each with handles to what it was learned from. The same memory and task give the same answer. |
| `read` | One entry in full, by a handle from `brief` or `replay`. |
| `note` | Keeps a `finding` (something learned, with the handles it rests on) or an `observation`. Anything that looks like a secret is refused. |
| `replay` | An earlier session, in order, and how it ended, for an agent about to try again what it tried. |
| `recall` | What was said in past sessions in the same repository: the words around each match, with its date, agent and session, and the `trailboss thread` command that shows the whole conversation. |

`recall` works whether memory is on or off: it reads the sessions Trailboss already indexes, keeps to the repository (or folder) the agent is in, and never stores anything. The other four say how to turn memory on when it's off.

Notes are yours: an agent can't share them with a team, and only you can vouch for a finding or overturn it. Every `brief` and `read` an agent makes is recorded with its session.
