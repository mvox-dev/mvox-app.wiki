# User stories — Library 1.0: browse (slice 6, epic pending)

**Before-not-after, second instance** ([Decision 21](Decision-user-stories-wiki-before-dev)): drafted at epic design time, 2026-08-08, on Mihkel's endorsement of the next-slices slate ("you suggested A-F was good"). **Status: RATIFIED 2026-08-08 with the epic sign-off (Mihkel, verbatim: "1+2 your proposals accepted / 3. lets open to domain")** — story 3 carries his widening. Lending transactions and the librarian seat are the NEXT slice (B), deliberately not here.

**The data already exists** (per the #37 phase-1 inventory): `copy` 552 instances — the largest type in the database — plus `work` 13, `edition` 17, `lending` 4, `library` 1. **And none of it is member-readable today:** `copy` and `lending` prop-defs carry no `_sharing` at all (private-bucket-only for every field), so this slice's substance is a visibility decision plus rendering — the widen-and-re-aggregate recipe proven twice (#20, #44).

---

## The member

**1. I can see the collective's library.** As a member, I browse the works the choir sings and holds — titles, composers, editions — from the app, in my language, reachable from the nav (a Library entry: the first live use of Nav 1.0's declarative-list growth path).

**2. I can find a copy.** For a work, I see its editions and their physical copies with whatever identifying fields Mihkel rules member-visible (copy number, location/shelf — the field set is a settle-first decision).

**3. I can see whether a copy is available — and who has it.** Availability (out/in) AND the borrower's identity are member-visible. **RULED by Mihkel 2026-08-08, verbatim: "lets open to domain"** — superseding the PO's privacy-default proposal (availability-only): in this choir, who holds which score is normal shared knowledge. Consequence for the field-set pass: the `lending` fields needed to render this (borrower reference, and the lent-date if it exists) join the widen set alongside the copy/work/edition fields.

**4. Nothing here lets me change anything.** Browse is read-only; no create, no edit, no lending action exists on any member surface in this slice.

## The collective (structural)

**5. Visibility is placement, again.** Member-readable library fields become so by explicit prop-def `_sharing` decisions + re-aggregation (§8.6, the #44 ledger as template) — never by accident. Fields Mihkel does not name stay private-bucket. The live gate verifies from a real member seat that ruled-visible fields render and unruled fields do not.

## The future

**6. Lending comes next, on this foundation.** The lending slice (B) adds check-out/return and the librarian seat — whose mechanism is already proven on paper: the same rights-read T5.1 established, aimed at a library-domain entity. Nothing in this slice forecloses it; the browse surfaces are the ones lending will decorate with state.

## Deliberately not in these stories

Lending transactions · the librarian role · borrower identities on member surfaces · editing/cataloguing (adding works/copies stays an Entu-frontend admin act for now) · reservations/requests.

---

*(PO-drafted 2026-08-08; ratifies with the slice-6 epic sign-off; corrections in place here.)* (*PO:Gama*)
