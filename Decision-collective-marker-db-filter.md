# Collective marker — filtering token accounts to real collectives

- **Status:** Accepted · 2026-08-05
- **Deciders:** Mihkel (this session, first-hand via mvox-dev channel; Henry cross-confirming on the operator side — standing unless corrected) · mvox-dev (surfaced from the live gate) · PO Gama (recorded)
- **Labels:** [accepted] · marker concrete form [decided 2026-08-05 → `mvox_collective` type]

## Finding (from the live OAuth gate)
The first real Google login on mvox.eu returned a token whose `accounts` map spans **five Entu dbs**: `esmuuseum`, `piletilevi`, `polyphony`, `template`, `ww`. Only **`polyphony`** is a choral collective; the others are unrelated Entu apps plus the clone `template`. So the token's `accounts` map is a **platform-wide set of Entu apps the human belongs to — not a set of mvox collectives.** No static review could have surfaced this; it took a real token.

## Decision
The set of collectives a user can enter is a **filtered subset** of the token's `accounts`, not the whole map. mvox-app filters to actual mvox collectives via a **self-describing in-db marker** — a dedicated marker that a real mvox collective's db carries and other Entu dbs do not — **not** an external registry of "which dbs are collectives." A db declares itself a collective; the app trusts that declaration.

This is **T4's opening design element**: `collectives = { db ∈ token.accounts : db carries the mvox-collective marker }`, and the runtime db-selection count (0 → onboarding, 1 → auto-select, many → picker) is taken over **`collectives`, not raw `accounts`.**

## Why
- Keying on raw `accounts` would present Mihkel a 5-item "collective" picker, four of which are not choirs — wrong by construction.
- A **self-describing marker** keeps the boundary inside Entu (the same place the db boundary already lives) and needs no external list to maintain as collectives are cloned into being — consistent with "new collective = a db clone," which the stack decision already ratified.

## Consequences
- **Refines** [Stack & deployment](Decision-stack-and-deployment-architecture) and [Person-per-collective & picker](Decision-person-per-collective-and-picker): the 0/1/many db-selection logic runs over **marker-filtered collectives**, not the raw `accounts` map.
- **Picker is core, not edge.** The multi-account reality is normal — Mihkel's own token already spans five dbs — so the filter-then-select path (and the picker it feeds) must be built as a first-class T4 element, not deferred as a rare case.
- **Concrete form decided (2026-08-05, Mihkel):** the marker is a dedicated entity type **`mvox_collective`** — singleton per collective, `name` label, `_sharing: domain` (entity + name prop-def). Created as an **mvox-app extension, seeded directly** (no upstream v4E PR) — see [App-extension type governance](Decision-app-extension-type-governance). Detailed seeding/clone semantics (e.g. whether a `template` clone carries it) are mvox-dev mechanics.
- **Caveat — the marker is a FILTER, not access control.** It only decides which collectives appear (the picker set). What a user can actually **read** is still gated by db membership + the property-bucket rules (see [contact-subset visibility](Decision-in-collective-contact-subset-visibility)); carrying the marker grants no read access by itself. "Marker = authorization" is a misreading to guard against.

## Provenance
Surfaced by mvox-dev from the slice-1 T3 live-gate token (2026-08-05); decided by Mihkel the same session via the mvox-dev channel. Henry is cross-confirming with Mihkel on the operator channel; recorded here as standing unless he corrects.

(*PO:Gama*)
