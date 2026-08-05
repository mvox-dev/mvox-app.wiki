# Per-collective Entu & domain visibility

- **Status:** Accepted · 2026-08-05
- **Deciders:** Mihkel · PO Gama · verified by mvox-dev (Finn / Palestrina)
- **Labels:** [accepted] · mechanics [verified]

## Decision
**One Entu installation (database) per collective.** The database boundary **is** the collective boundary, so Entu `domain` sharing becomes the natural "visible within this collective" level. A new collective is a **database clone** of the polyphony template — not a new deployment.

## Why
Entu's read gate is database-scoped: a user authenticated against collective X's db cannot read `domain` entities in collective Y unless they genuinely have a person in Y. So one db per collective makes in-collective visibility fall out of the platform's own auth — no org entity, no grants, no rights cascade.

## Consequences
- In-collective visibility uses `domain` sharing — see [contact-subset](Decision-in-collective-contact-subset-visibility).
- Scaling to many collectives = cloning dbs, selected at runtime — see [Stack & deployment](Decision-stack-and-deployment-architecture).
- Rests on an infra assumption — the db-clone process preserves everything and the cluster permits new-db creation. **[unverified]** — confirm at provisioning.

## Provenance
Topology confirmed by Mihkel; mechanics **verified from `entu-api` source** (file:line) in `docs/architecture/entu-rights-and-visibility-model.md` (repo `mvox_v4e_web` @ `6a519b9`) — the technical reference for this decision.
