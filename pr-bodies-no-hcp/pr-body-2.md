Stacked: part 2 of 13; builds on #PREV; review in order

This branch is cumulative (it contains pieces 1 to 1). This piece's own change is its last 22 commits; the earlier ones belong to the pull requests before it.

Background: part of the agent-connect series prepared and submitted by Brendan A. Miller with albertoleon7794 (see #FIRST for the series). The first version, which also carried the HCP client, is kept at the tag archive/agent-connect-with-hcp-2026-12-06 on albertoleon7794/vta-agent-memory. HCP moves to the SDK, see #72.

Second of thirteen (see #FIRST for the plan). Depends on piece 1. The agent takes part in the owner's open data rooms.

- Records the open rooms the wallet offers (newest per room); `memory_recall` reads them; the registry belongs to the current pairing.
- Reads each offered room from its host (`rooms/records/list/0.8`, oldest first, a watermark per room) and writes the agent's own
  room records, within the host-lookup bounds of D52.
- Mentions of the agent: gated on the author the host recorded; the owner's mentions go to the inbox marked as room messages; a
  room-only session answers a mention with no memory tools, no memory at start and no VTA connection.
- Mentions by others: a fixed reply within its limits, a report to the owner (one line per author per room per hour), and an
  "Answers other people" switch that hands such a mention to the room session as a third party's.
- The agent's name record in its rooms, with its delegation where the room lists it.
- The owner's send queue kept across restarts until each message is reported sent, and dropped on a re-pair.
- `inReplyTo` sent as a record reference object, as Keyring reads it.

Versions: unchanged from main. Tested on this commit alone: fmt, clippy `-D warnings` (default and `--all-features`), tests
(default and `--all-features`): 498 tests default, 498 with `--all-features`, 0 failures (commit `47e789a`).

Not covered: closed rooms. Two tests resolve `localtest.me` and need outbound DNS (hosted runners have it).

## Repo rules

- `CLAUDE.md:73` / `README.md:196` (not transport-aware): rooms are read and written through the room host's HTTPS Trust Task endpoints and
  the agent's `VtaClient`; no transport is chosen in this piece.
- `CLAUDE.md:253` (no fifth way to authenticate): none added; room records are signed with the agent's session-store key (`HolderKey`).
- `CLAUDE.md:200` (room records are checked by the reader): the new room reading checks the in-body author as `rooms.rs` does.
- `CLAUDE.md:135` (version bump): versions unchanged here; see piece 1 and piece 12.

We would prefer to merge these with Create a merge commit, which keeps each piece and its sign-off intact
