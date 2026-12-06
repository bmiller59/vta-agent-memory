Stacked: part 13 of 13; builds on #PREV; review in order

This branch is cumulative (it contains pieces 1 to 12). This piece's own change is its last 1 commit; the earlier ones belong to the pull requests before it.

Background: part of the agent-connect series prepared and submitted by Brendan A. Miller with albertoleon7794 (see #FIRST for the series). The first version, which also carried the HCP client, is kept at the tag archive/agent-connect-with-hcp-2026-12-06 on albertoleon7794/vta-agent-memory. HCP moves to the SDK, see #72.

Last of thirteen. Depends on piece 12; touches only `release.yml`.

- aarch64-apple-darwin is cross-compiled on the Intel macOS runner (the arm runners were often not acquired); its smoke test is
  replaced by a `file(1)` check that the binary is arm64.

Tested on this commit (the whole series): `cargo fmt --check`, `cargo clippy --locked --all-targets -- -D warnings` (default and `--all-features`) and `cargo test --locked` (default and `--all-features`): 756 tests (1 ignored), 0 failures (commit `3f0fe120`); the workflow
hygiene check passes. The cross-compiled macOS build has run in our release workflow; this repository has not produced a release.

## Repo rules

Workflow only (`release.yml`). `CLAUDE.md:258`: signed off, conventional title. No code rule applies.

We would prefer to merge these with Create a merge commit, which keeps each piece and its sign-off intact
