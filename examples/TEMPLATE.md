# Case template

```yaml
---
id: <domain>/<slug>            # stable forever; never rename (link target)
title: <the problem, in the words it presents with>
domain: <domain directory name>
symptoms: [<error text>, <user phrasing>, <observable signs>]
status: active                 # active | superseded | retired
supersedes: []                  # case ids this one replaced
superseded_by: null
created: YYYY-MM-DD
last_verified: YYYY-MM-DD       # last run where the recipe worked as written
uses: 0
source: <journal/memory/session reference>
---
```

## Situation

The symptom as it presents — exact error text, user phrasing, observable state.

## Diagnosis

What is actually happening; how to tell it apart from look-alikes.

## Recipe

The ordered steps that worked. Exact commands, paths, values (never secrets — pointers only).

## Warning

The most similar failure mode: what not to do, and what this case is NOT.

## Evidence

Dates, runs, and links to the journal/memory entries that proved it.
