# Case Memory Service — SPEC v1 (2026-10-24)

**Origin:** Brian's Foundational Concepts brief on Case-Based Reasoning named the product first: *Case Memory Service v1*, output contract "one adapted solution plus one warning from the most similar failure case," first domain support/infrastructure incidents. This spec builds that product for real, seeded from Harley's own operations.

## Problem

Operational knowledge (workarounds, routes, recipes) currently lives in flat context files (AGENTS.md journal, MEMORY.md). They fail in a specific way: storage works, **activation** fails. The files grow by accretion, stale and current instructions sit side by side at equal weight, compaction thins them, and side chats and other agents (Claude on de40) may never see them. Symptoms Brian has had to correct by hand: Porchlite-vs-hosted-browser routing, SSH-to-de40 workarounds. Every reminder he has to give is a retrieval failure.

## Design decision — storage (Brian, 2026-10-24)

**Cases are files in git.** No database as source of truth.

- Repo: an existing private monorepo; cases at **`ops-cases/`** (top level, outside the sync.sh mirror targets so the archive sync never sweeps them).
- One case per file, Markdown with YAML frontmatter. Git gives the CBR **Revise** step for free as an auditable history: every revision is a commit, superseded recipes stay visible in history but never at equal weight in the working tree (frontmatter `status` + `superseded_by`).
- Retrieval v1 needs no service: ripgrep over the checkout + Harley's memory search + a per-domain INDEX.md. Any AI with repo access can read cases with zero new infrastructure — including when every service is down, which is when cases matter most.
- A query service (Phase 2) may index the same files, but the files remain the truth. If the service and the files disagree, the files win.

## Case format

Frontmatter (all fields required unless noted):

```yaml
id: server-access/server-gateway-stall        # <domain>/<slug>, stable forever
title: de40 unreachable — banner-exchange timeouts via the sandbox gateway
domain: server-access
symptoms: [ssh timeout, banner exchange, connection reset]
status: active                               # active | superseded | retired
supersedes: []                                # case ids this one replaced
superseded_by: null
created: 2026-10-24
last_verified: 2026-10-24                    # last time the recipe was run and worked
uses: 1                                      # incremented on each successful reuse
source: AGENTS.md journal, 2026-09-24..2026-10-24
```

Body sections, in order:

1. **Situation** — the symptom as it presents, in the words a future run will actually see (error text, user phrasing).
2. **Diagnosis** — what is actually happening, and how to tell it apart from look-alikes.
3. **Recipe** — the ordered steps that worked, with exact commands/paths.
4. **Warning** — the most similar failure mode: what not to do, and what this case is *not* (from Brian's brief: the output always pairs a solution with a warning).
5. **Evidence** — dates, runs, links to the journal/memory entries that proved it.

Hygiene: **no secrets in cases, ever** — credentials by pointer only (vault entry, connector, file path on the target box), the same rule as AGENTS.md. Cases name systems and roles, not private details about people.

## Layout — split lanes per agent (Brian, 2026-10-24)

Each agent keeps **its own case store** in the same repo. Lanes are deliberately separate even where cases overlap — an agent's lane holds the cases phrased for *its* symptoms, tools, and vantage point, and replication between lanes is a curated act, not a sync.

```
ops-cases/            # Harley's lane
ops-cases-claude/     # Claude's (de40) lane
  INDEX.md            # per-lane routing table: domain -> case ids, one line each
  TEMPLATE.md         # the skeleton above (same format both lanes)
  LOG.jsonl           # per-lane event log (see Logging)
  server-access/      # ssh, jump routes, magi, winrm, gpu.py
  browser-routing/    # porchlite, hosted browser, per-site routes
  dns-email/          # cloudflare, spf/dkim/dmarc, gmail ops
  showz/              # check/coverage truths, provider states
  commerce/           # walmart cart/order rules
  documents/          # pdf generation gotchas
  job-boards/         # dice/monster/ziprecruiter quirks
```

Domains grow by need; a case lives in exactly one lane and one domain directory, cross-referenced by id in the body when related. **Replication rule:** when a case's Situation can occur in the other agent's work, copy it into that lane (adjusting the Recipe to that agent's tools) and note `replicated_from: <lane>/<id>` in its frontmatter. Divergence between lanes is expected and fine — each lane's `last_verified` only claims what that agent ran.

Write access: Harley commits both lanes. Claude writes his lane by dropping case files into `/home/agent/copilot-review/` on de40 (his standing channel); Harley reviews, commits them into `ops-cases-claude/`, and pushes. Read copies of both lanes are synced to de40 at `/home/agent/ops-cases/` and `/home/agent/ops-cases-claude/` during Harley's routine de40 contacts.

## Push policy (Brian, 2026-10-24)

**Push on change.** Case creates/revisions and log appends are committed and pushed to the Harley repo in the same session they happen — not batched with the archive sync. Freshness for the other agent beats a quiet history.

## Logging (Brian, 2026-10-24 — enabled from day one)

Purpose: track issues with the case system itself, and gather the evidence for the Phase 2 decision (build an API service or not). Per lane, append-only `LOG.jsonl`, one JSON object per event:

```json
{"ts":"2026-10-24T12:30:00Z","agent":"harley","event":"retrieve_hit","case":"server-access/server-gateway-stall","note":"jump route used, worked first try"}
```

Event types: `retrieve_hit` (case existed, retrieved before acting), `retrieve_miss` (covered-domain task, no case found — a seeding gap), `retain` (case created), `revise` (case changed), `reminder` (Brian had to correct/remind — the headline failure signal), `replicate` (case copied across lanes), `friction` (retrieval was awkward, slow, or ambiguous — free-text note). Rules: append, never edit history; log in the same session as the event; commit+push with the change it belongs to. Review: Harley summarizes the log (counts by type, misses, frictions) when Brian asks, and at the Phase 2 decision point — suggested after ~30 days or ~50 events, whichever first. If `retrieve_miss` + `friction` stay near zero and hits dominate, the files are enough and no API gets built; if cross-agent lookups and friction pile up, that's the case for the service.

## The 4R loop, wired to real triggers

- **Retrieve** — at the start of any task touching a covered domain, and *mandatorily* when a run hits a symptom listed in any case's `symptoms`. Retrieval sources, in order: routing index in AGENTS.md (the one-line answer), then the case file (the full recipe), then the journal (the evidence).
- **Reuse** — adapt the recipe; increment `uses` and refresh `last_verified` when it works as written.
- **Revise** — when a recipe fails, is superseded (new route, retired provider), or Brian corrects it: edit the case in the same working session, mark supersession links both ways, commit with the reason. A corrected fact is not done until the case is revised — this closes the loop that flat files leave open.
- **Retain** — a solved incident becomes a case when any of these fire: (a) Brian had to remind or correct Harley about it; (b) the fix took more than one attempt; (c) the same symptom has appeared before; (d) a workaround replaced a previous workaround. Rule of thumb: **a reminder from Brian is an automatic Retain event** — that is the failure signal this system exists to eliminate.

## Consumers

- **Harley** — primary; reads from the local checkout of the repo (harley-repo staging) refreshed by the normal sync flow.
- **Claude on de40** — works from his own lane, `ops-cases-claude/`, read copies of both lanes synced to `/home/agent/ops-cases*/` on de40 (updated during Harley's routine de40 contacts). He writes his lane by dropping case files in copilot-review; Harley reviews, commits, and pushes (see Layout).
- **Future agents** — anyone with repo access; the format is deliberately tool-agnostic Markdown.

## Phases

- **Phase 0 (this spec's delivery):** format + template + INDEX + seed cases mined from the AGENTS.md journal and MEMORY (target 15–25 cases across the domains above; the two reminder cases — Porchlite routing, de40 routes — are seeds #1 and #2). AGENTS.md keeps its routing index as the always-in-context cache of the hottest cases.
- **Phase 1:** Retain/Revise wired into Harley's routine for a month; measure (below). INDEX.md maintained by hand — small at this scale.
- **Phase 2 (only if Phase 1 shows retrieval friction):** a small service on de40 (FastAPI + SQLite FTS over the case files, rebuilt from git on each sync) exposing `GET /cases?q=` for Claude and any agent; write path stays git commits. Embeddings/similarity ranking is an optional Phase 3, and outcome-weighting (cases ranked by verified success rate) is where the Dempster–Shafer brief could later plug in — deliberately out of scope until the file discipline has held for a month.

## Success measures

- **Reminder count**: Brian-originated corrections about covered domains trending to zero. This is the headline metric; log each one as a Retain event with the case it produced.
- **Hit rate**: solved incidents where a case existed and was retrieved before acting, vs. solved from scratch.
- **Freshness**: no active case with `last_verified` older than 60 days in a domain touched that month.

## Decisions (Brian, 2026-10-24 — all resolved)

1. **Path**: `ops-cases/` in the Harley repo — confirmed fine.
2. **Claude uses it too, with split paths** — separate lane per agent (`ops-cases-claude/`), replication where cases overlap (see Layout). Claude writes via copilot-review drops; Harley commits.
3. **Push cadence**: push on change.
4. **Logging**: enabled from day one (see Logging) to track issues and to decide whether an API service is ever needed.
