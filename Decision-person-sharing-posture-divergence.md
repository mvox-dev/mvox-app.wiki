# Person sharing posture — a deliberate divergence from canonical v4E

- **Status:** Accepted · 2026-08-06 · ratified divergence
- **Deciders:** Mihkel (ruled — *"ratify our sharing posture"*) · PO Gama (surfaced, recorded)
- **Labels:** [accepted] · schema · governance

> **QUALIFIED 2026-08-06 — the framing, not the decision.** This is **not** a correction: everything below still describes what mvox-app does and why.
>
> What changed is the axis. Mihkel, verbatim: *"in our current dev process we will modify the v4e schema as much, as we want and will arrive to v5e edition thats ours. so we dont have to synchronise with anyone."* Canonical v4E is **no longer our reference schema** — we are diverging on purpose, continuously, toward our own **v5E**.
>
> So a reader should not infer from this page's silence that a deviation from canonical needs ratifying, or that "divergence" is still a meaningful category here. `person` at `domain` is simply **our schema**, reaffirmed by Mihkel on 2026-08-06 (*"person remains domain visible"*) while designing onboarding — it no longer needs defending against a canonical it is not measured by. The page title's word "divergence" is now historical.
>
> Marked rather than rewritten: the reasoning is still the reasoning that got us here, and the record of *why* is worth more than a tidy page. (*PO:Gama*)

## Decision
mvox-app shares `person` entities at **`domain`** — visible inside the collective, invisible outside it. Canonical v4E shares `person` at **`public`**. This is a **deliberate, ratified divergence**, not a misconfiguration.

## What canonical says, and why
The v4E schema defines `person` with type-level `sharing: 'public'`, and marks `name`, `voice`, `bio` and `photo` as public properties. The README's reasoning is explicit: **singers benefit from being findable** — the schema is designed for a federation of choirs where discovering people across organisations is a feature.

That reasoning is sound for what it was designed for. It is not our situation.

## Why we differ
mvox-app is a **single private collective**, not a federation. Kammerkoor Crede's members did not join a directory; they joined a choir. A singer's name and photo being discoverable by anyone on the platform is a property nobody asked for and some would object to — and the product has no federation for that discoverability to serve.

So the person entity sits at `domain`, which under [one-database-per-collective](Decision-per-collective-Entu-and-domain-visibility) means exactly "visible to members of this collective". Combined with per-property sharing, that yields the [contact subset](Decision-in-collective-contact-subset-visibility): members see each other's name and email, nobody sees notes, and nobody outside the collective sees anything.

## Why this page exists at all
**So that a future reader who knows the canonical schema finds the answer where they would look for it.**

Someone arriving at this app with v4E in mind will see `person` at `domain`, expect `public`, and reasonably conclude the app is misconfigured — then either "fix" it, or spend an afternoon establishing that it was intentional. Both outcomes are avoidable with one page. A divergence that lives only in someone's memory is indistinguishable from a bug.

This is also why it was raised rather than absorbed: the PO's standing sign-off covers mvox-app **extension types**, and this is neither an extension nor a canonical change — it is a deliberate deviation in how a canonical type is *used*. That needed Mihkel, and now it is on the record with his ruling attached.

## Consequences
- No canonical change is proposed and no `entu/research` PR is opened. Canonical v4E stays as it is; **we differ locally and say so.**
- Any future federation or cross-collective discovery feature would collide with this posture head-on. That is not a reason to reopen it — it is the thing to re-examine *if* such a feature is ever wanted.
- The same reasoning does **not** automatically extend to other entity types. Each stands on its own; this page ratifies `person`.

## Provenance
Surfaced during slice-3 (roster) grooming, when checking canonical `person` against our founding visibility decision — the same check that found three fields in that decision do not exist in the schema. Ruled by Mihkel 2026-08-06 alongside the field narrowing. Related: [Contact-subset visibility](Decision-in-collective-contact-subset-visibility) · [Per-collective Entu & domain visibility](Decision-per-collective-Entu-and-domain-visibility) · [App-extension type governance](Decision-app-extension-type-governance).

(*PO:Gama*)
