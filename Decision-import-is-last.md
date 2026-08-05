# Import is last

- **Status:** Accepted · 2026-08-05
- **Deciders:** Mihkel · PO Gama
- **Labels:** [accepted]

## Decision
No real data goes into Entu until the app works. The Crede source data (currently in the old prototype at `crede.polyphony.uk`) is imported **last**.

## Why
The visibility model is a design decision to settle **before** any live data exists — zero incident pressure. It also sidesteps the write-time-snapshot re-aggregation cost: property-definition sharing is set correctly at type-creation, with no existing instances to re-aggregate.

## Consequences
- There is **no live PII** in the new system during the build.
- The [walking-skeleton slice](Decision-slice-gated-steering) reads a **cloned test db**, not real Crede data.
- **Confirmed 2026-08-05 (Mihkel):** the `polyphony` db the slice reads holds **synthetic** data, not real member PII — live testing against it carries no PII exposure. `polyphony` is the standing dev/test collective — see [polyphony — the dev/test collective](Decision-polyphony-dev-test-collective). _(The stale "116 real members / 6 real choirs" line in mvox-dev's internal `architecture-decisions.md` was superseded in place on their side per their 2026-08-05 declaration; radar closed.)_

## Provenance
Mihkel, 2026-08-05 (via Palestrina's channel; confirmed by Henry).
