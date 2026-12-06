# HCP client handoff for the shared SDK crate (Brendan to Glenn), 2026-12-06

## Cover message (copy-ready)

Glenn, thanks for taking the HCP client into the SDK. Here is the handoff note you asked for.
It lists what we hand over (files, one line each), the test vectors and which tests use them, and our live-test findings.
It also covers what the one-scan site side for #3030 needs from the library, with each item marked library or plugin.
Known gaps and the assumptions we would like the library to confirm are at the end.
Paths are in the fork, branch `integration/agent-connect` (head `78dfc30` when this was written). Happy to point at more detail.

## 1 What we hand over

All of it is behind the `hcp` feature. `src/hcp/**` is self-contained (checked by `tests/hcp_core_is_self_contained.rs`).

Identity
- `src/connect/hcp/identity.rs`: the HCP identity (`did:key`, kept in the session store as `hcp:<vta_did>`), `mint_peer` (fresh in-memory `did:peer:2` for one-scan), and the owner lock.

Session and transport
- `src/hcp/transport.rs`: the `HcpTransport` trait the core is written against, plus an in-memory pair for tests.
- `src/connect/hcp/tsp.rs`: the transport over the SDK's `TspSession`, with the rebuild ladder (`Rebuild`), `SiteSession` and `TspTransport::adopt` for one-scan, and the 240 s presence ping hook.
- `src/hcp/clock.rs`: injected clock, so holds are tested without waiting.

Protocol handling
- `src/hcp/agent.rs`: the agent (identity, provider, transport, clock, reply checker, wallet, queued pushes).
- `src/hcp/wire.rs`, `src/hcp/uris.rs`, `src/hcp/document.rs`: wire types, task URIs, sign and verify.
- `src/hcp/reply.rs`, `src/hcp/correlate.rs`: reply checks (sender, recipient, thread, freshness, replay) and what an exchange can fail with.
- `src/hcp/discovery.rs`: asks the VTA which `hcp/*` tasks it serves.
- `src/hcp/query.rs`, `src/hcp/results.rs`: `hcp/entries/query` and the model-safe view and log redaction.

Notices
- `src/hcp/notice.rs`: `hcp/grants/revoked` (checked, handled once per `noticeId`, acknowledged every time) and the advisory `task-consent/granted`.

Grants
- `src/hcp/grant.rs`: `hcp/grants/request`, the hold and resubmit loop (`hold_through`, `submit_within`).
- `src/hcp/wallet.rs`, `src/hcp/own_grant.rs`, `src/hcp/match_number.rs`: grants and tokens in memory, `read-own` and `relinquish`, the four-digit match number.
- `src/hcp/fetch.rs`: one-scan leg B and the `hcp/grants/issued` push (`read_leg_b`, `hand_over`, `on_issued_push`, `await_pushed_grant`).

Links
- `src/connect/hcp/link.rs`: the HCP connect link (QR) and its reader.
- `src/connect/hcp/fetch_code.rs`: the `/vti/flow/hcp-fetch/0.1` code.
- `src/connect/hcp/vta_ask.rs`, `vta_ask_mailbox.rs`: the `--await-vta` code and its one-time `did:peer` mailbox.

CLI
- `src/cli_hcp.rs`: `hcp connect|ask|status|follow`, the resend on timeout, the ack wait after a revoke, `pair_fetched` for one-scan.

Plugin-facing (we expect to keep these): `src/connect/hcp/plugin.rs` (`context_query` tool), `answers.rs`, `directives.rs`, `events.rs`, `binding.rs`.

## 2 Test vectors

Fixtures are in `tests/fixtures/agent-connect/` (README there) and `tests/fixtures/hcp/`.

- `hcp-fetch.json` (written by the plugin from a run against its fake VTA; Keyring copies it unchanged). Members:
  - `code`: link, `linkFromSite` (`_c=site`), `sitePeerDid`, `requestId`, `exp`, label.
  - `legA`: shape only (the phone's `fetch-request` to its VTA), with placeholders.
  - `legB`: the VTA's signed fetch to the site.
  - `legBOtherRequest`: a fetch for another `requestId` (answered `permissionDenied`).
  - `siteAnswer`: the signed `fetch-request#response` carrying the signed grant request.
  - `issued`: the pushed grant, carrying a signed `grants/request#response`.
  - `ack`: the site's `issued#response` `{ grantId }`.
  - `readAt`, `vtaDid`: test values.
  - Consumer: `tests/hcp_await_fetch.rs` (`the_fixture_is_read_and_checked_as_it_says`). Rewrite with `WRITE_HCP_FETCH_FIXTURE=1 cargo test --features hcp --test hcp_await_fetch -- --ignored write_the_fixture`.
- `hcp-vta-answer.json` (`keyring/hcp/vta-answer/1.0`, accept and ignore cases for the `--await-vta` code): `tests/hcp_await_vta.rs`, `src/connect/hcp/vta_ask.rs`.
- `hcp-binding.json` (chat identity bound to HCP identity; valid case plus fourteen refusals): `tests/connect_hcp_binding.rs`.
- Vendored from VTI, not ours: `tests/fixtures/hcp/vta-a9/` (A9 demo transcript; `hcp_golden.rs`, `hcp_a9.rs`), `tests/fixtures/hcp/bundles/` (schemas; `hcp_golden.rs`, `hcp_a7_shapes.rs`, `hcp_v1_shapes.rs`), `tests/fixtures/hcp/vectors/match-number.json` (`hcp_a9.rs`). Each has a `SOURCE.json` with the upstream commit.

Grant and notice cases: these are not separate vector files. They are test cases against the fake VTA in `tests/hcp_a9.rs` and `tests/hcp_v1.rs` (names below are shortened):
- Grant: hold, retry-after and resubmit on the thread; reply matched on the request's `threadId`; declined and timed-out holds end with `permissionDenied` and no grant; hold limit; invalid `retryAfter`; submission that times out is sent again; no persistent grant asked (D42); token past `tokenExpiresAt` not presented; grant answer after revocation refused.
- Notice: acknowledged on `threadId = noticeId`, re-sent as a fresh document is acknowledged again and handled once; same document twice; seen again after a restart; from anyone else `permissionDenied`, unsigned or forged `proofInvalid`, grant kept; host that stops on revoke still acknowledges; query in flight when the notice lands; consent notice reported once per digest and never answered.
- `hcp_v1.rs`: `read-own` and `relinquish` cases, including a lost relinquish answer.
- One-scan, `tests/hcp_await_fetch.rs`: full flow with a read under the grant; declined; wrong request id; stale, future, misaddressed, unsigned fetch ignored; replayed push and second attempt acknowledged; failed ack then re-push; foreign signer, malformed payload and unknown request refused; relate timeout; the `did:peer` proofs verified through a real `did:peer` resolver.

## 3 Live-test findings

Reconnects and the retry ladder (`src/connect/hcp/tsp.rs`)
- Why it exists: the SDK's `TspSession::reconnect` is private (vta-sdk 0.98), so on a socket error `receive_next` returns `Err` and we rebuild the session. The ladder is up to 5 tries, waits of 1, 2, 4 and 8 s, 20 s per connect, about 2 minutes at worst. While it works, the agent sees idle, so grants and tokens held in memory survive. The SDK also reconnects once inside `request` to collect a stranded reply.
- Resends: a send that failed because the socket is gone is sent once more on the rebuilt session. A request cut by a rebuild ends as a timeout and is not resent by the transport, because it may have reached the VTA. The caller asks again (`cli_hcp.rs`: one more ask after a timeout; `grant.rs`: `submit_within` while the hold lasts).
- If the SDK owns one reconnect path, this ladder and these resends can go; the behaviours to keep are in the bullets above.
- Presence: while a grant is held the agent sends `messaging/ping/0.2` every 240 s and right after a rebuild (PR #104, `tests/hcp_presence.rs`), so the VTA learns the key is on TSP.

Late revoke notice (run on 2026-12-05)
- Measured (from the run's logs): revoke at 09:32:02Z, TSP socket reset 09:32:08Z, rebuilt 09:32:10Z, notice processed 09:34:06Z (+1 m 56 s).
- Read from VTA code (not from VTA logs): a lost first attempt is retried 90-120 s after the push (60 s backoff checked by a 30 s sweep, plus a 2 s drain), then 2, 4, 8 min. The plugin has no call to list pending notices, and its rebuild does nothing after reconnecting.
- Inferred, not confirmed: the first attempt reached the old socket just before it reset. VTA log lines would confirm it.
- With #3025/#3032 as described in your update: first retry about 1 min, and a re-send when the site sends anything on TSP at least 5 s after an unanswered TSP notice. Not yet tested against a release.

Revoke over a live session
- 2026-12-05 canary: revoke passed; agent logged "the session ended stopped=revoked" (01:45:11Z). A later run on the Keyring 283.33 build: revoke notice arrived in about 50 ms (reported by the Keyring side, not measured by us).
- Not yet done: revoke after a long idle, and the socket-reset case, against a VTI release with #3025/#3032.

One-scan `--await-vta` (VTA is asked via a one-time `did:peer` mailbox)
- Passed live on a phone, run by the Keyring side with fork.11: 2026-12-05 04:53Z (connect) and 06:27Z (connect plus revoke).
- Queued-message pull on reconnect (PR #114) covers the DIDComm mailbox only; the TSP path was left unchanged.

One-scan `--await-fetch` (#3030)
- In memory only: `tests/hcp_await_fetch.rs` against a fake VTA written to mirror your fetch and push rules. PR #124 and follow-up #126 merged. No live run: it needs a VTI release with `fetch-request` and `issued`, and a Keyring build that reads the code.

## 4 What the one-scan site side needs from the library

Library (L) or plugin (P), as we built it. Where the library should own an item, the plugin stops carrying it.

1. L: a fresh `did:peer:2` per run, with only a TSP service whose endpoint is the mediator DID (Ed25519 `#key-1`, X25519 `#key-2`), kept in memory only, signing as itself.
2. L: opening the TSP session to the mediator under that DID before the code is shown; one socket for fetch, push, notices and reads.
3. L (format) / P (display): the code `https://link.trustoverip.org/t#_from=<sitePeerDid>&_id=<requestId>&_exp=<epoch s>&_label=<name>&_type=/vti/flow/hcp-fetch/0.1[&_c=site]`; `_id` is 32 random bytes in base64url, 43 characters; `_label` left out when empty; QR and terminal display are the plugin's.
4. L: answering `hcp/grants/fetch-request/0.1` with a signed `fetch-request#response` `{ request }`, after checking: recipient is the site, issuer a DID with a verifying `authentication` proof, `issuedAt` at most 300 s old and not in the future, payload exactly `{ requestId }`, request id matches.
   - Another payload: `malformedRequest` (unsigned). Another id: `permissionDenied` with a fixed message (signed), and keep waiting. Anything not provable: ignored with no answer.
   - The inner request is a normal `grants/request` (recipient VTA, fresh `threadId`).
5. L: handling `hcp/grants/issued/0.1` `{ response }` with the same checks as a normal grant reply (sender, recipient, thread known and waiting, freshness, proof) plus a present, non-future `issuedAt`.
   - Then ack with `issued/0.1#response` `{ grantId }`.
   - A repeat push is acked again with no change. A later attempt with a fresh token is acked.
   - Otherwise `hcp/grants/issued:unknownRequest`, `malformedRequest`, or `permissionDenied` for a wrong issuer or recipient.
6. L: record the pushed response before sending the ack (#126), so a failed ack never loses a valid grant.
7. L: bounded waits: the push wait is `max_hold` (600 s); the relate to the VTA has the same 20 s limit as a normal connect.
8. P (with L's lock primitive): the code lifetime is capped at 600 s (exit status 4 on expiry); one owner lock per VTA, taken after leg B and before the answer, so a second owner is refused before anything is handed over.
9. P: showing the match number, the "waiting for approval" text, and mapping the outcome to the CLI exit status.

## 5 Known gaps and unproven items

Not proven live (the code cannot settle them):
- The mediator accepting a `did:peer` TSP sign-in.
- The TSP layer accepting the VTA's relationship invite to a `did:peer`.
- The VTA's TSP and proof resolvers handling `did:peer:2`. Locally, our resolver numbers `#key-1` as Ed25519 and a test covers it.

Other gaps:
- No pull path if the push never arrives; a decline pushes nothing, so the site waits up to `max_hold` and ends "held".
- A second fetch after hand-over is not answered, so the VTA ends with `notFetched`.
- macOS: the release builds ran on macOS runners (one capacity miss on arm64 in an earlier release); `hcp` behaviour on macOS has not been tested by us. We have no measurements for it.
- Not verified for this note: the VTA-side logs for the 2026-12-05 late notice, and any run on a VTI release containing #3025, #3030 or #3032.

## 6 Assumptions of ours the library should confirm

1. Code format `/vti/flow/hcp-fetch/0.1` with `_from`, `_id`, `_exp`, `_label`, `_type`, `_c`. The spec defines the leg A members but no code format. Fallback: rename the members (one function and the fixture).
2. Leg B older than 300 s is ignored (`LEG_B_MAX_AGE` in `src/hcp/fetch.rs`). The spec states no window.
3. The code lifetime is at most 600 s and the push wait is `max_hold` of 600 s.
4. The grant request inside `siteAnswer` is version 0.1, as in the normal flow.
5. TSP-only `did:peer`; fallback is adding a DIDComm service and listener.
6. Unprovable documents during the wait get no answer; fallback is `permissionDenied` when the issuer is known.
7. After hand-over, a second fetch is not answered.
8. Exit status 4 when the code expires, as for `--await-vta`.
