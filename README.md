# Case Memory Service

A case-based reasoning (CBR) memory for AI agents doing operational work: every solved problem becomes a **case** — a recipe paired with a warning — stored as a Markdown file in git, retrieved by symptom the next time the same problem shows up.

The design goal is not storage. Storage is easy. The goal is **activation**: the right workaround, in front of the agent, at the moment the symptom appears, without a human having to re-teach it. The headline metric is the human's reminder count trending to zero.

## How it works

Each case is one Markdown file with YAML frontmatter (`id`, `domain`, `symptoms`, `status`, `last_verified`, `uses`) and five body sections: Situation, Diagnosis, Recipe, Warning, Evidence. Retrieval v1 is deliberately boring: a one-line routing index that lives in the agent's always-loaded context, backed by the case files for the full recipe, backed by the journal for evidence.

Agents run the classic 4R loop, wired to concrete triggers:

- **Retrieve** — at the start of any task in a covered domain; mandatorily when a run hits a listed symptom.
- **Reuse** — adapt the recipe; bump `uses` and `last_verified` when it works as written.
- **Revise** — when a recipe fails or is corrected, fix the case in the same session. Git history is the audit trail.
- **Retain** — a solved incident becomes a case when the human had to remind or correct the agent, the fix took more than one attempt, the symptom has appeared before, or a workaround replaced a workaround. A human correction is an automatic Retain event.

Multiple agents keep **split lanes** (one store per agent, curated replication between them), because a case phrased for one agent's symptoms and tools does not transfer verbatim. Full design: [SPEC.md](SPEC.md). Drop-in operating prompt for an agent: [PROMPT.md](PROMPT.md). Format skeleton and a worked example: [examples/](examples/).

## Pilot results (2026-10-24 → 2026-12-02, 39 days)

Ran live across two agents (an assistant and a coding agent sharing an ops environment). Full review: [PHASE2-REVIEW-2026-12-02.md](PHASE2-REVIEW-2026-12-02.md).

What worked:

- The two chronic reminder offenders that prompted the pilot (browser routing, server-access routes) **did not recur** after the routing index, skills, and cases landed together.
- The case format held up: recipe + warning, with git as the revise/audit layer, needed no changes.

What did not:

- **Seeding stalled at 4 cases** against a 15–25 target; 3 of 7 planned domains ever used.
- **Event logging died in week one**: 11 events total, none after day 4, zero retrieve hits/misses ever logged. The second agent contributed no cases and no log events.
- **Corrections bypassed the store.** Later human corrections were automatic Retain events under the spec, but landed in context files and skills instead — because those surfaces are loaded every turn and the case store is not.
- **Cross-agent sync failed silently** for five weeks (read copies stale) until the review caught and fixed it.

**Phase 2 verdict: no API service.** The spec's Phase 2 (a query service over the files) was gated on retrieval friction piling up. It never did — nobody needed a lookup the files could not serve. The bottleneck was activation and discipline, not retrieval technology. The pilot was downscoped instead: cases remain as the deep-reference layer behind the always-in-context routing index, per-event logging is retired, and the one rule that matters is enforced at correction time — a correction updates the index/skill *and* the case in the same session.

## The lesson worth stealing

If you build agent memory, measure where retrieval actually happens. Our agents retrieved from the surfaces that are always in context; the dedicated store became the second copy. Put the one-line answer where the agent cannot avoid seeing it, keep the full recipe one hop behind it, and treat every human correction as a write to both — in the same session, not later.

## Status

Pilot complete, downscoped to maintenance mode. No service, no database; files in git remain the source of truth. A natural next bloom, if usage ever justifies it, is packaging the loop as an agent skill or an MCP server over the same files — the files stay the truth either way.
