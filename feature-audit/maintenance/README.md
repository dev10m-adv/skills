# Improving the feature-audit skill

For use after an audit report is finished, never during an audit. The goal is
a skill that grows from real audits, not from assumptions.

The source of truth is <https://github.com/dev10m-adv/skills>. Make changes in
a clone of it, not in an installed copy. The repository is public, so nothing
from an audited project goes into it.

| File | Holds |
|---|---|
| `candidates.md` | Proposed changes and their status. None of them is a rule |
| `history.md` | Approved changes, by version |
| `cases/` | Validation cases. Create it with the first real case |

## Always

- Only the user approves a change to the skill.
- A candidate has no effect on any audit until it is approved and added.
- An audit uses one version of the skill from start to end.
- Project-specific findings stay in the project's own audit report.
- Open candidates stay in the local clone. Commit an entry only after the
  user has decided on it.
- No hypothetical rules, examples, scripts or cases. Each one starts from
  something that happened in an audit.

## 1. Record

Take each entry from the report's "Skill feedback", and anything learned
later: a finding the user rejected or corrected, or a problem found in a
feature that was already audited.

If a finished report has no "Skill feedback" section, say so to the user. Do
not fill it in from memory.

## 2. Find the real cause

Check in this order and stop at the first that fits:

1. **Not enough evidence.** Facts were missing: a caller, a test or part of
   the path was not read. Read it and correct the report.
2. **Incorrect reasoning.** The facts were there and the rule is clear, but it
   was applied wrongly. Correct the report.
3. **Project-specific.** The lesson holds only because of this project's
   product, tools or agreements. It belongs in that project's docs or tests.
4. **Weakness in the skill.** With the right facts and careful reading, the
   skill still gives no answer, an unclear answer or a wrong one.

Only the fourth can become a candidate. To tell 2 from 4, read the rule again
exactly as written, without knowing the intended meaning. If separate agents
misread the same text in the same way, the wording is probably the cause.

## 3. Evaluate

Judge the three together. No fixed count, severity or size decides.

- **Evidence:** what happened, and does it show a real problem or a wrong
  result? How often it happened and how much harm it did add weight, but
  neither is required.
- **General applicability:** does it still make sense without project, product
  or technology names? Is the cause a general one? Say where it was seen, and
  what is still assumed about other projects.
- **Usefulness:** would it change what an audit reports or recommends? Is that
  worth one more thing to read?

If one of them is weak, leave the candidate open or reject it, and write why.

## 4. Choose the smallest change

Take the first that solves it:

1. Reword, merge or remove an existing rule.
2. Add an example to an existing file in `references/`, when the rule is right
   but easy to misread.
3. Add a rule to `SKILL.md`, when it changes what counts as a finding.
4. Add a reference file, when the detail is needed only in some audits.
5. Add a script, when the check is mechanical, always gives the same answer,
   and is worth maintaining.

## 5. Write

- Say what must be true and when it does not apply. Mark it Must or Default.
- Name the closest existing rule and why it is not enough. If that is hard to
  say, change that rule instead.
- Say each thing in one place, and link to it from elsewhere.
- Use no names, code or data from the audited project.

## 6. Validate

Work on a copy, so the skill in use does not change.

1. Build cases from what really happened, rewritten without project details:
   one the change should catch, and one that looks similar but is correct.
2. Give the copy and the cases to an agent that does not know the lesson or
   the expected result.
3. Check that it reports the first, leaves the second alone, and still gives
   the expected results on older cases.
4. If it fails, change the wording or drop the candidate. Do not change the
   expected result to make it pass.

For a change with no effect on findings, such as a typo, say that validation
was not needed.

## 7. Approve and add

1. Show the user the old text, the new text, the evidence, the validation
   result and what is still unproven.
2. After a clear yes, add that one change, raise the version in `SKILL.md`
   and write it in `history.md`.
3. Keep its cases in `cases/`.
4. Update the candidate's status. Keep rejected ones with the reason, so the
   same idea is not raised again without new evidence.
5. Read the full diff for project names, code, paths and personal data. Then
   commit the change on its own and push it to the repository.
6. Replace the installed copy with the pushed version, when no audit is
   running.
7. Name earlier audits the change could affect. The user decides whether to
   check them again.
