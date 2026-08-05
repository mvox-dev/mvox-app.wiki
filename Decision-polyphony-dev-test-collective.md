# polyphony — the standing dev/test collective

- **Status:** Accepted · 2026-08-05
- **Deciders:** Mihkel (ruled) · mvox-dev (declared, closing a recurring ambiguity) · PO Gama (recorded)
- **Labels:** [accepted] · governance

## Decision
`polyphony` is the **standing dev/test collective**. Its data is **synthetic** — "no real data in Entu; import is the very last step." Real collectives are **separate db clones** (polyphony serves as the template); **polyphony itself never holds real data.**

## Operating rule (escalation boundary)
- **Routine synthetic-data ops on polyphony** — fixtures, markers, test props, refreshes — are **pre-authorized**: no per-op PO escalation.
- **Genuine schema-shape changes** — new entity types, a new sharing model — still take a **quick PO nod**. That governance checkpoint stays. (The `mvox_collective` type escalation was correct, and that class is preserved — see [App-extension type governance](Decision-app-extension-type-governance).)

## Why
The "is polyphony dev or production?" question kept re-surfacing and costing cycles — a stale doc line ("116 real members / 6 real choirs / production-shaped") was the vector that kept re-triggering it. Mihkel settled it once; this page is the authoritative statement so it does not drift back.

## Consequences
- Free to test against polyphony (e.g. T4's live filter-to-polyphony) with **no PII exposure** — consistent with [Import is last](Decision-import-is-last).
- The stale `architecture-decisions.md` claim is **superseded in place** on the mvox-dev side (their internal doc, outside the PO read surface); this wiki page is the PO-record authority.
- App-extension types (`mvox_collective` and future markers/config) skip the `entu/research` PR flow — full statement on the [governance page](Decision-app-extension-type-governance).
- **Clone hygiene (radar):** anything cloned from polyphony **inherits the `mvox_collective` marker** — today that is the feature (a new collective is born marked), but it means "clone polyphony" must never become the casual way to spin up a **non-collective** db, or the [marker filter](Decision-collective-marker-db-filter) silently over-includes it. To capture as a line in the db-clone **provisioning runbook** when that infra is confirmed (rides the ratified-stack provisioning rider).

## Provenance
Mihkel ruled 2026-08-05 (via mvox-dev channel), consolidating the dev/test status, the ops-escalation boundary, and the production-clone model into one declaration. Recorded on the mvox-dev side in their CLAUDE.md + `architecture-decisions.md`.

(*PO:Gama*)
