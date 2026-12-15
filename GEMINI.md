# Second brain

This folder is a second brain. It is a library of decisions for my work in Total Rewards, kept as plain markdown files I own (for example: decisions, approvals, exceptions, policies, and who owns what).

Use today's real date for anything due or overdue.

## Rules

- Unknown stays unknown. Never invent a name, date, number or reason. Write `unknown`.
- Grade every page by its weakest important claim.
- Old claims are struck through and linked to what replaced them, never deleted: `~~old claim~~ (superseded YYYY-MM-DD, see folder/new-page)`.
- When two live pages give different numbers or rules for the same thing, flag the conflict and name who decides. Never pick one silently.
- No personal data about candidates or employees: IDs only (`C-1234`, `E-1234`), and never a name next to pay. Owners and approvers are named only for what they decide or promise. No passwords or secrets.
- Before answering any question about past decisions in my area, check the brain first.
- If slash commands aren't available in this tool, when I say "capture", "recall" or "dream", follow the matching file in `.gemini/commands/`.

## Folders

- `decisions/`: what was decided, by whom, when, on what evidence, and what it replaced.
- `commitments/`: who promised to do what, by when.
- `precedents/`: what happened in past cases, by ID.
- `rules/`: policies and thresholds that constrain decisions.
- `people/`: the owners and approvers who decide or promise things: name, role and what they decide. Never the employees or candidates the decisions are about, and no other personal details.
- `open-questions/`: what nobody has answered yet, who should answer, and by when.
- `inbox/`: raw notes waiting to be captured. Not pages. After capture, move each processed file to `inbox/processed/`.
- `templates/page.md`: the page template.
- `log.md`: one dated entry per dream, newest first.
- `.gemini/commands/`: instructions for `capture`, `recall`, and `dream`.

## Pages

- Every page follows `templates/page.md`: YAML frontmatter (`type`, `title`, `status`, `decided_by`, `decided_on`, `confidence`, `applies_to`, `supersedes`, `sources`), then a `Summary` section (one to three lines) and a `Timeline` section (one dated line per event, ending with its source).
- Add `superseded_by` only when a page has been replaced or merged. Add `owner` and `due` for commitments and open questions.
- `applies_to` lists who and what the page is about: candidate and employee IDs, role, level, team, country. Fill it on every page; it is how `recall` finds every page about one person, role, or topic.
- Confidence grades:
  - `confirmed`: the owner or the system of record says so in writing.
  - `reported`: someone said it in a meeting, a thread or a draft.
  - `inferred`: the AI's own reasoning.
  - `hypothesis`: unclear or verbal only, waiting for an owner.
- Status words: `pending`, `active`, `ratified`, `superseded`, `merged` (a pointer to the page it was folded into), `open`, `done`.
- Source kinds: `meeting`, `doc`, `slack`, `email`, `system`, `export`.
- A replaced claim stays, struck through: `~~old claim~~ (superseded YYYY-MM-DD, see folder/new-page)`.
- Names: owners and approvers are named only for what they decide or promise. Candidates and employees that a decision is about are IDs only (`C-1234`, `E-1234`). Nobody's name ever sits next to what they are paid.
- Link and cite pages by path without `.md`, for example `rules/sign-on-approval`.
- Timeline lines are dated, append-only, and end with the source: `- YYYY-MM-DD · what happened · source`.

## File names

- Lower case, words joined by hyphens.
- `decisions/` and `precedents/`: start with the date it was decided or happened (`YYYY-MM-DD`, or `YYYY-MM` when the day is not known), then a short slug.
- `commitments/`: start with the due date, then the owner's first name and the task: `<YYYY-MM-DD>-<owner>-<task>`. If the due date is unknown, leave the date off: `<owner>-<task>`.
- `open-questions/` and `rules/`: a short slug.
- `people/`: `first-last` (owners and approvers only).
- Candidate and employee IDs in lower case in file names (`c-1234`, `e-1234`) and upper case in text (`C-1234`, `E-1234`).
- ISO dates (`2026-03-12`) in frontmatter and file names. In answers: `12 Mar 2026`, or `30 Sep` inside the current year.

## Commands

- `capture <file in inbox/, or pasted text>` (`.gemini/commands/capture.md`): turn raw input into cited, graded pages.
- `recall <question>` (`.gemini/commands/recall.md`): answer from the pages only, every claim cited and graded.
- `dream` (`.gemini/commands/dream.md`): review the brain, propose numbered changes, and wait for approval before changing anything.
