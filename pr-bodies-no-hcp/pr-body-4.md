Stacked: part 4 of 13; builds on #PREV; review in order

This branch is cumulative (it contains pieces 1 to 3). This piece's own change is its last 10 commits; the earlier ones belong to the pull requests before it.

Background: part of the agent-connect series prepared and submitted by Brendan A. Miller with albertoleon7794 (see #FIRST for the series). The first version, which also carried the HCP client, is kept at the tag archive/agent-connect-with-hcp-2026-12-06 on albertoleon7794/vta-agent-memory. HCP moves to the SDK, see #72.

Fourth of thirteen. Depends on piece 3. Hosts other than Claude Code, a headless daemon, serve fixes and multi-memory reads.

- `serve --no-channel`, a second host front-end that polls `inbox`, and a conformance suite every host runs.
- `daemon -- <turn command>` and `daemon --provider claude|codex|ollama|llm`, each run through the conformance suite with a
  stand-in CLI; `docs/host-matrix.md`.
- Reads span every bound memory, and a write can name one (`memory` argument). Before, a paired agent bound to several memories
  read and wrote only the first.
- Serve fixes: one serve holds the agent's chat (a second one stands by with a plain message; `status` names the holder);
  `delivery.refused` and `websocket.duplicate-channel` have their own lines; a problem report is named as one with its code;
  `meta.seq` is sent as a string and a line stays pending when the connection drops after its push; `keyring.chat/1` reply
  eventIds are ULIDs; serve takes up a pairing that changed while it runs.

Versions: unchanged from main (vta-sdk 0.95, vti-secrets 0.44): `cargo check --locked --all-targets` of this piece passes on them, so the dependency bump follows with the piece that needs it.
Tested on this commit alone (Linux x86_64, builder): `cargo fmt --check`, `cargo clippy --locked --all-targets -- -D warnings` and `cargo test --locked`: 543 tests, 0 failures (commit `725bbfbf`). The crate has no cargo feature in this series, so `--all-features` builds the same code as the default.
Live: a scripted run against a real VTA (vta-service 0.92.0) passed two memories through `pair`, then save and recall.

Not covered: the daemon's providers are tested with stand-in CLIs here (a live Codex run is recorded in piece 12).

## Repo rules

- `CLAUDE.md:73` / `README.md:196`: this piece names no transport. The daemon and `serve --no-channel` use the same session the other
  commands use.
- `CLAUDE.md:78` (no retry loop around a `VtaClient` call): none added. Only waits on local files (`SETTLE`, `WATCH_EVERY`, the follow
  interval) and a lock attempt on the local chat lock.
- `CLAUDE.md:253` (no fifth way to authenticate): none added.
- `CLAUDE.md:95` (always shut the client down): the daemon's turn and the headless session shut their clients down on exit; not
  exhaustively traced in this description, review welcome.
- `CLAUDE.md:135`: versions unchanged here (see piece 12).

We would prefer to merge these with Create a merge commit, which keeps each piece and its sign-off intact
