# Standard catalogue search

Fictional teaching excerpt · [Context](../methodologies/index.md#examples)

**FIND-SPEC.md · v1.0.0 · Draft · 13 December 2026 · SEED-8 · Read at R8.**
Companion [FIND-SPEC-human.md](FIND-SPEC-human.md). Standard under rule 3. This extends a public
list without changing its contract. One phase. First draft. S1 and visible choices pending.

**Mira at S0.** “I want to find a mint I can plant in shade without losing my place in the catalogue.”

**Model and contract.** A card has an immutable ID, display name and boolean shade flag.
The loaded snapshot holds at most 100 cards with names up to 80 characters. A match contains
the trimmed query in its name, ignoring ASCII case. Other characters compare literally.
An empty query matches every name. Apply the shade condition as an intersection. Keep source
order and duplicate names. Never fetch another page. Unlike the shade-only example, this
request includes text search.

**Proposed interface.** Ask separately about “Find seeds”, “Shade only”, the unchecked default,
“Clear” and the empty message “No seeds match”. Apply immediately so a second submit action
is unnecessary. Keep focus in the edited control. Clear resets both fields and focuses search.
Ask separately about “Catalogue unavailable”, “Use 64 characters or fewer” and the
count pattern “1 seed” or “N seeds”. Announce the count politely. On invalid card data, show “Catalogue unavailable” instead of a partial list.

**Data and threats.** The browser reads public cards from the existing loader. Treat names and
queries as untrusted text. Use literal comparison and text nodes. Keep the query and flag only
in page memory until reset or close. No analytics, URL changes, storage or requests.
Reject queries above 64 characters with a visible explanation and retain the last valid list.

**Phase 1 acceptance and quality.** Start with Mint (sun), Apple mint (shade) and Fern (shade).
Run each check against the unfiltered baseline first. Keep the failing observations.

Each row is a separate scenario. Given the sample cards unless specified, perform one action.

| Criterion | Given | When | Then |
|---|---|---|---|
| Ph1-AC1 | All cards | Enter “ MINT ” | Both mints appear in source order |
| Ph1-AC2 | Both mints | Select shade | Only Apple mint remains |
| Ph1-AC3 | Filtered list | Clear | Original IDs and order return unchanged and search has focus |
| Ph1-AC4 | All cards | Enter “rose” | Zero and “No seeds match” appear |
| Ph1-AC5 | Empty snapshot | Load | Count is zero |
| Ph1-AC6 | Missing shade field | Load | Only the unavailable error appears |
| Ph1-AC7 | All cards | Enter 64 letters | Query runs without length error |
| Ph1-AC8 | Valid list | Enter 65 letters | Length message appears and prior list remains |
| Ph1-AC9 | Length error | Shorten to “mint” | Error clears and both mints return |
| Ph1-AC10 | 100 cards | Edit one query | At most 100 visits and no requests |
| Ph1-AC11 | Markup-like name | Search for literal markup | Text remains inert |
| Ph1-AC12 | Synthetic query | Clear | No query copies in storage, history or logs |
| Ph1-AC13 | Keyboard and speech enabled | Select shade | Focus stays and the new count is spoken |

#### Search quality profile

| Area | Target and verification |
|---|---|
| Security | Inert names and queries, AC11 |
| Privacy | Zero persisted copies, AC12 |
| Performance | Single pass over 100 cards, AC10 |
| Resources | No network calls, AC10 |
| Reliability | Recover on the next valid edit, AC8–9 |
| Observability | Visible count and distinct failure states, AC4–6 |
| Accessibility | WCAG 2.2 AA, AC3 and AC13 with a silent negative control |
| Integrity | Compare original card bytes and order, AC1–3 |
| Compatibility | Repeat AC1–13 in each agreed desktop browser at 320 CSS pixels and full width |

The count and error state expose outcomes. No server monitoring changes apply to this local operation.
No migrations or external interface changes. Verify the loader bounds before build. Resolve the wording
and supported browser list with Mira. Run the full regression suite and capture S3 evidence.
No execution evidence yet. Record each result in the [audit](../templates/COMPLIANCE-AUDIT.md) and bind the
[review](../templates/CODE-REVIEW.md) to the tested revision.
