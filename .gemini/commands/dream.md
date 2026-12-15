---
description: Review the whole brain, propose numbered changes for merges, supersessions, conflicts, overdue items and missing fields, then wait for approval
argument-hint: (nothing needed)
---

# Dream: keep the brain small and true

Review every page and propose numbered changes. Change nothing until I say yes.

## Steps

1. Read `GEMINI.md` for the rules and use today's real date to decide what is overdue.
2. Read `log.md` to see what earlier dreams did.
3. Read every page in `decisions/`, `commitments/`, `precedents/`, `rules/`, `people/` and `open-questions/`. Count those pages. Skip `inbox/`, `templates/`, `log.md` and pages with `status: merged`.
4. Look for these, in this order, numbering every proposed change sequentially (`1.`, `2.`, `3.`, ...):
   - `Merge`: duplicate pages about the same thing (same ID, same decision). Say what differs, and which page to keep: the stronger source wins (an offer letter, signed doc, or system record beats meeting notes or threads).
   - `Supersede`: a live page replaced by a newer ratified or confirmed page. Propose marking it `status: superseded`, adding `superseded_by`, and striking through its replaced claim (never delete).
   - `Conflict`: two live pages stating different numbers or rules for the same thing. Quote both and name who should decide (the owner on the stronger page, by name from `people/`, or `unknown` if none). Never pick a winner yourself.
   - `Overdue`: commitments and open questions with `status: open` and a `due` date before today. Give the due date and the owner.
   - `Missing`: any page missing `applies_to`, or any commitment or open question missing `owner` or `due`. Propose the field, filled with `unknown` where the page does not say. Any candidate or employee name in a page also belongs here: propose replacing it with the ID (or `ID unknown`).
   - `Pattern`: a newer page that extends or breaks an existing pattern page, or three or more pages that share a situation no rule covers. Always `inferred`. Suggest a review, never invent a new rule.
5. Leave out everything that is fine. Do not list every hypothesis or every unknown; only items that need a change or a decision.

## Format

First line, plain text: `brain · reviewing <n> pages`

Then a blank line, then the numbered findings inside one fenced `text` block. Nothing after the block.

The shape (everything in angle brackets is a placeholder):

````
brain · reviewing <n> pages

```text
1. Merge     <folder>/<page> + <folder>/<page>
             <why they are the same>. <what differs>. Keep <which> (<stronger source>).
2. Supersede <old page> replaced by <new page>
             <one line>
3. Conflict  <page> says <claim>.
             <page> says <claim>. Ask <owner>.
4. Overdue   <page> · due <D Mon> · <owner> · still open
5. Missing   <page> · <field> · <what to add>
6. Pattern   <the pattern, with counts>.
             inferred · suggest <a review, and of what>

Nothing deleted. Log entry drafted for <D Mon>.
Apply these <n> changes? (y/n, or list numbers to apply)
```
````

- Pad each label to 10 characters so the column lines up cleanly. Leave out any category with no findings.
- Page paths without `.md`. Dates in replies as `30 Sep` or `29 Oct`.
- Hold the log entry as a draft in this format: a `## YYYY-MM-DD · dream` heading, a counts line, one line per approved change, then `Nothing deleted.`

## If I say yes

Apply only what I approved (all changes if I say `y`/`yes`, or only the specific numbered items I select), then add the dated entry to `log.md` above any older entries (newest first).

- `Merge`: fold the duplicate into the kept page. Move every claim and source across; any differing figure stays, struck through, with its source. Turn the duplicate into a short pointer page (`status: merged`, `superseded_by: <kept page>`, one line saying where everything moved).
- `Supersede`: set `status: superseded`, set `superseded_by` to the newer page, strike through the old claim and link it: `~~old claim~~ (superseded YYYY-MM-DD, see folder/new-page)`.
- `Conflict`: add a dated `Timeline` line to both pages naming the other, and create an open question for the owner who should decide. Change no numbers.
- `Overdue`: add a dated `Timeline` line (`overdue, still open`). Leave the status alone.
- `Missing`: add the missing field (`applies_to`, `owner`, or `due`), writing `unknown` for anything the page does not say. Replace any candidate/employee name with the ID and add a dated `Timeline` line noting the redaction.
- `Pattern`: update or create the pattern note (striking through any old count and adding the new one). Keep `confidence: inferred`.

Nothing is ever deleted. After applying, list the files you changed and show the entry added to `log.md`.

If I say `n`/`no`, change nothing.
