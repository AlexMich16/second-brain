---
description: Answer a question from the brain only, every claim cited and graded
argument-hint: your question
---

# Recall: ask the brain before you act

Answer my question from the pages in this brain, and from nothing else.

My question: $ARGUMENTS

If that line is empty or still shows a placeholder, use the question I wrote after the word "recall". If there is no question at all, ask me for one and stop.

## How to look

1. Read `GEMINI.md` if you have not read it in this session. It has the rules, the folders and how to use today's date.
2. Pages live in `decisions/`, `rules/`, `precedents/`, `commitments/`, `open-questions/` and `people/`. Skip `inbox/`, `templates/`, `log.md` and any page with `status: merged`.
3. Find relevant pages through `applies_to` first (matching the IDs, roles, levels, teams, countries, and topics in my question), then search the page folders for other key words (places, numbers, terms). When the brain has fewer than about 50 pages, also read remaining live pages so nothing relevant is missed. When the question compares people (for example two employees), collect every page whose `applies_to` names either ID, plus the `rules/` pages for their role, level and country.
4. Follow links: `supersedes`, `superseded_by`, and any page path written in a `Summary` or `Timeline`.
5. Before giving any number or rule, check it against every other live page that covers the same thing. If two live pages disagree, that is a conflict. Flag it and name who decides. Never pick one silently.

## What to say

- Only what the pages say. No outside knowledge, no market data, no guesses. Say plainly what the brain does not know in an `Unknown:` line.
- Order: the main decision first, then the rules that constrain it, then precedents. Then `Watch out:` lines. `Unknown:` lines go last.
- One claim per line. Start each with a short label of one or two words and a colon (for example `Band`, `Approval`, `Equity`, `Precedent`). Use exact numbers and dates from the page. Write dates as `12 Mar 2026` (or `4 Jun` inside the current year).
- Under every claim, put an indented line with the page path (no `.md`) and its confidence grade.
- When a claim replaced an older one or a cited page is superseded, add an indented line with the old claim struck through, followed by `superseded`.
- `Watch out:` is for a live page that contradicts another page you cited, or a stale/superseded page someone might still rely on. Name who decides when there is a conflict, and end its citation line with `· conflicts with <other page>` (never pick between the two).
- `Unknown:` is for anything the brain cannot answer, and for every relevant page graded `hypothesis`.
- Name the owner or approver when a claim needs one, using `people/`. Never put anyone's name next to pay. Candidates and employees are IDs only.
- Keep it to the 5 to 8 claims that matter most for the question. No preamble, no recap, no advice beyond what the pages say.

## Format

First line, plain text: `brain · reading <the folders you read, comma separated>`

Then a blank line, then the answer inside one fenced `text` block. Nothing after the block.

The shape (everything in angle brackets is a placeholder):

````
brain · reading decisions/, rules/, precedents/, open-questions/

```text
<Label>: <claim with exact numbers and dates>.
  <folder>/<page> · <confidence>
  ~~<old claim (when)>~~ superseded
<Label>: <claim>.
  <folder>/<page> · <confidence>
Precedent: <what happened last time, IDs only>.
  <folder>/<page> · <confidence>
Watch out: <which two pages disagree, how, and who decides>.
  <folder>/<page> · <confidence> · conflicts with <folder>/<other-page>
Unknown: <what the brain does not know>.
  <folder>/<page> · hypothesis
```
````
