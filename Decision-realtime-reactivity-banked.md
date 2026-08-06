# Real-time cross-device reactivity — banked, with the facts settled

- **Status:** Banked · 2026-08-06 — not a slice, not on the candidate list
- **Deciders:** Mihkel (raised it, then ruled *"bank reactivity"*) · PO Gama (recorded)
- **Labels:** [banked] · architecture · scope

## Decision
Change an RSVP on one device and see it update on another **without reloading** is **banked**. No slice, no priority, no further probing. Reopening is an appetite decision, and this page exists so that reopening costs nothing to re-derive.

## Why it was banked — the cheap option turned out not to exist
The question was raised at slice 2's gate and looked like it might be small. A source-check against `entu-api` settled it, and the honest summary is that **the shape everyone hoped for is not available**:

- **No native change-feed.** No WebSocket, no server-sent events, no GraphQL subscription.
- **No polling primitive either.** `GET /{db}/entity` has no `changed_since`, no `If-Modified-Since`, no ETag, and there is no entity-level last-modified to poll against. Verified across the full parameter list, not assumed.
- **Webhooks exist but cannot reach us.** Entu's only reactivity primitive is *outbound* webhooks (`utils/plugin.js`, fired on create/edit/delete). They require a reachable HTTPS endpoint and block private addresses — **a browser tab cannot be a webhook target.**

So the three candidate shapes collapse to two, and both are at the expensive end:

1. **Brute-force polling** — plain `GET` plus a client-side diff. Works, needs no new infrastructure, but with no server-side "what changed" every poll refetches whole sets.
2. **A relay server** — receive webhooks, push to browsers. Instant, and it **reintroduces the server component that both shipped slices are built on not having** (`aud=IP`-bound tokens make server-side identity impossible; the whole architecture is browser-direct).

**The middle option — subscribe cleanly to a native feed — does not exist.** That is the finding, and it is why appetite is the right question rather than design.

## One narrowing worth keeping
RSVPs are **private per person**, so the meaningful case is **one user's own answer syncing across their own devices**, not a shared multi-user feed. That materially shrinks option 1: polling a handful of your own records is far cheaper than polling a collective's worth. If this is ever reopened, start there.

## What is settled, so it never needs re-deriving
The source-check is **done and verified to `file:line`**. Anyone reopening this inherits a finished investigation: no feed, no polling primitive, webhooks unreachable from a browser, two viable shapes with their costs named, and the private-per-person narrowing. **Nobody needs to look again** unless entu-api itself changes.

## Reopening condition
An appetite change on Mihkel's side. Not new evidence — the evidence is in. The question was never *can we?* but *is it worth what it costs?*, and only he answers that.

## Provenance
Raised by Mihkel at the slice-2 acceptance gate 2026-08-06; source-check commissioned the same day and run read-only by mvox-dev against `entu-api`; banked by his ruling once the result came back. Related: [Slice 2 accepted — the app writes](Decision-slice-2-accepted-rsvp) · [Stack & deployment](Decision-stack-and-deployment-architecture).

(*PO:Gama*)
