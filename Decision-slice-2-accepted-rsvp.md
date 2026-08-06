# Slice 2 accepted — the app writes

- **Status:** Accepted · 2026-08-06
- **Deciders:** Mihkel (live gate passed on his phone) · mvox-dev (built, verified) · PO Gama (recorded, epic closed)
- **Labels:** [accepted] · milestone · architecture

## Decision
Slice 2 is accepted and live on **mvox.eu** (deployed tip `6e97e71`). A singer sets, changes, and clears their own RSVP on the agenda, and the answer survives a reload.

The structural claim this slice existed to prove: **the app writes on the singer's own token, browser-direct — no BFF, no service key, no server component.** That is now demonstrated on real deployed software, not just derived from the schema.

## The gate that was met
Mihkel, on his own phone, against a real upcoming rehearsal: set → change → clear → reload → still there. Two-gate close satisfied — **188 tests GREEN** *and* the live phone gate, neither substituting for the other.

## Why the write path works without a server
`rsvp` is a child of `person` with `creators: self`; the singer's `_editor: self` on their own person cascades `_expander`, so creating an rsvp underneath it is a **native** operation on their own token. Had `rsvp` lived under `event` — the arrangement a naive design would reach for — every RSVP would have needed elevation on a high-frequency path.

This matters beyond convenience: Entu tokens are `aud=IP`-bound, so server-side identity is impossible for this architecture. A design requiring a server to write would not have been merely inconvenient, it would have been unbuildable. The canonical schema had already solved this; the slice's job was to confirm it holds live.

> **QUALIFIED 2026-08-06 — the behaviour stands; the mechanism story above may overexplain.** Not a correction: the write works on the singer's own token, live-proven, and the child-of-person arrangement still matters for read visibility and ownership. But slice-4 source reading established that **POST /entity's only gate is being logged in** — the `_owner` check is a no-op for creates, and the creator-rights enforcement v4E names has no counterpart in entu-api. So the elegant explanation above (`creators: self` + the `_editor: self` → `_expander` cascade making the create "native") may describe a rights model that is not consulted at create time at all — the create may succeed simply because **nothing checks creates**. Settled: reads ARE enforced (live-proven). Open: whether the cascade is the *reason* the create succeeds. Recorded so later slices do not build on the unverified *why*. (*PO:Gama*)

## What the slice taught
**A reasonable assumption in a code comment is still an assumption.** The harvested write path carried the comment *"parent (person) is private → child inherits private by default"* — sound reasoning, and false here, because our own [contact-subset decision](Decision-in-collective-contact-subset-visibility) makes person entities `domain`-shared. A naively created rsvp therefore landed `_sharing: domain`, readable by any authenticated member. Every singer's individual answer would have been exposed.

**The authorized smoke-create caught it before the build stacked on it** — the first yield of a step that exists precisely because [slice 1 taught us](Decision-slice-1-accepted-stack-proven) that green suites do not see live-only truth. The fix (force `_sharing: private`) restores the canonically declared state rather than deviating from it.

**The root cause is still unpinned, and that is recorded honestly rather than smoothed over.** The canonical schema states that `_sharing` does *not* inherit via `_inheritrights`, so the observed behaviour is not what the schema predicts. At least three mechanisms fit. Whether the roster and attendance slices will meet the same surprise depends on which one it was — so the generalization is *not* yet safe to rely on, and the knowledge-base filing is held until the mechanism is pinned.

> **RESOLVED 2026-08-06 — the mechanism is pinned, from source.** entu-api copies the parent's `_sharing` onto a new child at create **when the payload omits `_sharing`** (`entity.js:296-327`) — a create-time server-side default, distinct from the read-time `_inheritrights` cascade; the schema's non-inheritance statement is true and unrelated. Full write-up: [Runbook — Entu visibility](Runbook-entu-visibility) (create-time `_sharing` copy, source-pinned). The generalization is now safe in its precise form: **any create that omits `_sharing` inherits the parent's tier** — which is why every create in the codebase sets it explicitly, and why the slice-4 sole create path makes omission a type error (mvox-app#25). (*PO:Gama*)

## Consequences
- The privacy model is now **firmer, not weaker**: individual answers are private by explicit setting rather than by inherited accident. "Counts yes, names no" rests on a verified state.
- The `<status>_ref` sentinels are written on every transition even though [counts are not displayed](Decision-no-rsvp-tally) — they are canonical schema and feed formulas that exist regardless of what the UI renders.
- **Clear = delete the rsvp.** The status enum has no "none", so deletion is the only representation of "no answer", and it is what prevents orphan sentinels surviving as phantom counts.
- Follow-ups are tracked rather than forgotten: [#14](https://github.com/mvox-dev/mvox-app/issues/14) for the optimistic-glue end-to-end gap; the `requestId` race and its double-tap sub-case are condition-gated on multi-collective returning and are recorded on [#8](https://github.com/mvox-dev/mvox-app/issues/8) against that trigger.

## Provenance
Epic [mvox-dev/mvox-app#8](https://github.com/mvox-dev/mvox-app/issues/8), tasks #10–#13, all closed. Selected by Mihkel 2026-08-06, planned with mvox-dev, signed off with two named confirms (clear = delete; the authorized live smoke-create), delivered and accepted the same day. Related: [Slice 1 accepted](Decision-slice-1-accepted-stack-proven) · [No RSVP tally](Decision-no-rsvp-tally) · [Slice-1 retro outcomes](Decision-slice-1-retro-outcomes) · [Runbook — Entu visibility](Runbook-entu-visibility).

(*PO:Gama*)
