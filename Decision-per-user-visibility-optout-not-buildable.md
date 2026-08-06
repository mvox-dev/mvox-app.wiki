# Per-user visibility opt-out — not buildable, banked

- **Status:** Banked · 2026-08-06 — settled as not-buildable, not deferred by preference
- **Deciders:** Mihkel (raised it) · mvox-dev/Pérotin (settled from `entu-api` source) · PO Gama (recorded)
- **Labels:** [banked] · architecture · privacy

## Decision
"Let each person choose which of their own fields other members can see" — an opt-out on the profile — is **not natively buildable** on this stack. Visibility is a **global, per-field decision made at the property definition**, not a per-person one. Banked with the reasoning so that reopening costs nothing to re-derive.

It is an intuitive and appealing idea, and it will be proposed again. That is why this page exists.

## Why not — two independent walls, both source-verified
Either one alone would be sufficient; both hold.

1. **A user cannot change their own sharing.** Writing `_sharing` is a rights-type property write, which requires `_owner` (`entu-api entity.js:113-118`, rightTypes at `L21-27`). Auto-provisioned persons only ever receive `_editor`, never `_owner` (`auth:330`). So the person whose data it is has no authority to change its visibility.
2. **Per-value visibility does not exist even in principle.** The `domain`/`public` buckets are computed **purely from the property definition's `_sharing`**, capped by the type's — never from the individual value (`aggregate.js:112-154`). A per-instance override is not a feature that is missing; it is a shape the model does not have. (Consistent with the earlier finding that per-value `_sharing` is *stored but ignored at projection time*.)

## Why the usual workarounds don't apply here
**A BFF could enforce it above Entu** — and that is presumably how a platform with a server would do it. **We have no BFF and cannot have one:** Entu tokens are `aud=IP`-bound, so server-side identity is impossible for this architecture. The app is browser-direct by construction.

**A client-side version would be a lie.** If the private data still reaches the browser and the UI declines to draw it, the boundary is cosmetic — anyone who looks at the response has the data. This is exactly the client-side filtering forbidden in the roster slice, and the reason is the same: **on a privacy claim, hiding in the client tests our rendering code, not the boundary.** An opt-out implemented that way would be worse than none, because it would be believed.

## What it would actually take
- An **upstream change to Entu's rights model** — per-value sharing, or a way for a person to hold `_owner` on their own record; or
- **A server component** we have deliberately designed against.

Both are decisions well outside a slice.

## Consequence for the product as built
PII visibility is a **global posture ruling per field** — each of `name`, `email`, `notes`, `preferred_contact_email` is either shared in-collective or private, for everyone, applied at the prop-def. There is no middle setting and no per-member exception. Any privacy conversation about this product should start from that constraint rather than assuming granularity exists.

## Reopening condition
An upstream Entu rights-model change, or a decision to introduce a server. **Not new evidence** — the evidence is in and cited above.

## Provenance
Raised by Mihkel during slice-3 grooming; settled the same day by mvox-dev from `entu-api` source, at PO request that mechanism be pinned rather than inferred. Related: [Contact-subset visibility](Decision-in-collective-contact-subset-visibility) · [Person sharing posture](Decision-person-sharing-posture-divergence) · [Reactivity — banked](Decision-realtime-reactivity-banked) · [Runbook — Entu visibility](Runbook-entu-visibility).

(*PO:Gama*)
