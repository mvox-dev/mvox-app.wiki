# Single-collective product

- **Status:** Accepted · 2026-08-05
- **Deciders:** Mihkel (product authority) · relayed via Henry · PO Gama
- **Supersedes:** the multi-org `mvox_v4e_web` product direction (paused; that repo becomes the harvest source)
- **Labels:** [accepted]

## Decision
mvox-app is an app for a **single collective** (choir), not a multi-organisation platform. Simplicity is a **first-class product requirement** — "simple enough to hold in one head." First collective: **Kammerkoor Crede**.

## Why
The multi-org model (orgs, umbrellas, federation, cross-org rights) was the dominant source of accidental complexity — it consumed a week of rights-model churn. Narrowing to one collective removes that whole problem space rather than solving it. Entu stays as the backend (it works); only the organisational hierarchy is dropped.

## Consequences
- v4E entity structure is kept **minus** the org hierarchy (no `organization` / umbrella / federation entities).
- The multi-org privacy problem (old #93: denormalization, private+grants, N² grants) **dissolves by construction** — see [Per-collective Entu & domain visibility](Decision-per-collective-Entu-and-domain-visibility).
- Mobile-first, minimal UI, close UX attention.
- Pilot pattern that could scale later, but **we do not design for scale now**.

## Provenance
Mihkel, in-session 2026-08-05 (relayed via Henry). See [Fresh repo](Decision-fresh-repo-mvox-app) and [Harvest](Decision-harvest-not-greenfield).
