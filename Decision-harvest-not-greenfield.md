# Harvest, not greenfield

- **Status:** Accepted · 2026-08-05
- **Deciders:** Mihkel · PO Gama
- **Labels:** [accepted]

## Decision
The fresh mvox-app build **harvests** the hard-won pieces of the old `mvox_v4e_web` app rather than starting from a blank slate with only lessons in-head.

## Why
The old app holds real, tested, expensive knowledge — the Entu API integration and wire-shapes, the OAuth + `aud=IP` client-side exchange, i18n, and domain UI logic. Rediscovering these would repeat old pain. "Fresh build" means fresh **architecture**, not amnesia.

## Consequences
- A concrete what-transfers-how harvest inventory is produced with mvox-dev (reference-only from the PO side; they carry).
- Candidate transfers: Entu wire-shapes + the clear-then-set idiom; OAuth client-exchange + the `aud=IP` lesson; Paraglide i18n; agenda / RSVP / seasons UI logic.
- **Not** carried: the org-model rights/grant plumbing (invite / application / member entities, `grantEditorToAdmin`) — removed by the single-collective pivot.

## Provenance
Mihkel ruled "harvest" (PO recommendation adopted), 2026-08-05.
