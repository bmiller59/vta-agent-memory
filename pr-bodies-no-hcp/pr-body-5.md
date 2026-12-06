Stacked: part 5 of 13; builds on #PREV; review in order

This branch is cumulative (it contains pieces 1 to 4). This piece's own change is its last 6 commits; the earlier ones belong to the pull requests before it.

Background: part of the agent-connect series prepared and submitted by Brendan A. Miller with albertoleon7794 (see #FIRST for the series). The first version, which also carried the HCP client, is kept at the tag archive/agent-connect-with-hcp-2026-12-06 on albertoleon7794/vta-agent-memory. HCP moves to the SDK, see #72.

Fifth of thirteen. Depends on piece 4. The D63 pairing protocol.

- Pairing protocol module (messages, the number, the claim state machine), the pair command's pieces (link `_m`/`_n`,
  `createdBy` read-back, pin, terminal lines) and its wiring, and the docs for hosts and the skill.
- Moves to vta-sdk 0.98 and vti-secrets 0.47 in a Cargo-only commit (the pairing wiring signs in with affinidi-tdk 0.51, the version vta-sdk 0.98 carries, and
  passes its types across the crate boundary), then to vta-sdk 0.99, vti-secrets 0.48 and affinidi-tdk 0.52.
- A real-VTA check of `createdBy` (`tests/realvta_swap_created_by.rs`) and a clearer refusal.

Tested on this commit alone (Linux x86_64, builder): `cargo fmt --check`, `cargo clippy --locked --all-targets -- -D warnings` and `cargo test --locked`: 600 tests (1 ignored), 0 failures (commit `a33520f9`). The crate has no cargo feature in this series, so `--all-features` builds the same code as the default.

Not covered: the D63 mediator step on a phone. Piece 11 makes the older link the default and D63 opt-in (`--d63`).

## Repo rules

- `CLAUDE.md:253` ("Do not add a fifth way to authenticate here") and `CLAUDE.md:73` (not transport-aware): **deviation to discuss.** The D63
  pairing mailbox (`src/connect/pair_mailbox.rs`) mints its own throwaway key (`vta_sdk::did_key::generate_did_key`), signs in to
  the link's mediator itself (`affinidi_tdk::messaging::ATM`, `DIDCommSession::connect`) to set the account's forwarding flags and
  carry the pairing messages, and only afterwards hands the key to the SDK's session store (`store_pending_rotation`). The reason is
  in the module comment: the VTA is not known before the phone names it, and `vta-sdk` does not expose the mediator account call. The
  SDK helper would be the right home for it (`agent_connect`, as `CLAUDE.md:254` says); if you prefer that, this module is the part
  to move once the SDK has it.
- `CLAUDE.md:146` (enrolment through `IntegrationOnboarding`): the key is parked exactly where `IntegrationOnboarding::begin` would put
  a minted one (module comment), so the SDK's rotation on first connect still applies; no key is written to the config.
- `CLAUDE.md:78` (retry loops): none added in this piece beyond the pairing mailbox's receive loop (it waits for messages; it retries
  no operation).
- `CLAUDE.md:135`: the dependency bumps change no plugin-visible behaviour on their own.

We would prefer to merge these with Create a merge commit, which keeps each piece and its sign-off intact
