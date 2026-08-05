# Person-per-collective & minimal picker

- **Status:** Accepted · 2026-08-05
- **Deciders:** Mihkel · PO Gama
- **Labels:** [accepted]
- **Refined by:** [Collective marker filter](Decision-collective-marker-db-filter) — the picker's input is the marker-filtered subset of the token's `accounts`, not every account; and the multi-account case is the real default (Mihkel's own token spans five dbs), not an edge case.

## Decision
A person exists **per collective** (per db). Keeping a single identity across collectives is **Entu's future concern — out of scope**; we design nothing for it. When a user's auth token legitimately spans multiple collectives, the app shows a **minimal picker** (choose which collective to enter) — no cross-install identity machinery.

## Why
The db boundary means each collective's db has its own person for a given human. A minimal picker is the smallest correct handling of the multi-account case (ignoring it would break for anyone — including Mihkel's own testing — with persons in two dbs), and it does not attempt to maintain a shared identity.

## Consequences
- Runtime db-selection reads the token's `accounts` map: 0 → onboarding, 1 → auto-select, many → picker. See [Stack & deployment](Decision-stack-and-deployment-architecture).
- **[UX input]** the auth `/refresh` does **not** pick up a newly-joined collective — a mid-session join needs a fresh `/auth`; this shapes the join/picker flow.

## Provenance
Mihkel, 2026-08-05 (Q2 answer + picker ratification).
