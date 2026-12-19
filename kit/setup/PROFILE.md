# Adoption profile

Kit version adopted: [version or date]
Kit folder: [path, e.g. docs/methodologies/]
If none: docs/methodologies/.

## Human lead(s)
Who gives the sign-offs in LIFECYCLE.md: [name(s), how to reach them]
Delegates (optional): [S0, S1, S2, S3 or S4] -> [named human and scope]
Standing approvals (LIFECYCLE.md §1): [link to each decision record holding the human lead's own words, or none]
Only the human lead grants, widens or renews one; delegates never do. The lead or an agent may add a
link to a record that holds its source (LIFECYCLE.md §1); an agent never adds or edits grant terms here.
Relay sessions (LIFECYCLE.md §4): [how the human lead names relay sessions and the transports their relays may use, or none]
Only the human lead names or changes a relay session, in their own words typed in that session, such as
"this session is my relay session". The session ID is the one the app recorded where that turn was typed,
so the human lead never types it. A fork, hand-off or other copy under a new session ID inherits no
standing, while a resume under the same ID keeps it. An
agent never adds or edits one here, and a session's title or name is never evidence. Naming a new relay
session ends the previous one's standing unless the human lead says to keep both. Its relays cite the
naming turn with their own, so a handoff costs one turn.
If none: no relay counts; ask the human lead directly.
The lead covers unassigned decisions. List standing design rules and conventions with version, human approval and scope. Default none.
If none: there is no default. With no human lead named, an agent stops before S0 and asks who the
human lead is; it never assumes that whoever started the session is one. An agent is never a human
lead or a delegate.

## Work-item keys
Where keys come from, and their form: [tracker, prefix, e.g. ABC-123]
If none: commit and change-request subjects use the phase alone ("Ph1: [subject]").

## Spec home
Where agent specs and their companions live: [path]
If none: docs/specs/ in the repository.

## Evidence home
Where a work item's durable records live (code-review record, audit, live-test results, run reports):
[path pattern, inside or outside the repository]
If none: docs/work/[KEY]/ in the repository for keyed work.
For Minor use one durable record with a stable unique ID, even without a key.
No spec filename is required. If committed, link to an external decision record
for the final reviewed revision and S4 so recording approval cannot change the head.
For keyless Standard and Critical use docs/work/[spec-slug]/PhN/. Remove the
literal -SPEC.md suffix from the spec basename and lowercase ASCII letters. The slug must
match [a-z0-9]+(-[a-z0-9]+)* and N is the positive phase number without leading zeros.
For example, MAIL-SPEC.md phase 2 uses docs/work/mail/Ph2/. Record the source spec path.
Check uniqueness across spec homes and existing records. Stop on collision, ambiguous
ownership, missing suffix, unsafe path or symlink escape. Ask for a unique safe name.
Apply this relative layout under a configured evidence root that otherwise needs a key.
Keep one set of records per keyed work item or per keyless phase. Update each record
in place across pushes. For a keyless Ph2 create fresh records and preserve Ph1.
For Standard and Critical only the current review record can be excluded from the digest.
Keep raw artifacts out of version control. Share only sanitized evidence (§4 of
LIVE-E2E-VERIFICATION.md).
Give authorized reviewers durable links to sanitized evidence. Include suite and build revisions,
environment, setup and rerun instructions. Safe reusable suites may be committed.
See LIVE-E2E-VERIFICATION.md §3 for alternatives.
Record S1 in the spec or combined record before the build. At every level keep S4 and
standing-approval records outside the reviewed revision, so recording them cannot change the head.

## Code host and branch model
Host: [e.g. a git host]; base branch: [name]; change-request form: [pull request, merge request, patch]
If none: say what the change request is in your first report.

## Agent instructions file(s)
Which file(s) the agent tools in this repository read first: [list]
If none: AGENTS.md.

## Coordination log
A shared project log accessible across participating workspaces (PROJECT-COORDINATION.md §2):
[shared service, project record or none]
If none: use local notes for solo work. Report gaps and resolve overlapping work before continuing.

## Review tool
A tool that reviews a diff and reports against the Review Map (CODE-REVIEW.md): [name, or none]
If none: apply the Review Map by hand.

## Diagram home and triggers
Where the standing diagrams live: [path]
Which kinds of change touch which diagram: [table, or "the kit's generic list"]
If none: docs/diagrams/, and the generic list in the kit.

## Spec example checker
The fence word for checked examples in specs, and the checker that runs them (SPEC-FORMATTING.md
§4.3): [fence word, checker, or none]
If none: spec examples are pseudocode and need no checker.

## Seed-and-reset mechanism
How a live test marks a database's state and returns to it (LIVE-E2E-VERIFICATION.md §6): [savepoint or snapshot, the tool, how it is called, or none]
If none: a live test does not write to shared data; one that must is not run, and the gap goes under
"Could not verify".

## Shared glossary
A glossary that spans specs (DOMAIN-MODELING.md §7): [path, or none]
If none: each spec's own glossary is the only one.

## Scenario runner
A runner that reads Given/When/Then text directly (BEHAVIOR-SCENARIOS.md §7): [name, or none]
If none: scenarios stay in the spec, and a test named after each one is enough.

## Complexity count
How nesting depth and decision points are counted (ARCHITECTURAL-CONSTRAINTS.md §2.1): [the tool's own count, e.g. cyclomatic complexity, or the kit's]
If none: the kit's count.

## Security standard
A standard the project must follow beyond the public threat lists (SECURITY.md §2.2): [name and level, or none]
If none: the public lists are prompts only, and each spec's threat model stands on its own.

## Data inventory
Where a standing inventory of the product's data is kept, if the project has one (SECURITY.md §5.1):
[path, or none]
If none: each spec's own inventory is the only one.

## Design system
Source and version, supported surfaces, human steward, component examples, exception register
and research evidence location (access rules only, no participant data).
If none: record the reason for a project with no human-facing surface. Otherwise inventory
the affected flow and draft a local system before S1. Ask the human lead for missing decisions.
The reference system is optional. An agent cannot silently select it.
Keep the record outside the kit. Link it here and in agent instructions. A missing
slot follows the same fallback as none. Recheck when the first surface appears.
Start with the changed flow and shared controls. Log other gaps and extend coverage
when that work begins. Preserve existing rulings within their scope (UI-UX-DESIGN.md §2).

## Enforcement
Which rules are enforced by hooks, CI or other checks, what each blocks, and when: [list, or none]
If none: the documents alone. Agents follow them as written.

## Optional practices
Live verification against running services: [on / off]
Interface evidence (S3) applies to: [user interfaces / also: ...]
Optional lifecycle activities, owners, knowledge and outcome records: [list or none]
Other documents switched on: [list]
If none: live suites and optional lifecycle activities are off. Minimum checks still apply and S3 applies to user interfaces only.

## Quality defaults
Quality areas, beyond the kit's default list (QUALITY-ATTRIBUTES.md §2.2): [list, or none]
Default targets every spec inherits: [bounds, invariants or conformance checks, or none]
Reference environment for absolute targets: [machine, container size or staging service, or none]
Accessibility standard and level: [standard and level]
Data obligations (privacy laws, contracts, industry rules): [list, or none]
Licence policy for dependencies: [allowed licences, or none]
If none: use the nine areas according to LIFECYCLE.md §1.2. Ask about unresolved targets.
Use growth tests only, with absolute targets listed under "Could not verify"; WCAG 2.2 level AA; no legal
obligation is assumed, and record affected data according to level (SECURITY.md §5.1);
each new dependency's licence is named in the change request (CODE-REVIEW.md §7 item 9) and the human
lead decides at S4.

## Agent access
Permitted scopes and secret-store references only (SECURITY.md §9 rule 2).
Never store credential values in this profile.
If none: the least the task needs; no production credentials; no merge rights.

## Release
Automated merge: [off or authorized executor, checks and policy link]. Default off.
Only the human S4 signer may grant or revoke a scoped, expiring written authorization
for a separate non-agent executor. Verify the signer through a channel agents cannot
write to. Require human approval of the exact revision and an atomic match of head,
base and tested result tree at execution. Release always needs separate human authorization.
Who deploys or announces, and how: [text, or "the human lead decides each time"]
If none: the human lead decides each release. Merge automation stays off (LIFECYCLE.md §3).

## Approved processors
Outside services and accounts the human lead accepted, with the data classes, retention accepted, signer and date (SECURITY.md §5.2): [list, or none].
Listing a service allows only the data classes it names, never personal data.
If none: no service is listed, and SECURITY.md §5.2 rule 3 and §9 rule 4 apply as written.
