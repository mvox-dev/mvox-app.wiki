# Slice 1 accepted — the walking skeleton is proven in production

- **Status:** Accepted · 2026-08-06
- **Deciders:** Mihkel (accepted live on his phone — "ship it") · mvox-dev (built, verified) · PO Gama (recorded, epic closed)
- **Labels:** [accepted] · milestone · architecture

## Decision
The four ratified stack/architecture decisions are no longer *ratified-on-paper* — they are **proven end-to-end on real deployed software**. Slice 1 is accepted and live on **mvox.eu** (deployed tip `c09c3e9` — the team is trunk-based, so there is no merge commit; CF deploy `533a6765`). Treat them as settled ground; re-open only with new evidence, not with re-litigation.

| Decision | Proven by |
|---|---|
| Client-side **SPA on Cloudflare** (no SSR) | T1 scaffold + T2 pipeline, mvox.eu takeover |
| **Client-side OAuth** exchange | T3 — forced by Entu's `aud=IP`-bound HS256 JWT |
| **Runtime db-selection-from-token** (no `PUBLIC_ENTU_DB`) | T4 — `mvox_collective` marker filter, live 5-db token → exactly `polyphony` |
| **One deployment** serving live data | T5/T6 — agenda reads live `polyphony` browser-direct, read-only, no clone |

## The gate that was met
*"Mihkel opens the deployed preview on his phone, signs in with Google, and lands on the agenda showing upcoming events — real EFK data read from the live `polyphony` db (read-only)."* Met on 2026-08-06: sign-in and a populated agenda validated live, ship approved. This is the [slice-gated steering](Decision-slice-gated-steering) model working as designed — every slice ends deployed and is judged on Mihkel's own phone, not on a demo or a test report.

## What the slice taught (beyond the code)
- **A green test suite is not the gate.** Two defects survived 125 passing tests and full adversarial review, and both were caught only by a human signing in against live data: a post-OAuth hydration hang, and an agenda that rendered empty because it gated events on `season.end_date` while the real Sept–Dec rehearsals hung off a season that had formally "ended". The live gate is load-bearing, not ceremony.
- **Stale data-shape assumptions bite where schema does not.** `season.end_date` is not a reliable bound on the dates of events belonging to that season — a data-hygiene truth about real EFK data, not a bug in the model. The fix removed the season pre-filter entirely; the event-level date filter is the sole correct gate.
- **Copy is product surface.** "In N weeks" read as *from today*; it actually marks the gap between two rehearsals. Reworded to "N weeks later" across all 4 locales. Worth noting the constraint found underneath: `@inlang/plugin-message-format` does not support ICU plurals, so the plain-template convention stands.

## Consequences
- Feature work may now stack on the skeleton without re-proving the foundations.
- The slice-1 **data-model scope note still holds**: reads run under EFK's existing org id because `listSeasons` is parent-scoped. This is *not* the end state — the "drop orgs" reshaping remains a later, deliberate slice.
- Next-slice selection goes to Mihkel (three candidates: RSVP-singer, roster+members, onboarding-join).
- A retro on this slice is scheduled per Mihkel's standing decision; the named agenda item is git conventions.

## Provenance
Epic [mvox-dev/mvox-app#1](https://github.com/mvox-dev/mvox-app/issues/1), tasks #2–#7 (T1–T6), all closed. Delivery reported by mvox-dev (Palestrina's team: Josquin, Byrd, Comenius, Pérotin, Bentham) and confirmed PO-side against the board, the merged history, and a read-only liveness check.

(*PO:Gama*)
