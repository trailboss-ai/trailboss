# Write a wrapper

A wrapper puts Trailboss in another tool: a terminal-app plugin, a status bar, an editor panel, a dashboard. It runs the `trailboss` the user installed and reads its `--json` output, whose formats are in the [specification](https://github.com/trailboss-ai/trailboss-specification). The [Herdr mod](https://github.com/trailboss-ai/trailboss-herdr) is a complete example, MIT-licensed.

## Read only the specified output

- Run `trailboss --json <command>` and read what it prints. The specification lists the commands and fields a wrapper can rely on; anything it doesn't list may change without notice. Need one it doesn't list? Ask in [issues](https://github.com/trailboss-ai/trailboss/issues).
- Never read Trailboss's own files (the index and what sits beside it): their layout isn't part of the contract.
- Ignore fields you don't know, and show a status, kind or action you don't know as is: both are added without notice.
- Run the binary the user installed, found on `PATH` (and in `~/.cargo/bin` or `~/.local/bin`, which apps started from a desktop launcher can miss). Don't bundle or redistribute it.

## Check the CLI at start

`trailboss --json version` prints `{"version": "0.7.9", "api": 1, "tier": "free", "token_file": "/home/you/.local/share/trailboss/serve-token"}`:

- **`version`**: the release. Say which one your wrapper needs at least, and ask the user to update below it.
- **`api`**: the output's version. A higher one than your wrapper was written for means your wrapper needs updating.
- **`tier`**: `free` or a paid tier's name (older releases print it only on a paid tier: treat a missing one as free).
- **`token_file`**: where `trailboss serve` keeps its token for the default index (or the one `--db` names), whether or not a server has run yet. Older releases leave it out.

## Free and paid

Some commands are in Trailboss's paid tiers: `until`, `queue`, `send --queue`, `task`, `branch` and `report`. Each one's schema says so. On free they refuse, with a message saying so. With `tier` free, leave their controls out, or show them as coming with a paid tier, rather than offering buttons that refuse.

## With a running server

When the user runs `trailboss serve`, a wrapper can ask it instead of starting the CLI: each endpoint answers exactly what its command prints with `--json`, and `GET /events` streams changes instead of polling `trailboss events`. Read the token from `token_file`, which `version --json` prints without starting a server (as `serve --json` does once it's listening; pass the same `--db` the server was started with), send it as `Authorization: Bearer <token>`, and fall back to the CLI when no server answers. On free, the paid commands' endpoints (`/task`, `/queue`) answer `404` with the same message their commands print. The protocol is in the specification's `serve/`.

## Actions

Commands that change something (`send`, `seen`, `live --pin`, `folders`, `delete`, …) show a plan without `--yes` and act with it. Show the plan, and pass `--yes` only on the user's click.
