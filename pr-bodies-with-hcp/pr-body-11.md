Stacked: part 11 of 14; builds on #PREV; review in order

This branch is cumulative (it contains pieces 1 to 10). This piece's own change is its last 13 commits; the earlier ones belong to the pull requests before it.

Eleventh of fourteen. Depends on piece 10. HCP connect (feature `hcp`).

- The match number is shown last, large, as something to type on the phone; the wording says to type it.
- Plainer lines: a connect code that was not approved, a refused connect, what the VTA-ask scan does.
- The events file names each dropped notice with a short reason, and records a grant ended by a refused query.
- A repeated envelope id is not kept again.
- The agent sends `keyring/agent/hcp-binding/1.0` once it has an HCP identity, so the wallet knows which HCP identity is this
  agent's; each key signs for the other.
- Reactions are set aside; HCP links carry the site marker `_c=site`.
- The agent stays reachable over its DIDComm channel while it serves.
- `hcp connect --await-vta`: one code, scanned on the phone, which answers which VTA to use (`--from-site` allowed with it);
  queued mailbox messages are read after a dropped socket and every 30 s while waiting.
- affinidi-tdk with `did-peer` for the one-time `did:peer` that code uses.
- Tests: `--await-vta` with `--from-site` parses; the settings message's memories list is checked against a vector shared with the
  wallet (`tests/fixtures/agent-connect/settings-memories.json`).

Tested on this commit alone: fmt, clippy `-D warnings`, tests, default and `--all-features`: 725 tests default, 1012 with `--all-features` (3 ignored), 0 failures (commit `0e8de54`).

We would prefer to merge these with Create a merge commit, which keeps each piece and its sign-off intact
