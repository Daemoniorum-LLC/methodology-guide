# [Component] compliance audit

[Spec and companion paths, versions, phase, level, rule and reason, reviewer, date]
[Implementation revision, environment, suite versions and sanitized rerun instructions]

## Summary

[Overall status from the worst row, examined count and outstanding gaps]

| Criterion and source | Expected | Observed and location | Status | Evidence |
|---|---|---|---|---|
| [Ph1-AC1] | [one behavior] | [actual result] | [GAP until checked] | [link] |

Repeat for all requirements, mitigations, quality targets and properties.
Record unexpected behavior too. Distinguish COMPLIANT, DEVIATION and GAP.

## Scenario coverage

Repeat for each scenario and each outline row. A missing test is a GAP.

| Scenario and row | Test | Seen failing | Status and evidence |
|---|---|---|---|
| [ID] | [test] | [result] | [status and reference] |

## Evidence by requirement

Add one row per applicable item. Explain any empty table. Use the priorities
in COMPLIANCE-AUDITS.md §3.3. Link each result to its evidence.

### Quality targets

| Target | Measured value, workload and environment | Measurement and artifact | Seen failing | Status | Priority |
|---|---|---|---|---|---|
| [bound or rule] | [result or §10 gap] | [run and version] | [control and outcome] | [status] | [priority] |

### Threat mitigations

| Threat and mitigation | Abuse scenario | Test | Seen failing | Status | Priority |
|---|---|---|---|---|---|
| [threat and control] | [criterion ID] | [test name] | [result with control removed] | [status] | [priority] |

### Stored data

| Stored data change | Recovery | Test for migration or restore | Seen failing | Status | Priority |
|---|---|---|---|---|---|
| [change] | [way back] | [migration for reversible steps, restore for destructive steps] | [control and outcome] | [status] | [priority] |

### Interface compatibility

| Interface | Compatibility and S1 ruling for breaking changes | Contract test | Status | Priority |
|---|---|---|---|---|
| [interface and version] | [impact and decision] | [test and result] | [status] | [priority] |

Record a missing recovery path or a breaking change without an S1 ruling
as a HIGH priority GAP.

## Cross-checks

- Companion fidelity and version, examples and diagram currency — [proof]
- Failing controls, regression and applicable live results — [proof and missing coverage]
- Interface choices and evidence — [S2 and S3 scope]
- Code review — [worst score, unresolved findings and unverified items]
- Critical only — [independent review and recovery rehearsal]

## Actions

[Finding, severity, impact, remedy, owner and retest. Record each residual-risk
decision by the assigned human and the exact scope. Missing proof stays open.]
