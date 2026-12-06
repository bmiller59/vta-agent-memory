Stacked: part 11 of 13; builds on #PREV; review in order

This branch is cumulative (it contains pieces 1 to 10). This piece's own change is its last 4 commits; the earlier ones belong to the pull requests before it.

Background: part of the agent-connect series prepared and submitted by Brendan A. Miller with albertoleon7794 (see #FIRST for the series). The first version, which also carried the HCP client, is kept at the tag archive/agent-connect-with-hcp-2026-12-06 on albertoleon7794/vta-agent-memory. HCP moves to the SDK, see #72.

Eleventh of thirteen. Depends on piece 10. Pairing link version and re-pairing.

- `pair` makes the 0.1 link by default and the D63 (0.2) link only with `--d63`, so released wallets keep working until the new
  flow is switched on.
- One version per pairing message; long hosts shortened on screen; no `did:webvh` reply mediator.
- A second `pair` for a VTA with a finished pairing stops with a plain message and writes nothing; `--force` replaces it and
  removes the old agent's entry once the new pairing is confirmed; a new `--name` gets its own key slot. The old agent's name and
  pairing day are printed next to its DID.

Tested on this commit alone (Linux x86_64, builder): `cargo fmt --check`, `cargo clippy --locked --all-targets -- -D warnings` and `cargo test --locked`: 743 tests (1 ignored), 0 failures (commit `3009c0f2`). The crate has no cargo feature in this series, so `--all-features` builds the same code as the default.

## Repo rules

- `CLAUDE.md:253` / `CLAUDE.md:146`: `pair --force` creates the new key the way `pair` does (`IntegrationOnboarding`), and removes the
  old agent's entry through the existing client; no new authentication path.
- `CLAUDE.md:78`: no retry loop added. `CLAUDE.md:135`: see piece 12.

We would prefer to merge these with Create a merge commit, which keeps each piece and its sign-off intact
