---
type: decision          # decision | commitment | precedent | rule | person | open-question
title: A short title that states the decision, not the topic
status: active          # pending | active | ratified | superseded | merged | open | done
decided_by: unknown     # a role, a committee, or a people/ page slug. unknown if nobody said
decided_on: unknown     # YYYY-MM-DD, or unknown
confidence: reported    # confirmed | reported | inferred | hypothesis
applies_to: []          # who and what this is about: IDs (C-1234, E-1234), role, level, team, country
supersedes: none        # path of the page this one replaces (no .md), or none
sources:                # one line per source. kind: meeting | doc | slack | email | system | export
  - {kind: meeting, ref: "name of the meeting, doc, thread or record", date: YYYY-MM-DD}
# Add only when needed: superseded_by (the page that replaced this one, no .md)
# Commitments and open questions also need: owner (a people/ page slug or a role, or unknown), due (YYYY-MM-DD, or unknown)
---
## Summary
One to three lines. Exact numbers and dates. Roles and IDs, never a name next to pay.
A replaced claim stays, struck through: ~~old claim~~ (superseded YYYY-MM-DD, see folder/new-page)

## Timeline
- YYYY-MM-DD · what happened · source
