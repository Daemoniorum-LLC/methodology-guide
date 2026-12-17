# [Component] Specification

**Version:** X.Y.Z
**Status:** Draft
**Date:** YYYY-MM-DD
**Parent Spec:** [Optional reference to parent spec]
**Work item:** [key, or "none"]
**Review level:** Critical under rule 1 [reason]
**Read at:** [commit the spec's claims about the code were checked against]
**Companion for human readers:** [spec file name]-human.md, same version (§2.6)

---

## 0. The Human Lead's Words

The human lead's request, quoted verbatim, and each later ruling with its date.
Everything else in the spec answers to this section.

## 1. Conceptual Foundation

Explain the mental model. Why does this component exist?
What problem does it solve? What are the key abstractions?
What are the goals and the non-goals?
Which words does this spec use, and what does each mean here
(the glossary)? Where does this part of the system end (the
bounded context)? See DOMAIN-MODELING.md §2-3.

### Design brief for human-facing work before S1

Separate observations from hypotheses. Link the design system version,
affected components, flow states and measurable scenarios. Keep research
records outside the spec and companion. See UI-UX-DESIGN.md §1.1.

- Task and desired outcome in the person's words, or a labelled hypothesis — [answer]
- People, including someone who encounters a barrier — [answer]
- Context, device, input method and environmental constraints — [answer]
- Current behaviour and evidence, source, date, sample and limitations — [answer]
- Assumption most likely to change the design and a way to disprove it — [answer]
- Cost of error and how the person recovers — [answer]
- Alternatives, decision criteria, recommendation and human ruling — [answer]
- Measure, threshold, denominator, exclusions and response to failure — [answer]
- Project system, version, component and scenario IDs — [answer]

## 2. Type Architecture

Define the types and their relationships. Use pseudocode
or the kit's pseudocode notation, not implementation language.
Where the domain has rules about state, this is the domain model
(DOMAIN-MODELING.md §5).

## 3. Behavioral Contracts

Specify what operations exist and what invariants they maintain.
Focus on observable behavior, not internal mechanics.
Name the commands and events where the domain is modelled that way.

## 4. Constraints & Invariants

List properties that must always hold, numbered P1, P2, ... These become
property tests in Agent-TDD. What is the upper bound on each input size or count?
The quality profile: a testable target for each quality area, or why it
does not apply (§2.7, QUALITY-ATTRIBUTES.md §2).

### Quality profile

| Area | Applies or reason for exclusion | Scope | Testable target | Verified by |
|---|---|---|---|---|
| Security | yes | [scope] | [target] | [criterion or §10] |
| Privacy | [decision] | [scope] | [target] | [criterion or §10] |
| Performance and complexity | [decision] | [scope] | [target] | [criterion or §10] |
| Resources and cost | [decision] | [scope] | [target] | [criterion or §10] |
| Reliability | [decision] | [scope] | [target] | [criterion or §10] |
| Observability | [decision] | [scope] | [target] | [criterion or §10] |
| Accessibility | [decision] | [scope] | [target] | [criterion or §10] |
| Data integrity | [decision] | [scope] | [target] | [criterion or §10] |
| Compatibility | [decision] | [scope] | [target] | [criterion or §10] |

## 5. Error Conditions

Specify what can go wrong and how it should be signaled.
What happens one past the bound stated under Constraints & Invariants,
one past each budget, and when each dependency fails or is slow?

## 6. Integration Points

How does this component interact with others?
What are the trust boundaries — who may call this, and where is that checked?
Which other contexts does it talk to, and who translates between their
words and ours (the context map, DOMAIN-MODELING.md §4)?
Who could misuse this, and how? The threat model, and the data the
component handles (§2.7, SECURITY.md §2, §5). For each system it calls:
timeout, retries, idempotency, behaviour when unavailable, and why it is
needed (QUALITY-ATTRIBUTES.md §6.1). What makes each operation visible
(the signal plan, QUALITY-ATTRIBUTES.md §7.1)?

### Full threat model and data inventory

[Identify untrusted inputs including agent context, capabilities and minimum
permissions, secrets and personal data. Explain the scope under SECURITY.md §2.]

| Boundary | Threat | Mitigation | Abuse scenario | Residual risk or §7 |
|---|---|---|---|---|
| [boundary] | [misuse] | [control] | [criterion] | [risk] |

| Data | Kind | Purpose | Stored where | Readers | Retention and disposal | Forbidden destinations |
|---|---|---|---|---|---|---|
| [item] | [class] | [need] | [location] | [roles] | [rule] | [places] |

### Dependencies and signals

| System | Need | Timeout | Retries | Idempotency | Unavailable behaviour |
|---|---|---|---|---|---|
| [system] | [reason] | [bound] | [limit] | [rule] | [result] |

[For each operation give the signal, safe fields and how to verify it.]

## 7. Open Questions

Acknowledge uncertainty. What isn't decided yet? Give each question
your recommendation; the human lead rules on each at S1.

[List each residual risk separately with a recommendation and S1 ruling.]

## 8. Phases

Each phase as PhN, with its acceptance criteria PhN-ACm (§2.4, §3.4).
Behaviour a user or caller can observe is written as scenarios
(BEHAVIOR-SCENARIOS.md). Each mitigation in the threat model has an
abuse scenario (SECURITY.md §7), and each target in the quality profile
an acceptance criterion.

### Ph1 · [outcome]

- Ph1-AC1 — Given [state], when [one action], then [observable result].
- [Add boundary, failure, abuse, regression and quality checks as applicable.]
- [Record failing controls, verification, evidence location and applicable S2 and S3 decisions.]
- [Identify the independent final reviewer and plan recovery rehearsal or tested restore.]

## 9. Preconditions

Name every fact this spec's phases DEPEND ON, and whether
each has been verified, including the reference environment absolute
targets are measured on. See §2.5.

## 10. Could Not Verify

What the author could not check, and who can, including any mitigation
not yet tested and any target not measured.

## 11. Revision History

One row per version (§9).

| Version | Date | Changes |
|---|---|---|
| [version] | [date] | [summary] |
