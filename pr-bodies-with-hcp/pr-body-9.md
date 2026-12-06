Stacked: part 9 of 14; builds on #PREV; review in order

This branch is cumulative (it contains pieces 1 to 8). This piece's own change is its last 6 commits; the earlier ones belong to the pull requests before it.

Ninth of fourteen. Depends on piece 8. The owner's session and what is waiting for it.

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

Tested on this commit alone: fmt, clippy `-D warnings`, tests, default and `--all-features`: 674 tests default, 922 with `--all-features` (2 ignored), 0 failures (commit `af3e33c`).

We would prefer to merge these with Create a merge commit, which keeps each piece and its sign-off intact
