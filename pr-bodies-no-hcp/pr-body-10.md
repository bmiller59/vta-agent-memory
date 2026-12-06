Stacked: part 10 of 13; builds on #PREV; review in order

This branch is cumulative (it contains pieces 1 to 9). This piece's own change is its last 4 commits; the earlier ones belong to the pull requests before it.

Background: part of the agent-connect series prepared and submitted by Brendan A. Miller with albertoleon7794 (see #FIRST for the series). The first version, which also carried the HCP client, is kept at the tag archive/agent-connect-with-hcp-2026-12-06 on albertoleon7794/vta-agent-memory. HCP moves to the SDK, see #72.

Tenth of thirteen. Depends on piece 9. Reactions are set aside, the note suggestion wording, and a shared test vector for the settings memories.

- A chat message whose payload type is `reaction`, and a room record whose kind is `reaction`, are set aside: nothing is kept, nothing wakes
  the agent and the model never sees it. A reaction on the agent's own room message no longer counts as a reply to it.
- `suggest_note` guidance (skill, tool description, server and channel instructions): suggest every fact the person shares about
  themselves, one per note, and say Add on the phone instead of Share.
- Tests: an envelope id handed over again is not kept again (before or after it is handed on, across a restart); the settings message's
  `memories` and `defaultMemory` members are checked against a vector shared with the wallet
  (`tests/fixtures/agent-connect/settings-memories.json`, written here for Keyring to copy).

Tested on this commit alone (Linux x86_64, builder): `cargo fmt --check`, `cargo clippy --locked --all-targets -- -D warnings` and `cargo test --locked`: 724 tests (1 ignored), 0 failures (commit `e837627e`). The crate has no cargo feature in this series, so `--all-features` builds the same code as the default.

## Repo rules

- `CLAUDE.md:73`, `CLAUDE.md:78`, `CLAUDE.md:253`: this piece adds no transport choice, no retry loop and no authentication path.
- `CLAUDE.md:258` (tests): each behaviour has a test (reactions in the owner chat and in rooms, the dropped repeat, the shared
  settings vector).
- `CLAUDE.md:135` (version bump): the suggestion wording is plugin-visible; the series' one bump to 0.8.4 is in piece 12 (`plugin.json` and `Cargo.toml` together).

We would prefer to merge these with Create a merge commit, which keeps each piece and its sign-off intact
