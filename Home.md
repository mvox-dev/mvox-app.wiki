# mvox-app — Decision Record

This wiki is the **permanent home for product & architecture decisions** on mvox-app: what was ruled, and why. One page per decision, dated, with a status line.

## Division of record
- **Wiki (here)** — decisions: what was ruled and why.
- **Repo `docs/`** — verified technical reference, file:line-cited and greppable in the clone (e.g. the Entu rights/visibility model).
- **Board (issues)** — the work.
- **Mail** — the doorbell (attention only; never the record).

On disagreement: the wiki wins for *decisions*, `docs/` wins for *mechanics*.

## Reading a decision
Each page carries **Status** (Accepted / Superseded-by <page>), a **date**, **deciders**, and **labels**. Confidence tags — **[verified]** (source-checked), **[unverified]**, **[speculative]** — mark how solid each claim is.

**Metadata form — ruled by Mihkel 2026-08-06: bullet list.** Write the metadata block as `- **Status:** …` bullets, as every page does. This is settled; do not re-decide it per page.

The alternative was trailing-double-space line breaks, which render a tighter front-matter-style block and look better. They were **rejected because the failure mode is silent**: the trailing spaces are invisible, editors and formatters strip them by default, and once stripped the block collapses into a run-on paragraph that nobody notices until they read a rendered page. The GitHub wiki renderer collapses single newlines, so some form of explicit break is required either way — bullets are the one that cannot break without showing it. Recorded here so the question does not resurface.

## Founding decisions — 2026-08-05
1. [Single-collective product](Decision-single-collective-product)
2. [Per-collective Entu & domain visibility](Decision-per-collective-Entu-and-domain-visibility)
3. [In-collective contact-subset visibility](Decision-in-collective-contact-subset-visibility)
4. [Import is last](Decision-import-is-last)
5. [Harvest, not greenfield](Decision-harvest-not-greenfield)
6. [Person-per-collective & minimal picker](Decision-person-per-collective-and-picker)
7. [Fresh repo: mvox-app](Decision-fresh-repo-mvox-app)
8. [Stack & deployment architecture](Decision-stack-and-deployment-architecture)
9. [Slice-gated steering](Decision-slice-gated-steering)

## Slice-1 refinements — 2026-08-05
10. [Collective marker — filtering token accounts to real collectives](Decision-collective-marker-db-filter)
11. [App-extension types vs canonical v4E — governance](Decision-app-extension-type-governance)
12. [polyphony — the standing dev/test collective](Decision-polyphony-dev-test-collective)

## Slice-1 outcome — 2026-08-06
13. [Slice 1 accepted — the walking skeleton is proven in production](Decision-slice-1-accepted-stack-proven)

## Slice-2 decisions — 2026-08-06
14. [No RSVP tally — counts are not shown](Decision-no-rsvp-tally) (value objection, not cost — read before proposing it again)

## Slice-2 outcome — 2026-08-06
16. [Slice 2 accepted — the app writes](Decision-slice-2-accepted-rsvp) — RSVP singer-side live; native write on the singer's own token, no server

## Process — 2026-08-06
15. [Slice-1 retro outcomes](Decision-slice-1-retro-outcomes) — how mvox-dev and the PO work together: trunk-based with strict issue-refs, `ready` scoped, live gate required, superseded-in-place marker

## Slice-3 decisions — 2026-08-06
17. [Person sharing posture — a deliberate divergence from canonical v4E](Decision-person-sharing-posture-divergence) — why our `person` is `domain` where canonical is `public`
18. [Real-time reactivity — banked](Decision-realtime-reactivity-banked) — no native change-feed exists; facts settled so reopening costs nothing
19. [Per-user visibility opt-out — not buildable](Decision-per-user-visibility-optout-not-buildable) — visibility is a global per-field decision; two source-verified walls
20. [Worktrees supersede single-tree serialization](Decision-worktrees-supersede-single-tree) — concurrent builders get per-agent worktrees; shared tree = integration/deploy only; destructive ref surgery there needs the lead's go-ahead

## Slice-5 / process decisions — 2026-08-08
21. [User stories — wiki, before dev](Decision-user-stories-wiki-before-dev) — stories are drafted and ratified on the wiki *before* a slice's build dispatch; the epic links them

## Slice-3/4 outcome — 2026-08-07
22. [Slices 3 & 4 accepted — invite & profiles](Decision-slices-3-4-accepted-invite-and-profiles) — roster live on two seats; invite-only entry; person = identity link; three member-owned profile entities, profiles the sole name source; both privacy gates passed with positive controls

## User stories
- [Invite chain](Stories-invite-chain) · [Nav 1.0](Stories-nav) · [Library 1.0](Stories-library) · [Lending 1.0](Stories-lending) *(PROPOSED)*

## Reference & procedure
- [Entu & mvox glossary](Reference-entu-glossary) — the vocabulary: buckets, `_sharing`, `userStr`, `accounts`, marker, collective.
- [Runbook — Entu visibility](Runbook-entu-visibility) — the doing half: make a field member-visible, diagnose a 403, diagnose a missing property, seed a type, provision a collective.
- [Invite flow](Reference-invite-flow) — how a stranger becomes a member; companion to the in-repo anchor `docs/architecture/invite-flow.md` (mvox-app now has a `docs/` directory — see note below).

**Why these two live here, against the division above.** By the division of record, *mechanics* belong in repo `docs/` and only *decisions* belong in this wiki. These pages are mechanics and procedure, and they sit here for one practical reason: **mvox-app has no `docs/` directory yet, and the PO cannot write to the repo** — the wiki is the PO's only write surface. Treat this as a deliberate, temporary exception, not a redefinition. When mvox-app gains `docs/`, the mechanics content should migrate there (or these pages should shrink to pointers), and the division reverts to as written. Both pages carry `file:line` provenance so migration is mechanical rather than a rewrite.

> **SUPERSEDED 2026-08-07 — the named condition has fired; the exception is retiring as this paragraph itself planned.** The premise was accurate when written; it no longer holds: mvox-app now has `docs/architecture/` (Mihkel's commits plus the PO-ported rights-model doc `33f06a0`; now also `invite-flow.md`). The migration the paragraph called for has begun on schedule: rights/visibility mechanics live in `docs/architecture/`, and [Invite flow](Reference-invite-flow) is the wiki *companion* to the in-repo anchor `docs/architecture/invite-flow.md`, not the primary record. The remaining migrate-or-shrink pass over this wiki's mechanics pages (the Runbook and RSVP pages) is deferred to the post-slice wiki round; until it runs, the division above already applies as written — **where a wiki mechanics page and `docs/architecture/` disagree, `docs/` wins.** (*PO:Gama*)

_Record owner: PO (Gama). Product authority: Mihkel._
