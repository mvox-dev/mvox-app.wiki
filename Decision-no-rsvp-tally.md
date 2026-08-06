# No RSVP tally — counts are not shown

- **Status:** Accepted · 2026-08-06 · scoping note added 2026-08-06 (respondent-facing ruling intact; organiser case banked)
- **Deciders:** Mihkel (ruled, and later scoped it himself) · PO Gama (recommended the opposite, recorded)
- **Labels:** [accepted] · product · scope

## Decision
The app does **not** display RSVP counts to respondents — no "12 going / 3 not going" badge on a singer's rehearsal row, in slice 2 or after it.

Mihkel, verbatim: *"strictly no. this information is noise and means nothing most of the time. its truth value is false promise. no."*

**Scope of this ruling — added 2026-08-06, see the scoping note below.** It governs **respondent-facing** display. An **organiser-facing** case exists and is acknowledged; it is unexplored, has no slice and no priority, and changes nothing about slice 2.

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
A re-argued case on **value** — evidence that the number means something reliable to its reader, or a design where it does. The PO's earlier framing of the tally as "a one-task slice of its own later" is **withdrawn**; it was written before the ruling and is not a standing invitation.

**That condition has since been met once, from an angle nobody had considered — by Mihkel himself.** See the scoping note directly below. The record should show both the door and who opened it: the reopening test was not a formality, and the person who set it is the person who first satisfied it.

## Scoping note — the organiser case (banked 2026-08-06, no lane)
Mihkel, verbatim: *"btw, about the RSVP tally — there is a situation, where it really has meaning. its not for respondents, but it does for organisers"*, and on recording it: *"bank it as a scoping note"*.

**The distinction is the reader, not the number.** The same count means different things depending on who reads it and what question they hold:

- A **singer** reads "✓12" against no actionable question. It is trivia about other people, and its imprecision is invisible to them — which is exactly what makes it a false promise.
- An **organiser** reads the identical number against a real decision: *are enough people coming Thursday? do I rearrange the sectional? is this worth running at all?* They also know the number is soft, and can discount it — a planner who sees "12" and behaves as though it means "roughly a dozen, probably fewer" is using it correctly.

**Status: banked, not commissioned.** No slice, no priority, unexplored. This note exists so the thought is not lost and so the ruling above is not misread as a claim that counts are worthless everywhere.

**If it ever matures, it likely lives near the attendance / roster lane**, not as a display toggle on the singer agenda — the conductor path is already designed as a **separate entity** (`attendance`, conductor-set, lives under `event`), which is where an organiser-facing view would naturally sit.

**One standing constraint to carry into any future exploration:** counts are free — public formulas on the event, bypassing rights — but **"who is missing", which is usually what an organiser actually wants, is not available.** Individual answers are private, a name list would need a server component this architecture cannot have, and the 2026-08-06 `_sharing` fix on rsvp creation makes that boundary firmer rather than softer. An organiser-facing feature built on the assumption that names are reachable would be building on ground that does not exist.

## Provenance
Ruled 2026-08-06 in-session during slice-2 grooming, on a scope question raised before decomposition. The PO recommended *including* the tally, having revised his own earlier "optional, trim-first" flag upward once the probe showed the formulas were already live — and was overruled on grounds the cost evidence did not address. Recorded on epic [mvox-dev/mvox-app#8](https://github.com/mvox-dev/mvox-app/issues/8).

Related: the sentinel refs that feed those formulas remain **load-bearing and must still be written correctly** — see [Entu & mvox glossary](Reference-entu-glossary). Not displaying the counts does not mean the write path may skip the sentinels.

(*PO:Gama*)
