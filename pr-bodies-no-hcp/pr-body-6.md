Stacked: part 6 of 13; builds on #PREV; review in order

This branch is cumulative (it contains pieces 1 to 5). This piece's own change is its last 7 commits; the earlier ones belong to the pull requests before it.

Background: part of the agent-connect series prepared and submitted by Brendan A. Miller with albertoleon7794 (see #FIRST for the series). The first version, which also carried the HCP client, is kept at the tag archive/agent-connect-with-hcp-2026-12-06 on albertoleon7794/vta-agent-memory. HCP moves to the SDK, see #72.

Sixth of thirteen. Depends on piece 5. Pairing grants and the granter check.

- `setup` and the printed `pnm acl create` ask for an explicit capability list for the agent (memory-read, memory-write,
  room-present, room-open). An empty list gave the entry the whole application role, including the six signing capabilities;
  the agent signs with its own key and never asks the VTA to sign.
- A re-pair resets `connect-settings.json` to the defaults, so the previous agent's switches do not carry over.
- vta-sdk 0.102 (0.102.1 in the lockfile), vti-secrets 0.51, affinidi-tdk 0.53. The D63 granter
  check reads `SessionStore::granted_by`, recorded from the `acl/swap-key` answer, instead of reading the entry back with
  `acl/show`, which the swapped key is refused. A session with no recorded granter stops with a re-pair message.
- The real-VTA test also checks a wrong granter and a missing `granted_by`.
- `pair` addresses the mailbox mediator by its `did:webvh` (read from its `/.well-known/did.jsonl`) and accepts it as the reply
  mediator.
- The pairing protocol is held to the shared D63 vectors (`pairing.json`, `fingerprint.json`, `mediators.json`, copied unchanged
  from the wallet's repository).

Tested on this commit alone (Linux x86_64, builder): `cargo fmt --check`, `cargo clippy --locked --all-targets -- -D warnings` and `cargo test --locked`: 620 tests (1 ignored), 0 failures (commit `760fd1e7`). The crate has no cargo feature in this series, so `--all-features` builds the same code as the default.
The real-VTA tests need a VTA and are skipped without one.

## Repo rules

- `CLAUDE.md:102` (the role is `application`, never `admin`): `setup` and the printed `pnm acl create` keep `application` and now
  name an explicit capability list (memory-read, memory-write, room-present, room-open), so the entry does not carry the six signing
  capabilities.
- `CLAUDE.md:253` (no fifth way to authenticate): none added; the granter check reads the session store's `granted_by` instead of
  calling `acl/show`.
- `CLAUDE.md:73`: the one new network detail is addressing the pairing mailbox mediator by its `did:webvh`; it is the
  pairing mailbox of piece 5, not a memory path.
- `CLAUDE.md:135`: version unchanged here; see piece 12.

We would prefer to merge these with Create a merge commit, which keeps each piece and its sign-off intact
