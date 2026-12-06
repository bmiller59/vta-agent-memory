Stacked: part 13 of 14; builds on #PREV; review in order

This branch is cumulative (it contains pieces 1 to 12). This piece's own change is its last 4 commits; the earlier ones belong to the pull requests before it.

Thirteenth of fourteen. Depends on piece 12. Memory tools inside the daemon's turns.

- A `claude` turn gets the memory tools through the daemon's own session: the daemon serves them on an owner-only unix socket and
  runs `claude` with `--strict-mcp-config` and a generated config naming a `memory-bridge` process. Before, the turn loaded the
  plugin, whose `serve` took over the agent's mediator connection.
- A `codex` turn gets them the same way (`codex exec --ignore-user-config -s read-only` with the server defined in line); an
  `instructions` command prints the agent instructions. A first live Codex run is recorded in `docs/host-matrix.md`.
- A client that closes the memory socket before initialize is logged at debug.
- Package version 0.8.4.

Tested on this commit alone: fmt, clippy `-D warnings`, tests, default and `--all-features`: 757 tests default, 1045 with `--all-features` (3 ignored), 0 failures (commit `3215b9d`).

We would prefer to merge these with Create a merge commit, which keeps each piece and its sign-off intact
