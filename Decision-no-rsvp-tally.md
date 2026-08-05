# No RSVP tally — counts are not shown

- **Status:** Accepted · 2026-08-06
- **Deciders:** Mihkel (ruled) · PO Gama (recommended the opposite, recorded)
- **Labels:** [accepted] · product · scope

## Decision
The app does **not** display RSVP counts — no "12 going / 3 not going" badge on a rehearsal, in slice 2 or after it.

Mihkel, verbatim: *"strictly no. this information is noise and means nothing most of the time. its truth value is false promise. no."*

## Why — read this before proposing it again
The objection is to the feature's **value**, not to its cost or to slice scope. That distinction is the whole point of this page.

A count looks like information. Mostly it is not: "12 going" says nothing reliable about who will actually stand in the room on Tuesday. People answer early and change their minds, forget to answer at all, or answer for a rehearsal they later skip. Presenting that number in the interface asserts a precision the underlying data does not have — the truth value is a false promise to whoever reads it.

Note what is *not* being claimed: not that counts are expensive, not that slice 2 was too full, not that it's deferred until later. The feature was judged to not carry the meaning it appears to carry.

## The cost argument is already known, and it is not the counter-argument
Everything needed to display counts **already exists and is live**, and this page records that deliberately so nobody rediscovers it as if it were news:

- Entu computes the counts server-side as formula properties on the `event`: `rsvp_going_count` / `rsvp_not_going_count` / `rsvp_maybe_count` / `rsvp_late_count`, each `_referrer.rsvp.<status>_ref COUNT`, plus `rsvp_tally` concatenating them into one JSON string.
- All are `sharing: public` and **bypass rights**, so counts are readable without reading anyone's private rsvp. Confirmed seeded and well-formed in polyphony by the 2026-08-06 probe.
- The client cost would be one property added to a query we already make, plus a badge component that exists in the old app.

So the implementation is close to free. **That was never the question.** Any future proposal that argues from cheapness has not engaged the decision.

## What would be needed to revisit
A re-argued case on **value** — evidence that the number means something reliable to a singer, or a design where it does. The PO's earlier framing of the tally as "a one-task slice of its own later" is **withdrawn**; it was written before the ruling and is not a standing invitation.

## Provenance
Ruled 2026-08-06 in-session during slice-2 grooming, on a scope question raised before decomposition. The PO recommended *including* the tally, having revised his own earlier "optional, trim-first" flag upward once the probe showed the formulas were already live — and was overruled on grounds the cost evidence did not address. Recorded on epic [mvox-dev/mvox-app#8](https://github.com/mvox-dev/mvox-app/issues/8).

Related: the sentinel refs that feed those formulas remain **load-bearing and must still be written correctly** — see [Entu & mvox glossary](Reference-entu-glossary). Not displaying the counts does not mean the write path may skip the sentinels.

(*PO:Gama*)
