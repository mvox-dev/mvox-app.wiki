# In-collective contact-subset visibility

- **Status:** Accepted · 2026-08-05
- **Deciders:** Mihkel · PO Gama
- **Labels:** [accepted] · mechanics [verified]

## Decision
Within a collective, members see each other's **contact-info subset**: `name`, `email`, `phone`. Sensitive fields — `idcode`, `birthdate`, `notes` — stay **private**.

## Why
`domain` sharing on the whole person would expose every populated property. Entu supports **per-property sharing on the property definition**, so the person type can expose the contact subset at `domain` while holding sensitive fields at `private` — on one person type, no separate entity.

## Consequences
- The person type's prop-defs are set at type-creation: `name`/`email`/`phone` → `domain`; `idcode`/`birthdate`/`notes` → `private`. No runtime `_sharing` changes needed (avoids the write-time-snapshot re-aggregation cost).
- No live PII is at stake during the build — see [Import is last](Decision-import-is-last).

## Provenance
Mihkel refined the "members see details" ruling to the contact subset, 2026-08-05. Mechanism **verified from source** — see `docs/architecture/entu-rights-and-visibility-model.md`.
