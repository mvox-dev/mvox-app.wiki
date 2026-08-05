# Stack & deployment architecture

- **Status:** Accepted · 2026-08-05
- **Deciders:** Mihkel (ratified the packet) · mvox-dev (recommended, source-verified) · PO Gama (endorsed)
- **Labels:** [accepted] · CF pipeline specifics [unverified] (confirm at wiring)
- **Refined by:** [Collective marker filter](Decision-collective-marker-db-filter) — the runtime 0/1/many db-selection count is taken over marker-filtered collectives, not the raw `accounts` map (a live token can span unrelated Entu dbs).

## Decision
Three, ratified together:

1. **Keep the stack** — SvelteKit 2 / Svelte 5 + **Cloudflare Pages**. (Burden-on-switching not met.)
2. **Client-side SPA, no SSR.**
3. **One deployment for all collectives**, with the database chosen at **runtime** from the auth token's `accounts` map. No `PUBLIC_ENTU_DB` constant. A new collective = a **db clone**, not a deploy. Multi-account case → a minimal [picker](Decision-person-per-collective-and-picker).

## Why
- Harvest pulls the Svelte family; `aud=IP` forces client-side data access regardless of stack; no framework reason it fits a single-collective mobile-first app poorly.
- SSR is where most of the old auth pain lived (reverted trusted-identity, the soft-gate); `aud=IP` forces client-side reads anyway and SEO is moot for an auth-gated app. Same stack, less of it; reversible.
- Runtime db-selection is *simpler*, not more complex — no per-collective config/env/deploy — and it falls out of Entu's auth model, serving the pilot-to-scale intent at near-zero cost.

## Consequences
- Deploy chain: CF Pages connected to mvox-app; `main` auto-deploys to prod (fits the direct-commits-to-main rhythm); previews per branch. **Specifics [unverified]** — confirm against current CF docs at the wiring round.
- **Needs infra confirmation** (provisioning): the db-clone process + cluster new-db creation.
- **[UX input]** token `/refresh` doesn't pick up a newly-joined collective → mid-session join needs a fresh `/auth`.

## Provenance
mvox-dev recommendation (DB-binding **verified from `entu-api` source**, file:line — see `docs/architecture/entu-rights-and-visibility-model.md`); Mihkel ratified all three + the minimal picker, 2026-08-05.
