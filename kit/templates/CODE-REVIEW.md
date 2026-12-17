# [Component] review

**Worst category and score** — [lowest touched score, reason and needed action]

[Author, reviewer, date, phase, review level, rule, reason, spec version and audit]
[Base, digest algorithm, reproducible command,
digest and exact exclusions. Only the exact regular review records for this work may be excluded. Check excluded edits separately on every push.]

## Review map

Review every category against the method in docs/methodologies/CODE-REVIEW.md §6. Score each touched area
from 1 to 5. Explain any exclusion. Recheck the digest before each push.

| Category | Touched | Score | Evidence or reason |
|---|---|---|---|
| Correctness | [yes/no] | [score] | [proof or reason] |
| Design and placement | [yes/no] | [score] | [proof or reason] |
| Simplicity | [yes/no] | [score] | [proof or reason] |
| Reuse | [yes/no] | [score] | [proof or reason] |
| Conventions | [yes/no] | [score] | [proof or reason] |
| Tests | [yes/no] | [score] | [proof or reason] |
| Performance and resources | [yes/no] | [score] | [proof or reason] |
| Security and privacy | [yes/no] | [score] | [proof or reason] |
| Observability | [yes/no] | [score] | [proof or reason] |
| Maintainability | [yes/no] | [score] | [proof or reason] |

## Findings and evidence

[Severity, location, impact, action, owner, resolution and retest]
[Regression, live checks, deliberately failing controls, UI evidence and S3]
[Critical only — independent reviewer, findings,
recovery steps, rehearsal results and evidence]

## Could not verify

[Missing checks, impact, responsible person and next action]

## External decision record

Set this link before review — [stable link]

Record the exact head, base and tested result tree in the linked record.
Keep those identifiers and subsequent decisions outside the reviewed revision.
For S4, record the named human signer, scope, decision and time there.
If any identifier changes, repeat review, checks and S4.
Record any authorized executor, permissions, branch, permitted actions,
expiry, verified merge result and follow-up in the same external record.
For Critical work, bind the independent review to that final revision.
Keep release approval separate and record the human decision, artifact
digest, scope and time.
