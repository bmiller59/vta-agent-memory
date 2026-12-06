Stacked: part 14 of 14; builds on #PREV; review in order

This branch is cumulative (it contains pieces 1 to 13). This piece's own change is its last 2 commits; the earlier ones belong to the pull requests before it.

Last of fourteen. Depends on piece 13; touches only `release.yml`.

- aarch64-apple-darwin is cross-compiled on the Intel macOS runner (the arm runners were often not acquired); its smoke test is
  replaced by a `file(1)` check that the binary is arm64.
- The release archives are built with `--features hcp`.

Tested on this commit (the whole series): fmt, clippy `-D warnings`, tests, default and `--all-features`: 757 tests default, 1045 with `--all-features` (3 ignored), 0 failures (commit `7553b46`); the workflow
hygiene check passes. The cross-compiled macOS build has run in our release workflow; this repository has not produced a release.

We would prefer to merge these with Create a merge commit, which keeps each piece and its sign-off intact
