# Version history

Newest first. For each version: what changed, why, and how it was validated.

## 0.4 (2026-12-30)

- R2 now names the rules that decide which choices are offered and which step
  comes next. S3 now covers temporary resources when a later step fails.
  Added R6 (no made-up values).
- Why: a real audit missed one problem of each kind. The user's later
  questions found them.
- Validated with `cases/permits.md`, one run each by a fresh agent. The 0.3
  text accepted the copied limits, and found the other two only as "no rule".
  The new text met all expected results, also on the older cases. The lessons
  come from one project.

## 0.3 (2026-12-29)

- Added T1 (independent testability), E8 (one cause, one finding), E9
  (behaviour a fix must keep), a view role, and rules for screens in
  `references/ui.md`. R2 now covers early input checks.
- Why: the user asked for independent testability, and a review of earlier
  coding standards showed the other gaps.
- Validated with the two made-up cases in `cases/`, one run each by a fresh
  agent. All expected results were met. U2 and U5 have no case that breaks
  them. Not yet used in a real audit.

## 0.2 (2026-12-29)

- The skills repository is the source of truth. Approved changes are
  committed and pushed there.
- Nothing from an audited project goes into the repository.
- No audit rule changed, so validation was not needed.

## 0.1 (2026-12-29)

- Baseline rules for layers, roles, state ownership, dependency injection,
  scope and evidence, with examples in `references/`.
- Improvement process in `maintenance/`.
- Source: established Clean Architecture and separation of concerns
  principles, reviewed by the user. Not yet validated in a real audit.
