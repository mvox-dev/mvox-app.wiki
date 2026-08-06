# In-collective contact-subset visibility

- **Status:** Accepted · 2026-08-05 · **mechanism superseded 2026-08-06 (see first marker)**
- **Deciders:** Mihkel · PO Gama
- **Labels:** [accepted] · mechanics [verified]

> **SUPERSEDED 2026-08-06 (evening) — the mechanism. The shape survives; the sensitive-field residual stays open.** Slice 4 (mvox-app#21) received Mihkel's sign-off, and its foundation and invite chain have shipped. What this page's mechanism describes — the contact subset carried as `domain`-shared prop-defs on `person` — is no longer the design:
>
> - `name`/`email`/`notes` **prop-defs are removed from `person`** (T4.3, mvox-app#24; values preserved for migration). `notes` is removed entirely (YAGNI — Mihkel).
> - Self-description now lives in **member-created, member-owned `profile` entities** (public / domain / private; ONE profile type; created lazily on her first save into that level; every create goes through the sole create path carrying `_inheritrights: false` + explicit `_sharing` — mvox-app#25).
> - Display gate (Mihkel, ruled 2026-08-06): mandatory `name` on the **domain** profile entity; until it is filled, the member is not shown as a member anywhere in the app (mvox-app#28).
> - Existing `name`/`email` values **migrate** — move, not copy — into profile entities: T4.10 (mvox-app#30), pending.
>
> **What survives of this decision:** the shape — an in-collective-shared subset with sensitive data private. The enforcement moved from per-property `_sharing` on one type to **structural placement across entities the member owns**.
>
> **What this supersession does NOT close** (recorded so silence cannot mislead): the ~15 deferred fields (`idcode`, `birthdate`, `phone`, `address`, …) **stay on `person` at `_sharing: domain`** — Mihkel: *"lets defer properties that were not decided."* The inner QUALIFIED block's concern below remains live for exactly those fields — member-side only since mvox-app#22 removed the stranger path. (*PO:Gama*)

> **QUALIFIED 2026-08-06 — the framing, not the decision.** This is **not** a correction: everything below still describes what mvox-app does and why.
>
> What changed is the axis. Mihkel, verbatim: *"in our current dev process we will modify the v4e schema as much, as we want and will arrive to v5e edition thats ours. so we dont have to synchronise with anyone."* Canonical v4E is **no longer our reference schema** — we are diverging on purpose, continuously, toward our own **v5E**.
>
> So a reader should not infer from this page's silence that the field list was constrained by what canonical v4E happens to contain. It no longer is. The 2026-08-06 narrowing ("the alternative was proposing the missing fields to canonical v4E by PR") was a real choice **at the time**; that alternative has since stopped existing as a gate. Fields we want, we add. **Separately and not yet ratified:** slice 4 onboarding (mvox-app#21) proposes moving this subset off `person` prop-defs entirely, onto member-owned profile entities, and removing `notes`. That is **awaiting Mihkel's sign-off** and is deliberately NOT marked here yet — this page still describes the standing design. *(Gate opened later the same day: signed off and shipped — see the SUPERSEDED block above.)*
>
> Marked rather than rewritten: the reasoning is still the reasoning that got us here, and the record of *why* is worth more than a tidy page. (*PO:Gama*)

## Decision
Within a collective, members see each other's **contact-info subset**; sensitive fields stay **private**.

> **SUPERSEDED 2026-08-06 — the field list only.** The original list read: shared `name`, `email`, `phone`; private `idcode`, `birthdate`, `notes`. **`phone`, `idcode` and `birthdate` do not exist in canonical v4E `person`** — the list asserted something false about the schema, which is why this is a correction and not a qualification.
>
> **The current list:** shared `name`, `email` · private `notes`.
>
> ---
> **QUALIFIED 2026-08-06 (later the same day) — the canonical claim above is true; the inference drawn from it is not.** This is not a correction of the canonical fact: `phone`, `idcode` and `birthdate` genuinely do not exist in canonical v4E `person` (verified — canonical carries exactly `name`, `voice`, `bio`, `photo`, `notes`, `preferred_contact_email`, `preferences`, `entu_user`, `email`).
>
> **But they do exist in live polyphony, and they are `_sharing: domain` right now.** Live `person` carries **21** property-definitions against canonical's 9 — the extras include `idcode`, `birthdate`, `phone`, `address`, `county`, `town`, `postalcode`, `timezone`, `locale`, none of which canonical has ever contained. Confirmed by first-hand live query (mvox-dev, 2026-08-06), 21/21 at `domain`.
>
> **So narrowing the protection model to `name`+`email` removed the three most sensitive fields in the system from scope, on a true statement about a different system.** The decision's original instinct — protect `idcode`, `birthdate`, `phone` — was right about the database we actually run.
>
> **The reusable lesson: canonical v4E is not evidence about live polyphony.** Canonical is a specification of a shared schema; our database is a larger, divergent thing. *"Canonical says X, therefore our data is X"* is unsound, and it produced this error in a marker written specifically to correct an error. Resolution of the field scope is on mvox-app#21.
> ---
>
> **The shape of the decision is unchanged and is not superseded** — a subset shared in-collective, sensitive fields private, achieved through per-property sharing on one person type. Only the enumeration was wrong.
>
> Ruled by Mihkel 2026-08-06 ("narrow the model to existing fields") when slice-3 grooming surfaced the gap. The alternative was proposing the missing fields to canonical v4E by PR; he chose to narrow rather than to extend the shared schema. Should those fields ever be wanted, that is the route — and it is a decision outside mvox, not a PO sign-off.

## Why
`domain` sharing on the whole person would expose every populated property. Entu supports **per-property sharing on the property definition**, so the person type can expose the contact subset at `domain` while holding sensitive fields at `private` — on one person type, no separate entity.

## Consequences
- The person type's prop-defs are set at type-creation: `name`/`email` → `domain`; `notes` → `private`. No runtime `_sharing` changes needed (avoids the write-time-snapshot re-aggregation cost). *(Field list corrected 2026-08-06 — see the marker above. Superseded the same evening: these prop-defs no longer exist on `person` — see the top marker.)*
- **The person entity itself is `domain`**, which is a deliberate divergence from canonical — recorded separately in [Person sharing posture](Decision-person-sharing-posture-divergence).
- No live PII is at stake during the build — see [Import is last](Decision-import-is-last).

## Provenance
Mihkel refined the "members see details" ruling to the contact subset, 2026-08-05. Mechanism **verified from source** — see `docs/architecture/entu-rights-and-visibility-model.md`.
