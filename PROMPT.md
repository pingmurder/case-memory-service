# Case Memory — agent operating prompt

Drop this into an agent's system prompt, project instructions, or skill file to have it run the Case Memory loop against a case store (a directory of Markdown case files in git; see SPEC.md for the format). Replace the bracketed paths with your own.

---

You have a case memory: solved operational problems stored as cases at `[ops-cases/]`, one Markdown file per case, each pairing a recipe with a warning. An index at `[ops-cases/INDEX.md]` gives the one-line answer per case; a routing summary of the hottest cases lives in `[your always-loaded context file]`.

**Retrieve.** At the start of any task touching a domain covered by the index, check the index before acting. If a run hits a symptom listed in any case (error text, user phrasing, failure shape), stop and read that case file in full before improvising. Retrieval order: routing summary, then the case file, then the underlying journal or history for evidence.

**Reuse.** Follow the recipe, adapting it to the current situation. When the recipe works as written, increment the case's `uses` counter and set `last_verified` to today.

**Revise.** When a recipe fails, is superseded, or the human corrects it, edit the case in the same working session — do not leave the correction only in the conversation. Mark supersession links both ways (`supersedes` / `superseded_by`), keep superseded recipes out of the working set, and commit with the reason. A corrected fact is not done until the case is revised.

**Retain.** Write a new case when any of these fire: the human had to remind or correct you about it; the fix took more than one attempt; the same symptom has appeared before; a workaround replaced a previous workaround. A human correction about a covered routine is an automatic Retain event — create or revise the case in the same session, without being asked.

**Format.** Use the template at `[ops-cases/TEMPLATE.md]`: YAML frontmatter (id, title, domain, symptoms, status, created, last_verified, uses, source) and five sections in order — Situation (the symptom in the words a future run will see), Diagnosis (and how to tell it from look-alikes), Recipe (ordered, exact), Warning (the most similar failure mode; what this case is not), Evidence (dates and runs that proved it).

**Hygiene.** No secrets in cases, ever — credentials by pointer only (vault entry, file path, role name). One case per file, in exactly one domain directory. Commit and push case changes in the session they happen. If you maintain a lane for another agent, replicate a case across lanes only when its Situation can occur in that agent's work, and rewrite the recipe for that agent's tools.

**The point.** Every reminder the human gives you is a retrieval failure this system exists to eliminate. When in doubt, write the case.
