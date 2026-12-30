# Candidate changes

**Not rules. Do not use these in an audit.** See `README.md` for the process.

Status is open, approved (with the version) or rejected (with the reason).

Format for an entry:

    ## <short name>
    Status:
    Seen in:          kind of feature and date, no project names, paths or code
    What happened:
    Why the skill is the cause:
    Closest rule:
    Proposed change:
    Validation:

## Entries

## Rules that decide what the user can choose
Status: approved (0.4)
Seen in: a multi-step form that creates something, 2026-12-30
What happened: a screen held rules about which options are possible and what
the main button does next. One rule had copies in three layers. The audit did
not report it; the user's later question did.
Why the skill is the cause: R2 allows early input checks, and copied rules
that decide the offered choices were read as such checks.
Closest rule: R2
Proposed change: R2 names the rules that decide the choices and the next step.
Validation: made-up case. The current text accepted the copied limits; the new
text reported them. The older cases gave the expected results.

## Cleanup when a later step fails
Status: approved (0.4)
Seen in: an operation that makes a secret and then stores it, 2026-12-30
What happened: when storing failed, the secret stayed in memory. The audit did
not report it.
Why the skill is the cause: S3 lists only timers, subscriptions, listeners and
background work.
Closest rule: S3
Proposed change: S3 also names temporary resources when a later step fails.
Validation: made-up case. Both texts found it, the current one as "no rule"
and with a note that no rule covers it.

## Made-up values
Status: approved (0.4)
Seen in: a value that identifies a stored item, 2026-12-30
What happened: a branch that should not happen returned a random value that
looked real. The audit did not report it.
Why the skill is the cause: no rule covers it.
Closest rule: none
Proposed change: a new rule, R6.
Validation: made-up case. Both texts found it, the current one as "no rule"
and with a note that no rule covers it. An honest "unknown" was left alone.
