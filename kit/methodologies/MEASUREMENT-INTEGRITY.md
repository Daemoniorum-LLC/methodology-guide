# Measurement Integrity

**Version:** 2.2.0
**Status:** Public Domain
**Authors:** Claude (Opus 5) + Human
**Date:** 2026-12-19
**License:** CC0 1.0 Universal (Public Domain Dedication)

---

## Abstract

Measurement Integrity is the practice of establishing that a check **actually
examined what you believe it examined**, and that it is **capable of failing**,
before its result is treated as evidence.

It answers a question orthogonal to the rest of the kit. Agent-TDD
(`AGENT-TDD.md`) asks what a test should assert. Live E2E Verification
(`LIVE-E2E-VERIFICATION.md`) asks where it runs and against what. Compliance
Audits (`COMPLIANCE-AUDITS.md`) ask whether the implementation matches the spec.
All three assume the instrument works. This document does not.

A check can be well-designed by every other standard in this kit and still
report a confident pass having measured **nothing at all**.

---

## 1. Philosophy

### 1.1 Core Principle

**A failing instrument and a passing subject produce the same output.**

`LIVE-E2E-VERIFICATION.md` §1.1 establishes that green tests prove internal
consistency, not that the thing works. This document takes the prior step:
before asking what a green light proves, establish that the light is wired to
anything.

The defect is not that checks are wrong. Wrong checks are discovered quickly,
because their answers conflict with reality. The defect is that checks **fail
silently, and silence is indistinguishable from success**:

| the instrument did this | it reported |
|---|---|
| iterated zero items | "0 failures" |
| errored, with stderr suppressed | "nothing found" |
| read the exit code of a pipe's last stage | "exit 0" |
| matched a glob against the wrong directory | a pass rate over 2% of the corpus |
| ran a binary built from different source | a clean baseline |
| queried a pattern that matches no refs | "enforcement: active" |

Every row is a real incident. None involved a bug in the thing being tested.

### 1.2 Why This Is Not Covered By Testing The Tests

A test of the instrument is itself an instrument. The regress terminates not in
more tests but in a **positive control**: a run where the correct answer is known
to be *failure*, performed with the same instrument, immediately before or after
the run whose answer you intend to trust.

This is the discipline experimental science already uses, and for the same
reason: an assay that cannot distinguish the sample from the blank has not
measured the sample.

---

## 2. The Four Questions

Before a result becomes evidence, answer all four. Each maps to a distinct real
failure; none subsumes another.

### 2.1 Can it fail? — the must-fail probe

**Run the check against a case you know is bad, and confirm it goes red.**

A gate nobody has watched fail is not known to work. Applied to infrastructure
this means *attacking* the control: a GitHub ruleset protecting an archive branch
reported `enforcement: active`, `bypass_actors: []`, `current_user_can_bypass:
never` — and a force-push succeeded, because a pattern ending `/**` matches
nothing. Reading the configuration could not distinguish a working rule from a
decorative one. Force-pushing it could.

The probe must be run **with the same invocation** as the real check. A probe
run from a different directory, against a different binary, or through a
different wrapper tests a different instrument.

### 2.2 What did it count? — assert the denominator

**A pass rate is meaningless without the size of the corpus it ran over.**

An ecosystem test suite reported "6 of 17, pass rate 35%". The correct
denominator was **807**. The script built its category list from relative globs,
so from the wrong working directory it discovered almost nothing — and still
printed a rate and exited zero. A control run against the baseline produced the
same 6-of-17, which looked like confirmation and was in fact the same instrument
failing identically twice.

> **An identical result from a control does not validate a measurement. It is
> equally consistent with both runs being broken.**

Record the count the instrument discovered, compare it to the count you expect,
and treat a mismatch as a failed run rather than a finding. A suspiciously round
or suspiciously perfect number — `0 failures`, `100%`, exactly the limit of a
paginated API — is the tell.

### 2.3 Could it have errored? — never suppress a measurement's stderr

`2>/dev/null` on a command whose *output* is your evidence converts an error into
an empty result, and an empty result into a conclusion.

A check for recent file writes used `find -newermt '-6 minutes'`, which is not a
valid date expression. With stderr suppressed it printed nothing, which read as
"no files written" and very nearly became a report that a benchmark had stalled.
The benchmark was healthy and had written 19 seconds earlier.

Suppress stderr only where noise is expected *and* the exit code is checked
separately. If the output is the evidence, capture stderr and treat any content
as a failed measurement.

### 2.4 Is this the artifact I think it is? — identity before result

**Source, binary, branch, working directory and configuration are five
independent things, and any one of them can be the wrong one.**

- A performance baseline was taken with a compiler built from a *different
  commit* than the checkout it sat in. A worktree holds source and a built
  binary; nothing keeps them in step. Compare the artifact's stamped commit
  against `HEAD` before the run.
- A branch comparison was run against the wrong ref entirely — the diff was real,
  the branch was not the one under review.
- A kernel fault that looked like a defect came from booting the earliest test
  image rather than the release image.
- A binary built while `HEAD` was detached stamps itself `branch: HEAD`; the
  label does not match the directory it was built in.
- A local branch ref can itself be stale, so attaching a checkout to `develop`
  while `develop` is behind its remote puts the **right label on the wrong
  commit**.

State the identity of every artifact in the result. "Tests pass" is not a
finding; "807 of 807 pass, compiler build F (fictional), matching worktree `HEAD`" is.

Identity and layout are different checks. Check identity positively first: the resolved artifact's
stamp, hash or version, its configuration and the account it runs under, failing closed on any
mismatch. Only then may a check on incidental layout (a tool's helper files) report the
difference and continue, unless it touches secrets, spend or isolation. A difference that changes
which artifact or configuration is resolved, such as an install path or an override file, or any
field a result is read from, is identity and fails closed. A lock file is identity.

---

## 3. Structural Rules

These are not style preferences. Each one has silently produced a false pass.

### 3.1 Read an exit code bare

```sh
cmd | tail -5          # $? is tail's status, and tail almost always succeeds
echo "rc=$?"           # reports 0 for a command that failed
```

Capture the status immediately, before any pipe, and inspect the output
separately:

```sh
cmd > out.log 2>&1
rc=$?                  # bare, immediate
tail -5 out.log
```

### 3.2 The check must be able to change what happens next

A verification whose result cannot alter the following action is theatre.
Batching a check into the same unit of work as the action it gates — one script
that decides *and* acts — removes the only thing the check was for. The check
printed "do not proceed" and the action proceeded, in the same command.

Gate first, in a separate step, and read the gate's answer before acting.

### 3.3 Know the shell you are in

Word splitting, array syntax and parameter modifiers differ between shells, and
the difference is silent.

```zsh
for f in $FILES; do ... done    # zsh: ONE iteration, $FILES is one word
```

That loop reported "0 of 25 failing" having parsed nothing. The real answer was
6. Split explicitly — `while IFS= read -r` over a file, or the shell's own
splitting form — and assert the iteration count (§2.2).

### 3.4 An assertion about the child does not constrain the parent

A guard that validates a subprocess's environment says nothing about the
supervisor that spawns it. One such guard terminated the very process tree it
was written to protect, because its subject was not what its name implied.

Name the subject of every assertion explicitly.

### 3.5 Absence of evidence is produced by broken queries

A uniform negative — every item failing, nothing found anywhere, zero matches
across a whole tree — is more often a broken query than a true finding. Before
reporting it, run the query against a case that **must** match (§2.1).

---

## 4. Reporting

A result is reported with the conditions that make it checkable:

1. **What ran** — the exact invocation, including working directory.
2. **What it ran against** — artifact identities and commits (§2.4).
3. **How much it examined** — the discovered count against the expected (§2.2).
4. **Evidence it can fail** — the must-fail probe, or an explicit statement that
   none was run (§2.1).

A claim that omits these is a claim, not a measurement. This applies with equal
force to results reported *by* an agent and results reported *to* one: a model's
completion report, its commit, and its exit code are three claims, not three
proofs.

### 4.1 Reporting a corrected measurement

When an instrument is found faulty after a result was circulated, the correction
states **what the instrument actually measured**, not merely that the number
changed. "The suite discovers 807 tests, not 17; the earlier figure was the
wrong working directory" is useful. "Updated numbers" destroys the information
that makes the next instance recognisable.

---

## 5. Relationship To The Rest Of The Kit

| Document | Its question | Left to this document |
|---|---|---|
| `AGENT-TDD.md` | What should the test assert? | Did the test execute over the intended corpus? |
| `LIVE-E2E-VERIFICATION.md` | Where does it run, against what? | Is the thing it ran the artifact you named? |
| `COMPLIANCE-AUDITS.md` | Does implementation match spec? | Can the audit's own query fail? |
| `CODE-REVIEW.md` | Is the diff correct before it ships? | Was the evidence in the review measured or asserted? |
| `PROJECT-COORDINATION.md` | What did we learn? | A false pass is a lesson with no failure attached to it. |
| `QUALITY-ATTRIBUTES.md` | Does it meet its target? | A budget or growth result reports §4's four items plus the workload and environment it ran at (`QUALITY-ATTRIBUTES.md` §3); a result without them cannot be compared with its target. |

Measurement Integrity is deliberately the smallest of these. It is a
precondition, not a process: it adds four questions and a handful of structural
rules, and it earns its place only because every incident cited above cost real
work and none was caught by the others.

---

## License

This document is released into the public domain under CC0 1.0 Universal.

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-09-17 | Adopted into the canonical set. |
| 1.0.1 | 2026-10-08 | Added the License and Revision History sections. |
| 2.0.0 | 2026-12-13 | Public edition: names no organization, platform or product as a requirement; tool bindings move to the project's adoption profile (ADOPTING.md). This document needed no binding changes; version aligned with the public kit. |
| 2.1.0 | 2026-12-13 | §5: a row for `QUALITY-ATTRIBUTES.md`: a budget or growth result reports §4's four items plus its workload and environment. |
| 2.1.1 | 2026-12-13 | "This canon" and the §5 heading say "kit". |
| 2.1.2 | 2026-12-15 | Use a fictional compiler label in the artifact identity example. |
| 2.1.3 | 2026-12-15 | Update the project coordination reference. |
| 2.2.0 | 2026-12-19 | §2.4 checks identity positively first and fails closed on it, including install paths, override files and result fields; only incidental layout is reported. Lock files count as identity. |
