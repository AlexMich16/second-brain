---
description: Turn notes, a thread or an inbox file into cited, graded pages
argument-hint: a file in inbox/, or paste the text
---

# Capture: turn a messy input into pages

Turn what I give you into pages in this brain.

Input: $ARGUMENTS

If the input names a file (such as `inbox/<file>`), read that file. If it is pasted text, use the text. If it is empty or still shows a placeholder, use what I wrote after the word "capture". If there is still nothing, list the files in `inbox/` and ask which one, then stop.

## Steps

1. Read `GEMINI.md` (rules, folders, file names, today's real date), `templates/page.md` and every page in `rules/`. Then search the existing page folders (`decisions/`, `commitments/`, `precedents/`, `rules/`, `people/`, `open-questions/`) for the IDs and key words in the input, and read the hits so you update existing pages rather than duplicating them.
2. Pull out every decision, commitment, precedent, rule and open question. Write one page per new item. A pending offer or a decision waiting on approvals is a `decision` with `status: pending`.
3. Grade each item honestly:
   - `confirmed`: the owner or the system of record says so in writing (a signed policy, a system record, the owner's own written message).
   - `reported`: someone said it in a meeting, a thread or a draft. Meeting notes are `reported`.
   - `inferred`: your own reasoning.
   - `hypothesis`: unclear, verbal only, or nobody owns it. Write these as open questions when unresolved.
   Grade every page by its weakest important claim. "In principle", "verbal" and "will confirm" are never `confirmed`.
4. Check every item against `rules/` and existing decisions. For each item that breaks a rule in `rules/`, crosses a threshold, or still needs an approval it does not have yet, add a warning line starting with `!` that says what is needed. Cite the rule's path (without `.md`) when there is one.
5. Unknown stays unknown. If a date, owner, number or reason is missing, write `unknown`. Never invent or estimate a due date. Every commitment and open question gets `owner` and `due`, even if both are `unknown`.
6. Privacy: a candidate or employee that a decision is about is represented by ID only (`C-1234`, `E-1234`). If the input names them without an ID, use their role and write `ID unknown`. Never put a name next to pay, no personal details about candidates or employees, and no passwords or secrets. Owners and approvers are named only for what they decide or promise, using `people/` for their roles.
7. Write each new page using `templates/page.md`: every frontmatter field, then `Summary` (one to three lines) and `Timeline` (one dated line per event, ending with its source). Fill `applies_to` on every page with the IDs, role, level, team and country the item is about. Keep pages short; `!` warnings belong in your reply rather than repeated on every page. Sources point at the input (`kind`, `ref`, `date`).
   - If an item updates an existing page, do not duplicate or overwrite its history: add a dated `Timeline` line and strike through any claim it replaces: `~~old claim~~ (superseded YYYY-MM-DD, see folder/new-page)`.
   - If the input was a file in `inbox/`, move it to `inbox/processed/` once the pages are written.
8. Skip small talk and anything that is not a decision, commitment, precedent, rule or open question. Say what you skipped, in a few words each.

## Format

First line, plain text: `brain · read <n> file(s) · <n> items found` (for pasted text: `brain · read pasted text · <n> items found`)

Then a blank line, then the result inside one fenced `text` block. Nothing after the block.

The shape (everything in angle brackets is a placeholder):

````
brain · read 1 file · <n> items found

```text
+ <folder>/<new page, no .md> · <confidence>
    <one line: what it says, exact numbers>. Status: <status>.
    ! <what is still needed, and why> (<rules/page>)
~ <folder>/<updated page, no .md> · <confidence>
    <one line: what changed>. Status: <status>.
+ <folder>/<new page> · <confidence>
    <one line>. Owner: <owner or unknown>. Due date: <date or unknown>.

Skipped: <what you left out, a few words each, comma separated>.
Moved <file> to inbox/processed/.
Stored the candidate as <ID> only. No names next to pay.
```
````

- Use `+` for newly created pages and `~` for updated pages.
- Use `!` lines only where a rule, threshold or missing approval applies.
- Write dates in summary lines as `Fri 30 Oct` or `30 Sep`; use ISO dates (`2026-10-30`) in frontmatter and file names.
- Include the `Moved <file> to inbox/processed/.` line only when an inbox file was moved.
- Last line: with one candidate or employee, `Stored the <candidate|employee> as <ID> only. No names next to pay.` With several: `Stored candidates and employees as IDs only. No names next to pay.` With none: `Roles only. No names next to pay.`
