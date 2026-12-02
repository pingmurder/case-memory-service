# Case Memory Service — Phase 2 Review (2026-12-02)

Pilot launched 2026-10-24. Spec review trigger: ~30 days or ~50 events, whichever first.
Review run 2026-12-02 at day 39 (30-day trigger passed ~2026-11-23), at Brian's request.
Spec: ~/workspace/case-memory-service/SPEC.md. Stores: ~/workspace/harley-repo/ops-cases/ (Harley lane), ops-cases-claude/ (Claude lane).

## Log summary (the spec's Phase 2 evidence)

Total events: 11 (Harley lane 9, Claude lane 2). By type:

| Event | Harley lane | Claude lane | Total |
|---|---|---|---|
| reminder | 1 | 0 | 1 |
| retain (incl. one logged as "create") | 4 | 0 | 4 |
| replicate | 2 | 2 | 4 |
| revise | 2 | 0 | 2 |
| retrieve_hit | 0 | 0 | 0 |
| retrieve_miss | 0 | 0 | 0 |
| friction | 0 | 0 | 0 |

Last event: 2026-10-28. Every event in both lanes was authored by Harley, including the Claude lane's two replicates. Claude has contributed zero cases and zero log events; no LOG-local.jsonl exists on de40.

## Scorecard against the spec

- **Seeding (Phase 0 target 15–25 cases): MISSED.** 4 cases in Harley's lane (3 seeds + 1 retained Oct 27), 2 replicated into Claude's lane. Domains used: 3 of 7 planned (server-access, browser-routing, dns-email). Showz, commerce, documents, job-boards never got a case.
- **Reminder count (headline metric): UNMEASURED, and the loop was bypassed.** One reminder logged, ever (the backfill that prompted the pilot). Since Oct 28, at least three Brian corrections about covered routines were automatic Retain events under the spec and the AGENTS.md rule, and none produced a case: the commission-manifest pattern (flagged by Brian 2026-11-26, fixed via AGENTS.md + make_manifest.py), the mechanical-manifest rule (2026-11-28), and the de40 blanket docker-kill lesson (2026-12-01, recorded in MEMORY.md). Each landed in AGENTS.md, a skill, or MEMORY.md instead.
- **Hit rate: UNMEASURED.** Zero retrieve_hit events logged, yet the underlying routes (Porchlite, de40 SSH) are used constantly. Retrieval in practice happens through the AGENTS.md routing index and the local-porchlite-access / local-de40-access skills, which are injected into context every turn. The `uses` counters on the cases were never incremented after creation (still 3/1/1/1) and `last_verified` still reads 2026-10-23..27 on every case.
- **Freshness: STALE BUT NOT YET BREACHING.** All cases last_verified 2026-10-23..27 (36–40 days at review). The spec's 60-day line is not crossed, but only because nothing checks it.
- **Cross-agent sync: FAILED SILENTLY, FIXED IN THIS REVIEW.** The de40 read copies at the server-side ops-cases copies were still the Oct 24 12:36 sync and were missing the Oct 27–28 wrong-tab case entirely. Re-synced 2026-12-02 during this review and verified: all 6 case files plus indexes now present on de40.

## Phase 2 decision (per the spec's own test)

The spec's test: if retrieve_miss + friction stay near zero and hits dominate, the files are enough and no API gets built; if cross-agent lookups and friction pile up, that is the case for the service.

Neither branch's evidence exists, because the measurement died in week one. What the 39 days actually show is different: there is no observed retrieval friction for a service to fix (nobody, including Claude, ever needed a lookup the files could not serve), and the real failure was activation and discipline in a store that sits outside the always-in-context surfaces. An API on de40 would have served the same unread cases faster.

**Verdict: DO NOT BUILD the Phase 2 API service.** The bottleneck was never retrieval technology.

## Recommendation (lane rec)

Downscope, do not revive as-is:

1. **Close Phase 2 permanently.** No FastAPI/FTS service.
2. **Keep the case files as the deep-reference layer** behind the AGENTS.md routing index (one-line answer in context, full recipe in the case). That two-tier shape is what actually worked.
3. **Retire per-event LOG.jsonl logging.** It produced 11 events and no signal after day 4. Replace with one check at each monthly review: cases touched, corrections received.
4. **Keep the one rule that matters, and enforce it where the work happens:** a Brian correction about a covered routine updates the routing index or skill AND the case in the same session. This rule already exists in AGENTS.md; Nov–Dec proved it needs the case step done at correction time, not remembered later.
5. **Sync de40 read copies on any case change** (push-on-change already says this; the Oct 28 change never made it, which is how the copies went 5 weeks stale).

Alternative if Brian prefers: formally retire the pilot, fold the 4 cases' recipes into the two skills and AGENTS.md wholesale, and delete the store. The cost is losing the per-case Situation/Diagnosis/Warning structure and the git audit trail per recipe.

## What the pilot did prove

- The two original reminder offenders (Porchlite routing, de40 SSH routes) have not recurred as Brian reminders since the routing index + skills + cases landed together. The fix worked; the credit belongs to the always-in-context layer, with the cases as its backup.
- The case format itself (recipe + warning, frontmatter status/uses) held up fine on the 4 cases written. Nothing about the format caused the stall.
