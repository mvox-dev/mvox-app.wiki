# In-collective contact-subset visibility

- **Status:** Accepted · 2026-08-05
- **Deciders:** Mihkel · PO Gama
- **Labels:** [accepted] · mechanics [verified]

## Decision
Within a collective, members see each other's **contact-info subset**; sensitive fields stay **private**.

> **SUPERSEDED 2026-08-06 — the field list only.** The original list read: shared `name`, `email`, `phone`; private `idcode`, `birthdate`, `notes`. **`phone`, `idcode` and `birthdate` do not exist in canonical v4E `person`** — the list asserted something false about the schema, which is why this is a correction and not a qualification.
>
> **The current list:** shared `name`, `email` · private `notes`.
>
> **The shape of the decision is unchanged and is not superseded** — a subset shared in-collective, sensitive fields private, achieved through per-property sharing on one person type. Only the enumeration was wrong.
>
> Ruled by Mihkel 2026-08-06 ("narrow the model to existing fields") when slice-3 grooming surfaced the gap. The alternative was proposing the missing fields to canonical v4E by PR; he chose to narrow rather than to extend the shared schema. Should those fields ever be wanted, that is the route — and it is a decision outside mvox, not a PO sign-off.

## Why
`domain` sharing on the whole person would expose every populated property. Entu supports **per-property sharing on the property definition**, so the person type can expose the contact subset at `domain` while holding sensitive fields at `private` — on one person type, no separate entity.

## Consequences
- The person type's prop-defs are set at type-creation: `name`/`email` → `domain`; `notes` → `private`. No runtime `_sharing` changes needed (avoids the write-time-snapshot re-aggregation cost). *(Field list corrected 2026-08-06 — see the marker above.)*
- **The person entity itself is `domain`**, which is a deliberate divergence from canonical — recorded separately in [Person sharing posture](Decision-person-sharing-posture-divergence).
- No live PII is at stake during the build — see [Import is last](Decision-import-is-last).

## Provenance
Mihkel refined the "members see details" ruling to the contact subset, 2026-08-05. Mechanism **verified from source** — see `docs/architecture/entu-rights-and-visibility-model.md`.
