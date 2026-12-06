Stacked: part 4 of 14; builds on #PREV; review in order

This branch is cumulative (it contains pieces 1 to 3). This piece's own change is its last 9 commits; the earlier ones belong to the pull requests before it.

Fourth of fourteen. Depends on piece 3 (it uses its CI file). An HCP Context Client, off by default.

- Cargo feature `hcp` (off by default; with it off the default build is unchanged): the protocol core in `src/hcp/`, the owner
  CLI's `hcp` commands, the MCP `context_query` tool, "Answers on" applied in the room hook, and reading and relinquishing the
  agent's own grant (HCP V1).
- Follows VTI's directives (A7) and is gated on trust-task discovery; a relinquish that answers `unavailable` is retryable.
- Moves to vta-sdk 0.98 (vti-secrets 0.47); reply matching is the SDK's. Package version 0.8.3.
- CI also lints and tests the default build (hcp off) in the Linux job. A test whose order depended on a random id now gives
  each fake directive its own `createdAt`.

Tested on this commit alone: fmt, clippy `-D warnings`, tests, default and `--all-features`: 499 tests default, 747 with `--all-features` (1 ignored), 0 failures (commit `091bb42`).
Live: HCP connect, grant, query, directives, read-own and relinquish passed against a real VTA (vta-service 0.92.0 built
with `hcp`) in a scripted run on the later tree.

Not covered: macOS in our runs.

We would prefer to merge these with Create a merge commit, which keeps each piece and its sign-off intact
