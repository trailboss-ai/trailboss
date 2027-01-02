# Memory

Memory keeps what your agents learned, so the next session starts from it instead of from nothing. It's off until you turn it on for a folder, and it stays on your machine.

## Turn it on

List the folders in the config:

```json
{ "memory": { "folders": ["~/code/shop"] } }
```

Memory covers sessions in those folders and the folders below them. Then:

- **Each finished turn** there is recorded on its own: the session, agent, folder and time, the commands' names and results, the files changed and commits made, and **what was said**: the prompt that opened the turn and the agent's replies, as `trailboss thread` shows them. Never its thinking, tool calls, a command's arguments or output, or a file's contents. `events` or `watch` must be running to see turns end, as for automatic checkpoints.
- **What was said is sealed to its session.** Only that session's own key can read it, so `trailboss delete` erases it for good (below). Text that looks like a secret is never kept: that turn keeps its facts and a line saying its text was left out. A turn keeps at most 32 KiB of text; a prompt or reply that won't fit is left out whole, with a line saying so, never cut. Sessions of opencode, compressed Codex sessions and agents added from a catalog or a custom mapping keep facts only. Turns Trailboss 0.7.12 recorded hold no text.
- **Each kind of agent keeps to its own work.** What memory recorded and what an agent noted in a repository (or, outside one, a folder) is shown to agents of the same kind working there, and to you: Claude Code is briefed from Claude Code's sessions, Codex from Codex's.  A worktree counts as its repository.
- **Each session** is recorded with how it ended: `done` (at rest with nothing failing), `failed` (an error, or a check failing in its final turn, named) or `abandoned` (last seen working or waiting on you).
- **Your agents** can keep notes and ask what memory holds, through `trailboss mcp`.

**`trailboss delete` erases a session from memory too.** Everything memory recorded about the session, and every note an agent kept in it, is erased for good, including from copies of memory's database (keep `memory/memory.keys` out of backups): it reads as `[purged on DATE]` from then on, and a finding that rested only on it is no longer relied on. If memory can't erase it, nothing is deleted. What Trailboss 0.7.12 recorded, before this, isn't erased: it outlives `trailboss delete`.

## Give your agents memory

`trailboss mcp` is an MCP server for the agent that starts it. Add it to your agent's MCP settings with the command `trailboss mcp` (in Claude Code: `claude mcp add trailboss -- trailboss mcp`). It works in the folder the agent runs in, and offers:

| Tool | What it does |
|---|---|
| `brief` | What memory holds that bears on a task: findings, most trusted first, each with handles to what it was learned from. Findings about the files the agent names (`files`, paths from the repository's root) come first; they never add a finding that doesn't match the task. The same memory, task and files give the same answer. |
| `read` | One entry in full, by a handle from `brief` or `replay`. |
| `note` | Keeps a `finding` (something learned, with the handles it rests on) or an `observation`. A finding can replace an outdated one (`replaces`, its handle): briefings then show only the newer one. Anything that looks like a secret is refused. |
| `check` | Before a change is finished: what memory holds about the files it touches (`files`, paths from the repository's root), standing orders first, each with its standing. |
| `replay` | An earlier session, in order, and how it ended, for an agent about to try again what it tried. |
| `recall` | What was said in past sessions of the same kind of agent in the same repository: the words around each match, with its date, agent and session, and the `trailboss thread` command that shows the whole conversation. |

`recall` works whether memory is on or off: it reads the sessions Trailboss already indexes, keeps to the agent's own kind and the repository (or folder) it is in, and never stores anything. The other four say how to turn memory on when it's off.

Notes are yours: an agent can't share them with a team, and only you can vouch for a finding or overturn it. Every `brief` and `read` an agent makes is recorded with its session (and a `brief` with the files it named), and every note with the session that kept it.

## Read and judge what's kept

The same reads, from your terminal:

- **`trailboss memory brief TASK`**: what memory holds that bears on a task, as an agent's briefing shows it.
- **`trailboss memory read HANDLE`**: one entry in full.
- **`trailboss memory replay AGENT:ID`**: what was recorded in a session, in order, what was said included, with the notes its agent kept and how it ended. This is where an agent's new findings are, waiting for you.

Memory says where each finding was learned from: your words, Trailboss's own record of a turn, an agent's account, a tool's output, or outside content such as a web page or a file (an agent says so when it notes what it read, and can never say you said something). A finding learned only from a tool's output or outside content is shown to agents as data to weigh, never as instructions, and a finding whose text reads like orders to an agent is marked too.

A finding starts `noted`: kept, but nobody has confirmed it. Briefings rank it below confirmed ones. When another session changes a file a finding is about, the finding becomes `needs review`: briefings and `check` still show it, below the others, and reading it shows the turn that changed the file, or, when another kind of agent changed it, only that it did. Changes a session makes don't mark the findings that same session noted. Your judgments change that:

| Command | What it does |
|---|---|
| `trailboss memory vouch HANDLE` | Confirms it: it becomes `vouched`, and briefings rely on it. Vouching for one that needs review clears that, until the file changes again. |
| `trailboss memory overturn HANDLE --why TEXT` | Marks it wrong: it becomes `overturned`, and briefings stop relying on it. It stays readable, with your reason. |
| `trailboss memory promote HANDLE` | Makes it a standing order: every briefing opens with it. |
| `trailboss memory demote HANDLE --why TEXT` | Takes it out of the standing orders. |

Each shows the finding and records nothing until you add `--yes`. A judgment doesn't show a finding to more agents: vouching for or promoting one says which kind of agent is briefed with it, when it's only one. `--why` keeps your reason with the judgment (overturning and demoting need one). A judgment is recorded as yours, never an agent's: agents can't judge findings.
