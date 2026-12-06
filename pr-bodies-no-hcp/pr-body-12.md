Stacked: part 12 of 13; builds on #PREV; review in order

This branch is cumulative (it contains pieces 1 to 11). This piece's own change is its last 4 commits; the earlier ones belong to the pull requests before it.

Background: part of the agent-connect series prepared and submitted by Brendan A. Miller with albertoleon7794 (see #FIRST for the series). The first version, which also carried the HCP client, is kept at the tag archive/agent-connect-with-hcp-2026-12-06 on albertoleon7794/vta-agent-memory. HCP moves to the SDK, see #72.

Twelfth of thirteen. Depends on piece 11. Memory tools inside the daemon's turns.

- A `claude` turn gets the memory tools through the daemon's own session: the daemon serves them on an owner-only unix socket and
  runs `claude` with `--strict-mcp-config` and a generated config naming a `memory-bridge` process. Before, the turn loaded the
  plugin, whose `serve` took over the agent's mediator connection.
- A `codex` turn gets them the same way (`codex exec --ignore-user-config -s read-only` with the server defined in line); an
  `instructions` command prints the agent instructions. A first live Codex run is recorded in `docs/host-matrix.md`.
- A client that closes the memory socket before initialize is logged at debug.
- Package version 0.8.4.

Tested on this commit alone (Linux x86_64, builder): `cargo fmt --check`, `cargo clippy --locked --all-targets -- -D warnings` and `cargo test --locked`: 756 tests (1 ignored), 0 failures (commit `b9d16f40`). The crate has no cargo feature in this series, so `--all-features` builds the same code as the default.

## Repo rules

- `CLAUDE.md:135` (plugin-visible fix bumps `plugin.json` and `Cargo.toml` together): this piece raises both to 0.8.4, with `Cargo.lock`.
- `CLAUDE.md:73`, `CLAUDE.md:253`: the daemon's memory bridge serves the memory tools from the daemon's own session over an owner-only
  unix socket and opens no connection to the VTA or the mediator of its own, so it adds no authentication path and no transport choice.
- `CLAUDE.md:83`: a client that closes the socket before `initialize` is logged at debug; nothing exits.

We would prefer to merge these with Create a merge commit, which keeps each piece and its sign-off intact
