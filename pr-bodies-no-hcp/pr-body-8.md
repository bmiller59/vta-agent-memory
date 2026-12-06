Stacked: part 8 of 13; builds on #PREV; review in order

This branch is cumulative (it contains pieces 1 to 7). This piece's own change is its last 6 commits; the earlier ones belong to the pull requests before it.

Background: part of the agent-connect series prepared and submitted by Brendan A. Miller with albertoleon7794 (see #FIRST for the series). The first version, which also carried the HCP client, is kept at the tag archive/agent-connect-with-hcp-2026-12-06 on albertoleon7794/vta-agent-memory. HCP moves to the SDK, see #72.

Eighth of thirteen. Depends on piece 7. The owner's session and what is waiting for it.

- Messages queued for the agent while `serve` was not connected are kept: the owner session connects with vta-sdk 0.103's
  `ConnectOptions::keep_inbox`, so they arrive through the live stream instead of being deleted at connect
  (`docs/inbox-prefetch.md`). vta-sdk 0.103, vti-secrets 0.52.
- Commands, hooks and tools that do not own the chat connect over REST first and leave the agent's mailbox alone.
- After a chat reply the plugin asks the owner's mediator to wake the phone (`messaging/wake/request/0.1`, best effort,
  coalesced, `VTA_AGENT_MEMORY_WAKE=off` turns it off; `docs/wake.md`).
- A heartbeat (`keyring/agent/heartbeat/1.0`) tells the owner the agent is there: after an introduction, on each new mediator
  session and every ten minutes.
- A log file beside the config with connection lifecycle lines, never message content (mode 0600, or group-readable where the
  config directory is; `VTA_AGENT_MEMORY_LOG=off` turns it off).

Tested on this commit alone (Linux x86_64, builder): `cargo fmt --check`, `cargo clippy --locked --all-targets -- -D warnings` and `cargo test --locked`: 673 tests (1 ignored), 0 failures (commit `3cac231f`). The crate has no cargo feature in this series, so `--all-features` builds the same code as the default.

## Repo rules

- `CLAUDE.md:73` ("Nothing here is transport-aware") and `README.md:196`: **deviation to discuss.** `Config::mailbox_free_attempts`
  (`src/config.rs`) builds a REST attempt (`TransportChoice::Rest`) and a mediator attempt, and `connect_without_mailbox` tries
  them in that order, so a hook, a command or a tool that does not own the chat does not open a second mediator socket for the same
  DID (`CLAUDE.md:95-98`: one websocket per DID). It is the only place that names a transport outside `doctor`; the memory calls themselves stay generic.
- `CLAUDE.md:253` ("Do not add a fifth way to authenticate here"): **deviation to discuss.** `src/connect/prefetch.rs::rest_atm` signs
  in to the owner's mediator with the agent's own session key over REST (an `ATM` profile, no websocket) so the wake check can read
  the queue and send the wake request (`src/connect/wake.rs`). It uses the key the session store holds and mints or stores no key,
  but it is our own sign-in next to the SDK's. If the SDK grows a call for it, it should move there. (The owner session itself
  connects through the SDK with `keep_inbox`.)
- `CLAUDE.md:78`: no retry loop around a `VtaClient` call; the REST-then-mediator fallback is one fallback, not a loop.
- `CLAUDE.md:83` (serve must never fail to start): the recall hook that connects over REST only starts the session without memory when it
  cannot connect.
- `CLAUDE.md:135`: see piece 12.

We would prefer to merge these with Create a merge commit, which keeps each piece and its sign-off intact
