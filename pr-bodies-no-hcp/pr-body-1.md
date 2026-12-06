Stacked: part 1 of 13; builds on main (first in the series); review in order

Background: this series was prepared and is submitted by Brendan A. Miller, from the agent-connect work done with albertoleon7794 and kept on their fork (albertoleon7794/vta-agent-memory, branch integration/agent-connect). The first version, which also carried the HCP client, is kept at the tag archive/agent-connect-with-hcp-2026-12-06 on that fork. HCP moves to the SDK, see #72.

This is the first of thirteen pull requests that bring the agent-connect work into `vta-agent-memory`. It lets the plugin pair
with a wallet (Keyring first, any wallet that sends the same messages after it) and hear its owner over a DIDComm chat.

How the series is cut: each piece builds and passes its tests without the pieces after it, and each one is about one
subject. Applied in order they give the agent-connect tree we have been running. All thirteen are open against `main` at once and each
branch is cumulative: piece N contains pieces 1 to N-1, so a later pull request's diff also shows the earlier pieces until they merge; its own change is its last commits. The pieces are:
1 pairing and chat, 2 data rooms, 3 CI and release, 4 hosts, daemon and serve fixes, 5 D63 pairing, 6 pairing grants and vta-sdk 0.102,
7 room replies, 8 the owner's session and inbox, 9 memory names and recall, 10 reactions, suggestion wording and the settings vector,
11 re-pairing, 12 daemon turns with memory tools, 13 release builds.

The agent-connect work also includes an optional client for the person's own context (HCP). It is intentionally not part of this series: it moves into `vta-sdk`
so that every consumer shares one implementation, and this plugin will call it from there. Nothing in these pieces depends on it, and the crate has no cargo feature.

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

Versions: unchanged from main in this piece (vta-sdk 0.95, vti-secrets 0.44, Rust 1.95.0). Main already has the dependabot bumps #66 (vti-secrets 0.44) and #67 (vta-sdk 0.95); this series supersedes those versions, moving vta-sdk to 0.103 and vti-secrets to 0.52 over its pieces (from piece 5), so there is no need to hold or redo those bumps for it.

How it was tested, on this commit alone (Linux x86_64): `cargo fmt --check`, `cargo clippy --locked --all-targets -- -D warnings`
(default and `--all-features`), `cargo test --locked` (default and `--all-features`): 321 tests default, 321 with `--all-features`, 0 failures (commit `9e9ee44`). The CI workflow
on this pull request is still main's, so its macOS job is the check here.

Not covered: pairing against a real wallet on a phone in this piece alone; the D63 protocol arrives in piece 5.

Version line: main is at 0.8.3 (release PR #68 is merged) and this piece leaves the package version there; piece 12 raises it to 0.8.4 (Cargo.toml, .claude-plugin/plugin.json, Cargo.lock). If main moves before the series lands, the version lines follow it and we rebase on whatever main is at push time.

## Repo rules

Checked against `CLAUDE.md` and `README.md` on `main`:

- `CLAUDE.md:73` and `README.md:196` ("Nothing here is transport-aware"): memory calls are untouched (`VtaClient::memory_*`). The chat and
  pairing code talk to the owner's mediator through `VtaClient`/`MediatorPort`; no memory path branches on a transport.
- `CLAUDE.md:78` ("Never wrap a `VtaClient` call in a retry loop"): deviation to discuss. `connect::owner::run_reconnecting` and
  `connect::mediator::next_backoff` re-open a dead owner mediator session with growing waits (10 s to 300 s). They retry no operation and
  never repeat a write, but they are our own reconnect loop, next to the SDK's. `pair::wait_for_grant` repeats the authentication
  attempt until the owner's grant exists (it changes nothing at the VTA until it succeeds). If you would rather have the SDK own both, say so
  and we will remove them.
- `CLAUDE.md:146` (enrolment through `vti_secrets::IntegrationOnboarding`): `pair` mints and parks its throwaway key with
  `IntegrationOnboarding` (`src/connect/pair.rs`); no private key is written to the config (`CLAUDE.md:152`).
- `CLAUDE.md:253` ("Do not add a fifth way to authenticate here"): this piece adds no authentication path of its own; the agent's key
  comes from the session store (`SessionStore`) and signs the wallet's grant and room documents with `HolderKey`.
- `CLAUDE.md:135` (plugin-visible fix bumps `plugin.json` and `Cargo.toml` together): this piece leaves both at 0.8.3; the series bumps
  both together, to 0.8.4, in piece 12.

We would prefer to merge these with Create a merge commit, which keeps each piece and its sign-off intact
