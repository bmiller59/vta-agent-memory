Stacked: part 8 of 14; builds on #PREV; review in order

This branch is cumulative (it contains pieces 1 to 7). This piece's own change is its last 5 commits; the earlier ones belong to the pull requests before it.

Eighth of fourteen. Depends on piece 7. Changes to how the agent answers in rooms.

- Trust Tasks go to `<serviceEndpoint>/trust-tasks` (HTTPS binding 0.3, section 6.1), and an HTTP error is reported with its
  status instead of "the answer is not JSON".
- Every mention is answered (no answer limit); replies are written at once; polling is faster while the room is live and each
  pass reads less.
- The `room-withdraw` control message removes a room; a reply by any member to the agent's own message triggers the agent.
- Two agents in one room do not wake each other through the reply link.

Tested on this commit alone: fmt, clippy `-D warnings`, tests, default and `--all-features`: 648 tests default, 896 with `--all-features` (2 ignored), 0 failures (commit `a214cbe`).

We would prefer to merge these with Create a merge commit, which keeps each piece and its sign-off intact
