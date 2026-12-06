Stacked: part 7 of 13; builds on #PREV; review in order

This branch is cumulative (it contains pieces 1 to 6). This piece's own change is its last 5 commits; the earlier ones belong to the pull requests before it.

Background: part of the agent-connect series prepared and submitted by Brendan A. Miller with albertoleon7794 (see #FIRST for the series). The first version, which also carried the HCP client, is kept at the tag archive/agent-connect-with-hcp-2026-12-06 on albertoleon7794/vta-agent-memory. HCP moves to the SDK, see #72.

Seventh of thirteen. Depends on piece 6. Changes to how the agent answers in rooms.

- Trust Tasks go to `<serviceEndpoint>/trust-tasks` (HTTPS binding 0.3, section 6.1), and an HTTP error is reported with its
  status instead of "the answer is not JSON".
- Every mention is answered (no answer limit); replies are written at once; polling is faster while the room is live and each
  pass reads less.
- The `room-withdraw` control message removes a room; a reply by any member to the agent's own message triggers the agent.
- Two agents in one room do not wake each other through the reply link.

Tested on this commit alone (Linux x86_64, builder): `cargo fmt --check`, `cargo clippy --locked --all-targets -- -D warnings` and `cargo test --locked`: 647 tests (1 ignored), 0 failures (commit `5ca9921a`). The crate has no cargo feature in this series, so `--all-features` builds the same code as the default.

## Repo rules

- `CLAUDE.md:73` / `README.md:196` (not transport-aware): Trust Tasks to a room host go to `<serviceEndpoint>/trust-tasks` (HTTPS binding
  0.3 section 6.1) because that is the host's endpoint, not a choice of transport for memory calls.
- `CLAUDE.md:78` (no retry loop around a `VtaClient` call): `connect::profile::retry_delay` spaces the retries of the agent's name
  record write across polling passes (a per-room failure counter, not a loop inside a call). Deviation to discuss if you want those
  retries owned by the SDK.
- `CLAUDE.md:253`: none added. `CLAUDE.md:135`: see piece 12.

We would prefer to merge these with Create a merge commit, which keeps each piece and its sign-off intact
