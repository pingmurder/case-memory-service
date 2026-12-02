---
id: server-access/server-gateway-stall
title: server unreachable — SSH banner-exchange timeouts and mid-handshake resets
domain: server-access
symptoms: [banner exchange timeout, connection reset, egress gateway timeout, ssh hangs]
status: active
supersedes: []
superseded_by: null
created: 2026-10-24
last_verified: 2026-10-24
uses: 1
source: ops journal 2026-09-24..2026-10-24; jump route added 2026-10-24
---

## Situation

`ssh your-server` or the ssh wrapper times out during banner exchange, or the connection to the egress gateway times out. Sometimes several attempts in a row fail over many minutes.

## Diagnosis

The sandbox egress gateway stalls in long bursts, then recovers. The server is fine — it answers other paths (e.g. from a second host, or the web) during the same window. One failure, or five, proves nothing about the server. A second failure mode looks similar: the ssh config missing after a VM redeploy, so ssh reads the wrong config and the bare hostname resolves via DNS to an address the gateway kills. The wrapper resyncs the config on every call, which is why it is the default route.

## Recipe

1. Use the ssh wrapper script (resyncs the ssh config, retries 5x with backoff). Do not use bare `ssh your-server`.
2. If the gateway is in a down burst (repeated banner timeouts), switch to the jump route: `ssh serverjump` (ProxyJump via an unrelated second host you control).
3. If both network routes fail, use the provider's web terminal — only the pane designated for this work; the other panes are production systems.

## Warning

Never report the server as down or blocked from SSH failures alone — verify via an independent path first (the jump route, or a web check of a server-hosted site). And never keep hammering route 1 for tens of minutes once the jump route exists; switch early.

## Evidence

- 2026-10-06: two failures, then 3/3 clean (config resync + retries).
- 2026-10-23: gateway down ~9-minute bursts repeatedly; work landed between bursts.
- 2026-10-24: direct wrapper timed out 5/5 while `ssh serverjump` connected instantly; the pending note was delivered through the jump, checksum-verified.
