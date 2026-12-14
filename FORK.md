# Why this fork exists

This is the **Aryn Lacy flavor of [Hermes Agent](https://github.com/NousResearch/hermes-agent)** — a working fork, not a redesign. It exists because some bugs that bite this deployment daily sat unfixed upstream, and a real agent can't wait on a merge window to stay alive.

**Ground rules:**

- Upstream-first. Every fix here is either an open PR, a candidate PR, or a genuine fork-only need (macOS-specific, deployment-specific). Nothing here is a feature divergence.
- Upstream is merged continuously — a scheduled sync job on the Hermes host merges `NousResearch/hermes-agent` into this fork's `main` daily, so this fork never drifts more than a day or so.
- Fixes that upstream later absorbs get retired from this list. Everything below was verified against upstream `main` at **921a9e6a9e** (2026-12-14 rebuild).

**Rebuild note (2026-12-14):** upstream rewrote the A2A plugin (new security model, context ownership, server-side SSE) and restructured the outbound senders and Matrix E2EE extras while the sync cron was down. Instead of merging the old-shape fork commits on top, the fork was rebuilt: fresh upstream main + re-port of only the still-fork-only patches (commits after the merge `0befd059c0`).

## Still broken upstream — carried here

### A2A client hardening (`plugins/platforms/a2a/tools.py`)

Upstream's client does a synchronous `SendMessage` with bare urllib defaults. Against this deployment's only peer (Cloudflare Access-fronted, long-running tasks) that fails twice over: CF's WAF 1010-bans urllib's default user agent at the edge, and CF's ~100 s proxy timeout 524s any turn that runs long. Ported on top of upstream's rewritten client:

- **Per-peer custom headers + `Hermes-A2A/1.0` User-Agent.** `a2a_agents.<peer>.headers` (CF Access service tokens live here) are merged over the derived bearer header, with a loud warning if they override `Authorization`; the UA is sent on every request and stays overridable. Verified load-bearing: with the fork UA requests reach the origin; with urllib's default UA Cloudflare rejects them (error 1010) before Hermes ever sees them.
- **524-indeterminate error.** A 524 raises `_A2aIndeterminateError`: the peer may have executed the task and the response was lost — mutating sends are never auto-retried; `a2a_call` surfaces the outcome (and the request id) instead of pretending the call failed.
- **SSE streaming client.** When the peer's card advertises streaming, the client sends `SendStreamingMessage` and consumes the frame stream (`_http_post_sse`/`_send_task_stream`): keepalive bytes keep CF from killing the connection on long turns. A zero-frame transport death falls back to `message/send` (clean first dispatch); a frames-received death is surfaced as indeterminate and never resent. Application-level JSON-RPC errors on a healthy stream are returned as-is — never retried.
- **Card-RPC origin pinning.** A card advertising an RPC interface on a different origin than the configured base URL is not followed (it would forward the operator's bearer and service tokens to a card-controlled host); the send uses the configured origin unless the peer pins `allowed_rpc_origins`.

Retired from the old A2A stack (verified absorbed or dropped on 2026-12-14): fail-closed cross-origin redirects (upstream's `open_credentialed_url`/`SafeCredentialRedirectHandler` strips all credential-bearing headers, not just `Authorization`), SSE streaming server-side (upstream has it), deterministic task ids / ReplyStore / idempotent dedup (tied to the retired retry ladder; the deployment never set `idempotency`), per-peer `max_turns` + `metadata.turnBudget` (never configured; upstream has the anti-loop gate behind `A2A_MAX_PINGPONG_TURNS`).

### Gateway E2EE send guard

`_gateway_process_running` in `gateway/outbound/senders.py` (the module `tools/send_message_senders.py` decomposed into). When no live adapter exists in the current process but a gateway process is running for the profile, the send is refused instead of booting a second ephemeral Matrix adapter: a second OlmMachine on the shared crypto store races the gateway's OTK claims and account-pickle saves — the E2EE split brain behind permanently undecryptable messages (#46310). Still absent upstream (verified 2026-12-14).

### Darwin (macOS) Matrix E2EE self-heal

`plugins/platforms/matrix/adapter_darwin_e2ee.py`, dispatched from the deps-ensure seam in `adapter.py` (non-darwin takes upstream's `ensure_and_bind` path unchanged). Upstream gates every `[matrix]` extra entry to Linux (`python-olm: linux-only wheels`), so on macOS `ensure_and_bind` refuses before installing and every `hermes update` environment migration lands with Matrix dark. The sibling builds python-olm from the pinned, hash-verified PyPI sdist against Homebrew libolm (the bundled snapshot fails under AppleClang 17+) and installs the missing anchors into the running PM environment. Upstream's newer install-at-connect does not close this gap while the extra stays Linux-gated. Still macOS-only pain upstream (verified 2026-12-14). Pins are synced to pyproject at the pinned upstream sha — re-check on every rebase.

## Fixed here first, since landed upstream

Listed so patch archaeology doesn't misattribute them:

- **Kanban stop-guard** (`kanban_request_review` as a terminal tool in `agent/kanban_stop.py`) — absorbed upstream.
- **Cron ticker gateway-liveness gate** (`_gateway_owns_cron` in `hermes_cli/web_server.py`) — absorbed upstream (the per-profile ticker rework superseded it).
- **Cron external-worker boot ordering** (PM dependency boot before `cron.jobs`, committed-generation selection, dependency-generation lease at worker entry) — landed upstream under the same titles.
- **SSH ControlMaster socket-safe temp root** — upstream's `_open_control_dir` (per-user dir under the socket-safe root, ownership-verified, XDG-aware) supersedes the fork's fix.
- **Fail-closed cross-origin redirects** — upstream's `hermes_cli/urllib_security.py` (SafeCredentialRedirectHandler) strips every credential-bearing header on cross-origin hops; the fork now rides on it.
- **Matrix structural sync-auth classification** — upstream's `_is_permanent_matrix_auth_error` in `adapter_sync` classifies permanent vs transient and the sync loop survives transient WAF errors.
- **A2A streaming server-side, context ownership, peer-card signature verification** — all in upstream's rewritten a2a plugin.
- **Web build TS1484 regression** (`type`-only imports for the `SessionsPage_sources` types) — fixed here within hours of the break; upstream independently auto-fixed it.

## Open items

- **Google Meet "Join anyway"**: the plugin moved from `plugins/google_meet/` to the official catalog (`hermes-official-plugins`, `plugin-catalog/google-meet.yaml`). Whether the rewrite handles Meet's "Join anyway" interstitial unattended is unchecked; if not, the fix belongs in an upstream PR to that repo, not here.

## Housekeeping

- `contributors/` maps commit emails so fork contributors show up correctly in upstream-derived reports.
- The daily upstream-merge automation runs on the Hermes host against this repo's GitHub `main`; the local live checkout only fast-forwards to it after container validation.

## Sync & validation workflow

1. Measure the gap against this fork's GitHub `main`, never a stale local checkout.
2. Inventory fork-only patches by patch-id (`git cherry`), then grep the upstream blob for each feature's signatures — patch-id `+` means *unverified*, not *still needed*. Classify each: absorbed (retire) / still fork-only (port) / obsolete (drop, note it).
3. Dry-run the merge (`git merge-tree`), then merge or rebuild in a scratch clone — never the live tree or the sync clone.
4. When upstream **restructured** an area the fork patches, rebuild (fresh upstream + re-port live patches) rather than merging old-shape commits onto the new architecture.
5. Verify every ported patch survived by signature grep in the merged tree.
6. Container-validate (build + one-shot chat round-trip) before any live swap.
7. After the swap, check every platform adapter actually connected — signature-verified patches don't prove the platform extras came up.
