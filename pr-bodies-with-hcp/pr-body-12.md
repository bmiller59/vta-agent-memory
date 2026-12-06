Stacked: part 12 of 14; builds on #PREV; review in order

This branch is cumulative (it contains pieces 1 to 11). This piece's own change is its last 4 commits; the earlier ones belong to the pull requests before it.

Twelfth of fourteen. Depends on piece 11. Pairing link version and re-pairing.

- `pair` makes the 0.1 link by default and the D63 (0.2) link only with `--d63`, so released wallets keep working until the new
  flow is switched on.
- One version per pairing message; long hosts shortened on screen; no `did:webvh` reply mediator.
- A second `pair` for a VTA with a finished pairing stops with a plain message and writes nothing; `--force` replaces it and
  removes the old agent's entry once the new pairing is confirmed; a new `--name` gets its own key slot. The old agent's name and
  pairing day are printed next to its DID.

Tested on this commit alone: fmt, clippy `-D warnings`, tests, default and `--all-features`: 744 tests default, 1032 with `--all-features` (3 ignored), 0 failures (commit `d10c3cf`).

We would prefer to merge these with Create a merge commit, which keeps each piece and its sign-off intact
