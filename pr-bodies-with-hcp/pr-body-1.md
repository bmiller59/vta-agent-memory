Stacked: part 1 of 14; builds on main (first in the series); review in order

This is the first of fourteen pull requests that bring the agent-connect work into `vta-agent-memory`. It lets the plugin pair
with a wallet (Keyring first, any wallet that sends the same messages after it) and hear its owner over a DIDComm chat.

How the series is cut: each piece builds and passes its tests without the pieces after it, and each one is about one
subject. Applied in order they give the agent-connect tree we have been running. All fourteen are open against `main` at once and each
branch is cumulative: piece N contains pieces 1 to N-1, so a later pull request's diff also shows the earlier pieces until they merge; its own change is its last commits. The pieces are:
1 pairing and chat, 2 data rooms, 3 CI and release, 4 optional HCP client, 5 hosts, daemon and serve fixes, 6 D63 pairing,
7 pairing grants and vta-sdk 0.102, 8 room replies, 9 the owner's session and inbox, 10 memory names and recall,
11 HCP connect, 12 re-pairing, 13 daemon turns with memory tools, 14 release builds.

What this one adds:
- `pair`: shows a pairing link and QR code, waits for the owner's grant at the pinned VTA, registers the agent as an AI agent,
  proves every memory it was granted and writes its configuration. It refuses a VTA with no DIDComm mediator before minting
  anything, and accepts the wallet's introduction only from the entry's granter and for the pinned VTA.
- The agent's half of `auth/oob` `deviceEnrol` (against the draft specification) and the owner's VDC grant check and acceptance.
- One mediator session per agent (`serve`): refusals sorted, sends held, a dead session rebuilt with growing waits.
- The signed envelope, a seen-id store, and an inbox that takes only the chat identity's envelopes into one durable file.
- The Claude Code channel with `reply` and `inbox` tools; `inbox`, `inbox --follow` and `status` on the CLI; the skill's
  Monitor guidance. `/pair` passes `--granter-did`.
- A fake wallet and mediator around the plugin's parts, and a core that names no model vendor (a test fails if it does).

The new code does nothing until `pair` has run; with no pairing, the existing commands, tools, hooks and memory behaviour are
unchanged. There is no new cargo feature. Would you rather have this behind a feature such as `connect`?

Versions: unchanged from main in this piece (vta-sdk 0.95, vti-secrets 0.44, Rust 1.95.0). Main already has the dependabot bumps #66 (vti-secrets 0.44) and #67 (vta-sdk 0.95); this series supersedes those versions, moving vta-sdk to 0.103 and vti-secrets to 0.52 over its pieces (from piece 4), so there is no need to hold or redo those bumps for it.

How it was tested, on this commit alone (Linux x86_64): `cargo fmt --check`, `cargo clippy --locked --all-targets -- -D warnings`
(default and `--all-features`), `cargo test --locked` (default and `--all-features`): 321 tests default, 321 with `--all-features`, 0 failures (commit `9e9ee44`). The CI workflow
on this pull request is still main's, so its macOS job is the check here.

Not covered: pairing against a real wallet on a phone in this piece alone; the D63 protocol arrives in piece 6.

Version line: main is at 0.8.3 (release PR #68 is merged) and this piece leaves the package version there; piece 13 raises it to 0.8.4 (Cargo.toml, .claude-plugin/plugin.json, Cargo.lock). If main moves before the series lands, the version lines follow it and we rebase on whatever main is at push time.

We would prefer to merge these with Create a merge commit, which keeps each piece and its sign-off intact
