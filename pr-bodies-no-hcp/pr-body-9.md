Stacked: part 9 of 13; builds on #PREV; review in order

This branch is cumulative (it contains pieces 1 to 8). This piece's own change is its last 6 commits; the earlier ones belong to the pull requests before it.

Background: part of the agent-connect series prepared and submitted by Brendan A. Miller with albertoleon7794 (see #FIRST for the series). The first version, which also carried the HCP client, is kept at the tag archive/agent-connect-with-hcp-2026-12-06 on albertoleon7794/vta-agent-memory. HCP moves to the SDK, see #72.

Ninth of thirteen. Depends on piece 8. Memory names, the default save memory, a note suggestion tool, and recall.

- Tools show each memory as `{ name, id }` and accept a name or an id for `memory`; a save with no memory goes to the default.
- The default save memory is the one the person chose in their wallet (`defaultMemory` in settings) when it is bound, otherwise
  "General", otherwise the first by name. `memory_context` marks it.
- `suggest_note(text, memoryKey?)` sends the person a signed suggestion for their profile over the chat; nothing is written to
  the VTA.
- Recall reads memories granted after pairing and drops revoked ones (`auth/whoami` at connect and periodically).
- The recall hook connects over REST only and starts without memory when it cannot; mediator session events go to the log file.
- Recall reads an offered room from its host, within the D52 bounds, as serve's poll does.

Tested on this commit alone (Linux x86_64, builder): `cargo fmt --check`, `cargo clippy --locked --all-targets -- -D warnings` and `cargo test --locked`: 719 tests (1 ignored), 0 failures (commit `cbf7d829`). The crate has no cargo feature in this series, so `--all-features` builds the same code as the default.

## Repo rules

- `CLAUDE.md:83` (`serve` never fails to start) and `CLAUDE.md:135`: the recall hook over REST only reports the failure and starts the
  session without memory; versions unchanged here (piece 12 bumps them together).
- `CLAUDE.md:73` / `README.md:196`: `Config::connect_rest_only` (added here, for the recall hook) asks for REST only, built on piece 8's `mailbox_free_attempts` (see the
  deviation noted there); memory tool calls are untouched.
- `CLAUDE.md:253`: no new authentication path in this piece (`auth/whoami` is an ordinary Trust Task over the existing client).
- `CLAUDE.md:78`: the periodic `auth/whoami` is one call per interval, not a retry.

We would prefer to merge these with Create a merge commit, which keeps each piece and its sign-off intact
