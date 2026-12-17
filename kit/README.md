# Methodology Kit · Edition 2

Use this Markdown kit with the Edition 2 offline guide or on its own.
Open [the index](methodologies/index.md) to browse all 18 methods.
A text editor is enough. There is no installer or required account.

## Try it on one change

A reader spots “Sun exposre” on a seed card. Can you fix it in one record?
Read the [worked correction](examples/SEED-7.md), then copy the
[Minor record](templates/MINOR-CHANGE.md) and describe your own correction.
If the label changes what someone agrees to, stop and reassess the risk.

| Your task | See how it works | Start your own record |
|---|---|---|
| Correct a localized mistake | [Fix the label](examples/SEED-7.md) | [Minor change](templates/MINOR-CHANGE.md) |
| Add a way to find seeds | [Technical excerpt](examples/FIND-SPEC.md) · [Reader version](examples/FIND-SPEC-human.md) | [Standard spec](templates/STANDARD-SPEC.md) |
| Delete an account and keep it deleted | [Technical excerpt](examples/ERASE-SPEC.md) · [Reader version](examples/ERASE-SPEC-human.md) | [Critical spec](templates/CRITICAL-SPEC.md) |

Classify the whole change with [Lifecycle §1.1](methodologies/LIFECYCLE.md#11-choosing-the-level-of-review).
Choose the highest applicable level. A small diff can still be Critical.
The catalogue examples are fictional excerpts. The [search case study](examples/GUIDE-SEARCH.md)
describes an actual guide problem and the checks that caught it.

## Bring it into a project

1. **Copy the reference.** Put the entire `methodologies/` folder at
   `docs/methodologies/`. Keep the index with the methods. Read
   [Adopting the Kit](methodologies/ADOPTING.md) before changing your workflow.
2. **Name the people and places.** Copy [the profile](setup/PROFILE.md) to
   `docs/PROFILE.md`. Fill in the human lead, decision scopes, branch, evidence
   home and shared coordination log. Review each fallback. Keep private settings
   outside the reference folder. [Sample log layout](setup/COORDINATION.md).
3. **Connect your tools.** Adapt the [agent instructions](setup/AGENT-INSTRUCTIONS.md)
   to those paths and merge the relevant lines into your existing instructions.
   Review them first. Unpacking this kit changes no permissions.
4. **Write the agreement.** For Minor work keep the single record. For Standard
   or Critical work copy the appropriate spec and the [companion](templates/SPEC-human.md)
   into your spec home. For example, name them `GARDEN-SPEC.md` and
   `GARDEN-SPEC-human.md`. Match the versions, replace the prompts and record
   human approval of the intent before building.
5. **Collect evidence.** For Standard and Critical changes, copy the
   [audit](templates/COMPLIANCE-AUDIT.md) and [review](templates/CODE-REVIEW.md)
   into the evidence home. Record actual results and gaps. Keep raw artifacts private.
   Critical changes also need independent review and recovery evidence.

A named human approves the exact revision. Keep that decision outside the
revision it approves. Release requires a separate human decision.

## Keep a verified copy

Compare the ZIP's SHA-256 with the release record before using it. After extraction,
`SHA256SUMS` lists every other file. On systems with GNU coreutils, run
`sha256sum -c SHA256SUMS` from this directory before editing anything.
The internal list detects changed files. Authenticate the download separately.

For an update, unpack the new edition beside the old one, compare
[method versions](VERSIONS.md) and follow the migration checklist in Adopting.
Keep your filled profile, decisions and working records. Retain the previous
copy until the new one works. The guide's update check covers the HTML guide only.

[Public domain dedication](LICENSE.md) · CC0 1.0 Universal
