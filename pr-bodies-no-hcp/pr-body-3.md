Stacked: part 3 of 13; builds on #PREV; review in order

This branch is cumulative (it contains pieces 1 to 2). This piece's own change is its last 4 commits; the earlier ones belong to the pull requests before it.

Background: part of the agent-connect series prepared and submitted by Brendan A. Miller with albertoleon7794 (see #FIRST for the series). The first version, which also carried the HCP client, is kept at the tag archive/agent-connect-with-hcp-2026-12-06 on albertoleon7794/vta-agent-memory. HCP moves to the SDK, see #72.

Third of thirteen. Depends on piece 2; touches only workflows, scripts and docs.

- CI builds the committed lockfile (`cargo metadata --locked`, `--locked` on clippy, test and the evaluation) and checks command
  and skill frontmatter.
- Release gate: a CI job and `scripts/release-gate.py` that fail a `v*` tag until a native reader of French and of Brazilian
  Portuguese has approved the fixed reply's wording (`RELEASE-CHECKLIST.md`). That approval is not recorded yet, so a tag
  fails the gate today, on purpose. Pull requests run only the structure check.
- A Linux test job (`test (linux)`) becomes the pull request check. The macOS job runs on pushes to main, merge groups, tags and
  nightly, because macOS arm64 runners were often not available for hours. This is a change to your CI policy: if you would
  rather keep macOS on pull requests, drop the `if:` on the macOS job and the rest still works.
- `release.yml`: prebuilt binaries for linux x86_64, linux aarch64, macOS arm64 and macOS x86_64, and an `install.sh` that
  downloads and checks them (falls back to a source build). A pull request touching the workflow builds linux x86_64 only, as a
  dry run that uploads workflow artifacts and creates no release.

Versions unchanged. Tested on this commit alone: the cargo checks as in the other pieces, 498 tests default, 498 with `--all-features`, 0 failures (commit `9eb7f2d`);
`scripts/release-gate_test.py`, `scripts/release-gate.py --structure-only`, `scripts/install_test.sh` and the workflow hygiene
and manifest checks pass locally.

Not covered: the aarch64 and macOS release builds and the publish job have not produced a release from this repository.

## Repo rules

Workflows, scripts and docs only. `CLAUDE.md:258` (fmt, clippy, conventional titles, sign-off): every commit is signed off and the CI
change keeps `cargo clippy --locked --all-targets --all-features`. No code rule applies.

We would prefer to merge these with Create a merge commit, which keeps each piece and its sign-off intact
