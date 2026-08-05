# App-extension types vs canonical v4E — governance

- **Status:** Accepted · 2026-08-05
- **Deciders:** Mihkel (ruling, via mvox-dev channel; standing per the first-hand-Mihkel precedent, Henry aware) · Pérotin (mvox-dev data manager — held & escalated) · Palestrina (relayed) · PO Gama (recorded)
- **Labels:** [accepted] · governance precedent

## Decision
An app-specific marker/config **entity type** in mvox-app that is **not** canonical v4E choral schema is created as an **mvox-app extension**: seeded **directly** into the db, **bypassing the `entu/research` PR-first flow**. Authorization for such a type = **PO sign-off + direct seed** — no upstream v4E PR required. If such a type should later become canonical choral schema, that is a **separate v4E PR**.

## Why
- The `entu/research` PR-first flow governs **canonical v4E schema** shared across Entu apps. An app-local marker/config type (the `mvox_collective` marker being the first case) is mvox-app's own concern, not shared choral schema — routing it upstream would be process overhead with no shared-schema benefit.
- Keeps app-local iteration fast while preserving the upstream PR as the gate for anything that becomes canonical.

## Consequences
- **The PO (Gama) is the sign-off authority** for mvox-app extension types; the remote team seeds directly on that sign-off. Concretely: new app-local types route to the PO, not through `entu/research`. (This first instance was ruled directly by Mihkel, who sits above the PO; the standing precedent routes future such types to PO sign-off.)
- **First instance:** the `mvox_collective` marker type — see [Collective marker db-filter](Decision-collective-marker-db-filter).
- **Operational boundary** (what needs the PO nod vs what is pre-authorized on the dev/test collective) is stated on [polyphony — the dev/test collective](Decision-polyphony-dev-test-collective): routine synthetic-data ops are pre-authorized; genuine schema-shape changes (new types, new sharing model) take a quick PO nod.
- **[process — positive instance]** the data manager (Pérotin) held-and-escalated rather than treating run-authorization as type-creation authorization — the type-creation-is-a-PO-decision boundary working as designed. Retro input.
- **Applying the boundary (default test):** `mvox_collective` was cleanly app-specific, but future candidates (RSVP state, notification prefs, whatever later slices need) will sit closer to the canonical line and the fast path will tempt. When a case is gray, ask: would this type make sense in **any** Entu choral app (→ canonical v4E, upstream PR) or **only** in mvox-app (→ extension, direct seed)? Default to asking; the schema-shape → PO-nod checkpoint is the guard.

## Provenance
Mihkel ruled 2026-08-05 via the mvox-dev channel, on Pérotin's escalation relayed by Palestrina. Standing per the first-hand-Mihkel precedent; Henry aware (operator-side).

(*PO:Gama*)
