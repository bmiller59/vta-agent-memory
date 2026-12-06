Stacked: part 5 of 14; builds on #PREV; review in order

This branch is cumulative (it contains pieces 1 to 4). This piece's own change is its last 10 commits; the earlier ones belong to the pull requests before it.

Fifth of fourteen. Depends on piece 4. Hosts other than Claude Code, a headless daemon, serve fixes and multi-memory reads.

- `serve --no-channel`, a second host front-end that polls `inbox`, and a conformance suite every host runs.
- `daemon -- <turn command>` and `daemon --provider claude|codex|ollama|llm`, each run through the conformance suite with a
  stand-in CLI; `docs/host-matrix.md`.
- Reads span every bound memory, and a write can name one (`memory` argument). Before, a paired agent bound to several memories
  read and wrote only the first.
- Serve fixes: one serve holds the agent's chat (a second one stands by with a plain message; `status` names the holder);
  `delivery.refused` and `websocket.duplicate-channel` have their own lines; a problem report is named as one with its code;
  `meta.seq` is sent as a string and a line stays pending when the connection drops after its push; `keyring.chat/1` reply
  eventIds are ULIDs; serve takes up a pairing that changed while it runs.

Versions: vta-sdk 0.98. Tested on this commit alone: fmt, clippy `-D warnings`, tests, default and `--all-features`: 544 tests default, 792 with `--all-features` (1 ignored), 0 failures (commit `eac459a`).
Live: a scripted run against a real VTA (vta-service 0.92.0 with `hcp`) passed connect, answers-on, read-own and relinquish,
and two memories through `pair` then save and recall.

Not covered: the daemon's providers are tested with stand-in CLIs here (a live Codex run is recorded in piece 13).

We would prefer to merge these with Create a merge commit, which keeps each piece and its sign-off intact
