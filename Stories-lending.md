# User stories — Lending 1.0: transactions + the librarian seat (slice B, epic pending)

**Before-not-after, third instance** ([Decision 21](Decision-user-stories-wiki-before-dev)): drafted 2026-08-08 on Mihkel's commission ("yes" to Stories-lending as the next move, in PO session), unattended per his word. **Status: PROPOSED — ratifies with the future epic's sign-off; the settle-first block below is his.** Successor to [Stories-library](Stories-library) exactly as its story 6 promised.

**The data model already carries the whole loop** (live-verified in T6.1's grooming, zero drift): `lending` = `copy` (ref) + `member` (ref) + `assigned_at` + `assigned_until` + `returned_at` + `renewed_at` + `name`/`notes`. Check-out, due-date, return, renewal are all representable with **zero schema growth** — this slice, like browse, is mostly placement + rendering + one new thing: the app's first non-profile WRITE path. The five availability fields are already domain-visible (T6.2/T6.2b); `name`/`notes`/`renewed_at` stay private. 4 historical lending instances exist (their field usage — e.g. whether `returned_at` was ever populated — is a grooming check, not assumed).

---

## The member

**1. I can see what I have out.** My current loans — which copies, since when, due when if a due date was set — visible in the app. This is a *filter*, not new visibility: every member already sees who-has-what by the domain-open ruling; "mine" is the same data centered on me.

**2. Borrowing costs me nothing.** The librarian hands me the score at rehearsal and records it; the app reflects it. No member action is part of the loop (self-service is a settle-first alternative, not the default).

**3. Overdue is a visible state, not an enforcement.** A loan past its `assigned_until` renders as overdue — to me and to the librarian. No reminders, no blocks, no shame mechanics (reminders stay YAGNI per the slice-6 park, until asked).

## The librarian

**4. I am a librarian by rights, not by role-field.** The seat is determined by the proven T5.1 mechanism aimed at the `library` entity: whoever holds `_owner`/`_editor` on it sees librarian tools. Granting librarian-ness is an Entu rights act (admin's), never app state. Fail-closed: no rights visible → no tools (hidden), HTTP failure → retryable, never settled-not-librarian — the #49 composition, reused verbatim.

**5. I check out a copy in seconds.** From any copy (or from a member): pick the borrower, done — `assigned_at` stamps now; `assigned_until` optional (set it when a return date is real, e.g. season end). The copy immediately shows out-with-name everywhere, server-confirmed.

**6. I hand out a stack at once.** The real rehearsal workflow with 552 copies: one flow issues many copies of an edition to many members (the section gets its scores). Same fields, many lendings, one sitting.

**7. Returns mirror check-outs.** Single return (stamp `returned_at`) and the stack version (season-end collection). A returned lending stays in history; availability recomputes at once.

**8. The ledger is just the data.** Per-copy and per-member history is the domain-visible lending data organized, not a new record system. No lending is ever deleted to "clean" history.

## The collective (structural)

**9. Placement discipline extends to writes.** Lendings the app creates carry explicit `_sharing` (domain) in the create payload — the sole-create-path lesson (#25) applied to a new type. "Recorded" means server-confirmed; no optimistic lending state anywhere (the "ready" rule, unchanged).

**10. The write path is the librarian's alone.** No member surface can create or edit a lending. The live gate proves BOTH seats: librarian sees tools and completes a real check-out + return on device; member seat shows the result and offers no write path (structural check + fail-closed rights read, with positive control).

## The future

**11. Everything else decorates this.** Renewals (`renewed_at` sits ready, parked by name until practice asks) · reservations · reminders · lost/damaged handling (`condition` exists, private) · cataloguing UI · barcode use (`barcode` exists, private). None of it is foreclosed; all of it is deliberately absent.

## Settle-first block — for Mihkel (PO defaults stated)

1. **Who records transactions?** Default: **librarian-mediated only** — matches choir practice (scores pass through hands at rehearsal). Alternative: member self-service checkout too. (Story 2 assumes the default.)
2. **Bulk flows in 1.0?** Default: **yes, check-out and return both** — with 552 copies and ~130 singers, per-copy clicking is unusable at hand-out time; bulk *is* the product. Alternative: single-transaction 1.0, bulk later (leaner, but likely unusable for the season handout).
3. **Librarian seat = rights on the `library` entity** (T5.1 mechanism, admin grants via Entu, app never manages it). Default: yes. Note the honest edge: an org admin without library rights sees no librarian tools — deliberate (rights say, not role says); Mihkel can hold both.
4. **`assigned_until` = optional due date; overdue = display state only.** Default: yes (story 3). Alternative: mandatory due dates.
5. **Renewals out of 1.0** (story 11). Confirm the park.

## Deliberately not in these stories

Reservations · reminders/notifications · lost/damaged workflow · cataloguing/editing the collection (stays an Entu admin act) · barcode scanning · lending `notes` on any member surface (private, stays so) · any enforcement mechanics.

---

*(PO-drafted 2026-08-08, unattended, on Mihkel's commission; grounded in T6.1's live-verified schema, the T6.2/T6.2b visibility record, and the T5.1 rights mechanism; ratifies with the future Lending 1.0 epic sign-off; corrections in place here.)* (*PO:Gama*)
