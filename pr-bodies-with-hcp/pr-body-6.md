Stacked: part 6 of 14; builds on #PREV; review in order

This branch is cumulative (it contains pieces 1 to 5). This piece's own change is its last 5 commits; the earlier ones belong to the pull requests before it.

Sixth of fourteen. Depends on piece 5. The D63 pairing protocol.

- Pairing protocol module (messages, the number, the claim state machine), the pair command's pieces (link `_m`/`_n`,
  `createdBy` read-back, pin, terminal lines) and its wiring, and the docs for hosts and the skill.
- Moves to vta-sdk 0.99, vti-secrets 0.48, affinidi-tdk 0.52 and affinidi-messaging-sdk 0.53.
- A real-VTA check of `createdBy` (`tests/realvta_swap_created_by.rs`) and a clearer refusal.

Tested on this commit alone: fmt, clippy `-D warnings`, tests, default and `--all-features`: 601 tests default, 849 with `--all-features` (2 ignored), 0 failures (commit `1c50840`).

Not covered: the D63 mediator step on a phone. Piece 12 makes the older link the default and D63 opt-in (`--d63`).

We would prefer to merge these with Create a merge commit, which keeps each piece and its sign-off intact
