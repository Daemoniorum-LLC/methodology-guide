# Critical account deletion

Fictional teaching excerpt · [Context](../methodologies/index.md#examples)

**ERASE-SPEC.md · v0.1.0 · Draft · 14 December 2026 · SEED-9 · Read at A20.**
Companion [ERASE-SPEC-human.md](ERASE-SPEC-human.md). Critical under rule 1 for private
data, permissions and irreversible writes. First draft. S1 pending. One phase.

**Mira at S0.** “I want to leave the catalogue and know when my saved list is gone.”
This variant has accounts. Public cards remain. Only the signed-in owner can remove their account.
Scope assumes one catalogue database and an independent append-only deletion journal (the restore ledger).
No exports, mail or third-party processors. Confirm the inventory and retention policy before S1.

**Contract.** Propose a confirmation showing the loss and backup period, with Cancel initially
focused. Ask for S2 on each choice. Authenticate the owner from the session. Lock the owner,
then durably append a deletion order before erasing any rows. The journal assigns a sequence,
records actor, action and time and immediately denies access and saves for that owner.
Every access path must consult it and fail closed if unavailable. Remove account, sessions
and list in one local transaction. Retry pending orders idempotently after interruption.
Confirm completion only after the transaction commits. Lost responses require support to
check state before claiming success. Cancel is available only before submitting the order.

#### Deletion inventory

| Data | Kind and purpose | Store and readers | Retention and disposal | Forbidden destinations |
|---|---|---|---|---|
| Session, authentication proof and single-use token | Secret, verify owner | Protected request to account service | Discard proof and token after use, revoke sessions on deletion | Logs and cache |
| ID, email, verifier and saved IDs | Private account and list | Catalogue database, scoped service credential | Remove on deletion | Logs and exports |
| Encrypted snapshot | Private recovery copy | Backup vault, dedicated restore identity | Destroy by day 30 | Production before reconciliation |
| Keyed actor and owner IDs, delete action, time and sequence | Restricted audit and restore record | Independent journal, service appends, restore worker and auditors read with distinct credentials | Purge on day 31 after completion if snapshot disposal is verified. Otherwise purge immediately upon verification. | General logs and clients |
| Outcome counts | Aggregate monitoring | Operations metrics, operators | Delete after seven days | Individual profiles |

**Recovery.** Disable writes and isolate the restored snapshot. Obtain the authoritative
high-water mark through the failure point from the independent journal service after fencing
writers. Verify complete authenticated coverage from the snapshot checkpoint to that mark.
Apply every deletion including pending orders. Verify the second owner is intact. Never use
a restored local sequence as proof of freshness. Keep the service closed on missing, stale,
expired or unverifiable coverage. Roll back application code only with these guards intact.

**Phase 1 scenarios.** Given two synthetic owners with 100 entries each and a shared public
card, vary one condition at a time. Retain sanitized counts and outcomes.

- Ph1-AC1. Given authentication older than five minutes, when deletion is requested, then reject with no writes.
- Ph1-AC2. Given a forged request token, when deletion is requested, then reject with no writes.
- Ph1-AC3. Given a consumed token, when replayed, then reject without another order.
- Ph1-AC4. Given a supplied owner ID, when submitted, then reject with no writes.
- Ph1-AC5. Given the confirmation, when cancelled, then all data stays intact.
- Ph1-AC6. Given a valid order, when committed, then only that owner disappears and all their sessions fail.
- Ph1-AC7. Given a pending order, when an old client saves, then deny the write.
- Ph1-AC8. Given a journal outage, when deletion is requested, then fail closed without erasure.
- Ph1-AC9. Given a durable order, when a local write fails, then roll back local rows and keep access blocked.
- Ph1-AC10. Given interrupted cleanup, when retried, then finish exactly once with one audit order.
- Ph1-AC11. Given a committed deletion, when the response is lost, then support sees completion.
- Ph1-AC12. Given total catalogue loss and an older backup, when restored with current coverage, then the deleted owner stays absent and the other owner matches.
- Ph1-AC13. Given total loss and a present but stale journal copy, when restored, then reopening is blocked.
- Ph1-AC14. Given no authoritative checkpoint, when restored, then reopening is blocked.
- Ph1-AC15. Given a gap below the checkpoint, when restored, then reopening is blocked.
- Ph1-AC16. Given a keyboard user, when confirmation opens, then Cancel has focus and consequences are announced.
- Ph1-AC17. Given a completed deletion, when logs are inspected, then only restricted audit data identifies the actor.
- Ph1-AC18. Given an expired snapshot, when retention runs, then the snapshot is destroyed before its covering journal records.
- Ph1-AC19. Given ten concurrent owners, when each confirms once, then each finishes within two seconds in staging.
- Ph1-AC20. Given a rolled-back write, when five minutes elapse, then operations has an alert.

#### Deletion quality profile

| Area | Target and verification |
|---|---|
| Security | No unauthorized orders, AC1–4 |
| Privacy | No credentials or raw IDs in logs, AC17–18 |
| Performance | Two seconds per owner, AC19 |
| Resources | One cleanup transaction per successful first attempt, trace AC19 |
| Reliability | No duplicate orders or premature reopening, AC8–15 |
| Observability | One outcome per attempt and alert within five minutes, AC20 |
| Accessibility | WCAG 2.2 AA and understood consequences, AC16 and representative user observation |
| Integrity | Compare both owners and public cards, AC5–6 and AC12 |
| Compatibility | Reject stale saves from older clients, AC7 |

**Residual decisions for Mira.** Can encrypted copies remain for 30 days after erasure?
Recommend the shortest tested retention and disclosure before confirmation.
May pseudonymous audit records outlive the backup? Recommend one additional day with restricted
access and expiry checks. Can an unavailable journal keep the service closed? Recommend yes
until coverage is proven. All decisions remain pending.

**Stop conditions.** Require full regression, UI evidence, independent final review with
findings and resolutions, and a total-loss rehearsal before S4. All are outstanding.
Observe representative users explaining the irreversible step before release. Require separate
named human release authorization for the exact artifact even after merge.
