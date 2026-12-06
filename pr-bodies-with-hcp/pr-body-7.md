Stacked: part 7 of 14; builds on #PREV; review in order

This branch is cumulative (it contains pieces 1 to 6). This piece's own change is its last 7 commits; the earlier ones belong to the pull requests before it.

Seventh of fourteen. Depends on piece 6. Pairing grants and the granter check.

- `setup` and the printed `pnm acl create` ask for an explicit capability list for the agent (memory-read, memory-write,
  room-present, room-open). An empty list gave the entry the whole application role, including the six signing capabilities;
  the agent signs with its own key and never asks the VTA to sign.
- A re-pair resets `connect-settings.json` to the defaults, so the previous agent's switches do not carry over.
- vta-sdk 0.102 (0.102.1 in the lockfile), vti-secrets 0.51, affinidi-tdk 0.53, affinidi-messaging-sdk 0.54. The D63 granter
  check reads `SessionStore::granted_by`, recorded from the `acl/swap-key` answer, instead of reading the entry back with
  `acl/show`, which the swapped key is refused. A session with no recorded granter stops with a re-pair message.
- The real-VTA test also checks a wrong granter and a missing `granted_by`.
- `pair` addresses the mailbox mediator by its `did:webvh` (read from its `/.well-known/did.jsonl`) and accepts it as the reply
  mediator.
- The pairing protocol is held to the shared D63 vectors (`pairing.json`, `fingerprint.json`, `mediators.json`, copied unchanged
  from the wallet's repository).

Tested on this commit alone: fmt, clippy `-D warnings`, tests, default and `--all-features`: 621 tests default, 869 with `--all-features` (2 ignored), 0 failures (commit `3e38fe9`).
The real-VTA tests need a VTA and are skipped without one.

We would prefer to merge these with Create a merge commit, which keeps each piece and its sign-off intact
