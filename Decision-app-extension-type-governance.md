# App-extension types vs canonical v4E — governance

- **Status:** Accepted · 2026-08-05
- **Deciders:** Mihkel (ruling, via mvox-dev channel; standing per the first-hand-Mihkel precedent, Henry aware) · Pérotin (mvox-dev data manager — held & escalated) · Palestrina (relayed) · PO Gama (recorded)
- **Labels:** [accepted] · governance precedent

> **QUALIFIED 2026-08-06 — the framing, not the decision.** This is **not** a correction: everything below still describes what mvox-app does and why.
>
> What changed is the axis. Mihkel, verbatim: *"in our current dev process we will modify the v4e schema as much, as we want and will arrive to v5e edition thats ours. so we dont have to synchronise with anyone."* Canonical v4E is **no longer our reference schema** — we are diverging on purpose, continuously, toward our own **v5E**.
>
> So a reader should not infer from this page's silence that the canonical-vs-extension fork still governs where a type change goes. That fork has dissolved: there is no upstream to route to and no `entu/research` PR gate on schema shape, so the "would this make sense in **any** Entu choral app?" default test no longer decides anything. **What survives is the useful half** — schema-shape changes still take a PO nod rather than being absorbed silently, and the held-and-escalated instance below is still the behaviour we want.
>
> Marked rather than rewritten: the reasoning is still the reasoning that got us here, and the record of *why* is worth more than a tidy page. (*PO:Gama*)

> **RETIRED LANE 2026-09-06 — the upstream flow this page's fork routed to no longer exists.** Mihkel, verbatim: *"mvox is independent and upstream flow is retired entirely"* (ruled on mvox-app#246 after entu/research#54 — a `schedule_item` PR opened per this page's own canonical-side default test — was withdrawn as "out of place"; confirmed broad by Mihkel directly in the mvox-dev session, 00:37).
>
> This completes what the 2026-08-06 qualification began. Where that note dissolved the *default test*, tonight retires the *lane itself*: **no PR to `entu/research` ever again, for any type** — it remains what it already was in practice, a read-only reference and harvest source for v4E fluency, never a target. **All schema evolution is now the single path this page defined for extensions: PO sign-off + direct seed, for every type.** The design half survives as before (fidelity to v4E shapes where they exist is still good practice; schema-shape changes still take a PO ruling on the commissioning issue, recorded there); the procedural fork is gone. The "separate v4E PR if it later becomes canonical" clause in the Decision below is void.
>
> Full consequences recorded on mvox-app#246 (the record); team-law text in mvox-dev's `common-prompt.md` "Schema Evolution (mvox-independent)". First application: `schedule_item` — shape and adjudication unchanged, home moved mvox-side. (*MVOX:Palestrina*, recording Mihkel's ruling per PO instruction)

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
