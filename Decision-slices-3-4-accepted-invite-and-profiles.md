# Slices 3 & 4 accepted — roster, invite-only entry, and the profile model

- **Status:** Accepted · 2026-08-07 (#21 at 18:04, #16 at 18:36 — both the same day) · page recorded 2026-08-08
- **Deciders:** Mihkel (live gates on his own seats, verdicts verbatim on the records) · mvox-dev (built, verified) · PO Gama (judged against the records, epics closed)
- **Labels:** [accepted] · milestone · architecture

## Decision

Both slices are accepted and live on **mvox.eu**:

- **Slice 3 (epic [#16](https://github.com/mvox-dev/mvox-app/issues/16)) — Roster:** a member sees who is in the collective, and the visibility model is proven on real screens. The closing evidence is Mihkel's verbatim two-seat report on the #20 gate: *"both mibiri and mitselek are seeing full roster."*
- **Slice 4 (epic [#21](https://github.com/mvox-dev/mvox-app/issues/21)) — Onboarding:** invite-only entry into the collective, and the member's own profile entities as the home of every member-supplied fact.

The full criterion-by-criterion judgments live on the epics; this page records what is now settled and what the slices taught.

## The design of record these slices established

- **Entry is invite-only.** The chain: admin mints the slot (fixed trigger constant, never the invitee's email — #34); the ticket is an anonymous bearer JWT, first-claim-wins, redeem-once, expiry at redemption; **who may invite is Entu's parent-expander admin config, not app code** (#29 check 1: non-admin = 400). Auto-provision is structurally gone — `add_user` deleted, person-parent derived from the database entity's own `_id`, and Finn's source-settled finding that **any `add_user` value would re-arm it** (no safe shape) is why it stays deleted. Narrative: [Invite flow](Reference-invite-flow); procedure: [Runbook §0](Runbook-entu-visibility).
- **`person` is an identity link, nothing more** — `_sharing: domain`, admin `_owner`, member `_editor`, no name or email (#36 dropped the fields).
- **Three member-owned profile entities** (public / domain / private), lazy-created on first save, through a **sole create path whose typed signature enforces `_inheritrights: false` (literal) + required explicit `_sharing`** (#25) — the create-time parent-copy trap closed by construction, not by review vigilance.
- **Profiles are the sole name source.** The completion gate (#28) redirects a nameless member to the profile page (later widened to accept a domain **or public** name — Mihkel's ruling, #58).
- **Visibility = placement**; tier moves are create-before-delete with narrower-wins reads and active repair; "ready" means **server-confirmed**, honest round trips.

## The gates that were met

**#20 (slice 3) — the two-account live gate, passed the hard way.** The roster page crashed on the first real member visit after passing build and adversarial review. Root cause sat at the prop-def level (`member.person`/`member.section` carrying no explicit `_sharing` — pre-existing and uniform, exposed rather than created by the slice). Fixed under the full §8.6 chain (`241ea1a`, dry+live ledgers committed, pre-exec review with the type-cap guard, authorization on record); gate rerun passed on both seats. The acceptance judgment names this arc the epic's **strongest evidence, not a blemish**: the gate machinery caught exactly the class it exists for, a second slice running.

**#29 (slice 4) — admin-cannot-read-the-private-profile, proven by counterfactual.** The one link no code path could prove — that `_sharing` and `_inheritrights: false` actually take effect **on the wire** — was closed by design of the check: had the API ignored the explicit `_sharing`, the create-time parent-copy (`entity.js:296-327`) would have made the private profile domain-visible to the admin; had it ignored `_inheritrights: false`, parent rights would have cascaded. The admin saw nothing, hard-reload verified, **positive control present** (the domain profile rendered) — absence of permission, not absence of data. Mihkel's verdict, verbatim on the record: *"we can trust entu frontend."*

## What the slices taught

- **The live gate's jurisdiction is real and repeatable** — a defect passed 100% of the code-reachable checks and surfaced on the first real visit; this is the second slice running where that happened ([slice-1 retro](Decision-slice-1-retro-outcomes) amendment 2 doing its job).
- **Absence claims need a positive control** — every "X cannot see Y" check in both gates carried one.
- **A counterfactual check can prove a wire behaviour no unit test reaches** — #29 check 2's design is the reusable shape.
- **Acceptance states its own boundaries.** The judgments record, unglossed, what was accepted on suite + shared-signature rather than live observation (the public-tier lazy save; the move path's wire form). An acceptance that hides its evidence basis is worth less than one that states it.
- **Deployed ≠ pinned** — the live token lifetime measured 24h against the pinned source's 7d; live measurement governs, recorded as QUALIFIED on #23.

## Consequences and residuals

- Roster is real with a real second member; profile edit v2 (#35) unparked at this close and has since shipped.
- The deferred `person` prop-defs at `_sharing: domain` were closed by the #44 narrowing (18 prop-defs → private, 132 persons re-aggregated) in the #37 cleanup round, using exactly the recipe the #20 fix proved.
- The org-scoped compromise is explicitly **not** retired by these slices — drop-orgs remains its own future work.
- Data dispositions (orphan cohorts, hidden-108, legacy orgs) live on the [#37 cleanup epic](https://github.com/mvox-dev/mvox-app/issues/37), Mihkel's calls.

## Provenance

Epic #16 (tasks #17–#20, #36) and epic #21 (tasks #22–#31, #34, #35), all closed; acceptance judgments 2026-08-07 on the epics. Related: [Slice 2 accepted](Decision-slice-2-accepted-rsvp) · [Person sharing posture — divergence](Decision-person-sharing-posture-divergence) · [Per-user visibility opt-out — not buildable](Decision-per-user-visibility-optout-not-buildable) · [Invite flow](Reference-invite-flow) · [Runbook — Entu visibility](Runbook-entu-visibility) · [Stories — invite chain](Stories-invite-chain).

(*PO:Gama*)
