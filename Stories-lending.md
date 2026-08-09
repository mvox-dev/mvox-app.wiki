# User stories — Lending 1.0: the checkout/return loop + the librarian seat (epic #71)

**Before-not-after, third instance** ([Decision 21](Decision-user-stories-wiki-before-dev)): drafted 2026-08-08 on Mihkel's commission, unattended per his word. **Status: RATIFIED 2026-08-09, five settle-first items ruled by Mihkel; REVISED 2026-08-10 — request mechanism DROPPED (YAGNI ruling), scope narrowed to checkout/return + "my loans."** Successor to [Stories-library](Stories-library) exactly as its story 6 promised.

**The data model carries the lending loop as-is** (live-verified in T6.1's grooming, zero drift): `lending` = `copy` (ref) + `member` (ref) + `assigned_at` + `assigned_until` + `returned_at` + `renewed_at` + `name`/`notes`. Check-out, due-date, return are representable with **zero schema growth**. The five availability fields are already domain-visible (T6.2/T6.2b); `name`/`notes`/`renewed_at` stay private.

---

## The member

**1. I can see what I have out.** My current loans — which copies, since when, due when if a due date was set — visible in the app on the library browse page (collapsed form). This is a *filter*, not new visibility: every member already sees who-has-what by the domain-open ruling; "mine" is the same data centered on me. **Placement RULED 2026-08-10: library browse page, collapsed form.**

**2. Borrowing costs me nothing.** The librarian hands me the score at rehearsal and records it; the app reflects it. No member action is part of the recording loop.

**~~3. I can ask for a copy from where I'm browsing.~~** **DEFERRED (YAGNI ruling, 2026-08-10).** Originally ruled IN by Mihkel 2026-08-09 (verbatim: *"librarian registers, but member could actually look the library and apply for a copy. so librarian knows to bring a copy along next time they meet"*). Dropped from Lending 1.0 because all three implementation mechanisms evaluated (reuse `lending` type, `requested_by` property on `copy`, new `copy_request` type) had structural rights problems — members lack write access in the library entity hierarchy. The core feature is checkout/return; requests come in a future slice if practice asks.

**4. Overdue is a visible state, not an enforcement.** A loan past its `assigned_until` renders as overdue — to me and to the librarian. No reminders, no blocks, no shame mechanics. **Due date OPTIONAL — RULED ("optional").**

## The librarian

**5. I am a librarian by rights, not by role-field.** **RULED ("yes, edge also yes"):** the seat is determined by the proven T5.1 mechanism aimed at the `library` entity — whoever holds `_owner`/`_editor` on it sees librarian tools; granting librarian-ness is an Entu rights act (admin's), never app state. The accepted edge: an org admin without library rights sees no librarian tools — rights say, not role says. Fail-closed: no rights visible → tools hidden; HTTP failure → retryable, never settled-not-librarian (the #49 composition, reused verbatim).

**6. I check out a copy in seconds.** From any copy (or from a member): pick the borrower, done — `assigned_at` stamps now; `assigned_until` optional. The copy immediately shows out-with-name everywhere, server-confirmed.

**7. I hand out a stack with checkboxes.** **RULED shape (Mihkel, verbatim): "bulk flow where librarian looks a long list of names and marks checkboxes for lendings?"** — the bulk surface is roster-centric: pick the edition/copy set, then the member list with a checkbox per name; ticked names get lendings in one confirmed batch. Returns mirror it (season-end collection, same list, same checkboxes).

**~~8. I see who is waiting for what.~~** **DEFERRED (follows story 3; no requests = no requests list).** Originally: the open requests as a list, so the trip to the archive happens once. Revisit when/if the request mechanism is added.

**9. The ledger is just the data.** Per-copy and per-member history is the domain-visible lending data organized, not a new record system. No lending is ever deleted to "clean" history.

## The collective (structural)

**10. Placement discipline extends to writes.** Lendings the app creates carry explicit `_sharing` in the create payload — the sole-create-path lesson (#25) applied to new write paths. "Recorded" means server-confirmed; no optimistic lending state anywhere (the "ready" rule, unchanged).

**11. Write paths match seats.** Lending create/edit is the librarian's alone; no member surface can create or edit a lending. The live gate proves the seats: librarian completes a real check-out + return on device; a member cannot reach any lending write (structural check + fail-closed rights read, with positive control).

## The future

**12. Everything else decorates this.** Copy requests (member apply-for-copy) — **DEFERRED from Lending 1.0 (YAGNI ruling 2026-08-10)**, revisit if practice asks · renewals — **RULED OUT ("YAGNI")**, `renewed_at` sits in the schema untouched · full reservations with queues/holds · reminders/notifications · lost/damaged handling (`condition` exists, private) · cataloguing UI · barcode use (`barcode` exists, private). None of it is foreclosed; all of it is deliberately absent.

## Settled — the five settle-first items, ruled 2026-08-09 (Mihkel, in PO session) + revision 2026-08-10

1. **Transaction actor:** librarian registers lendings. ~~Member browse-and-apply flow~~ **DEFERRED 2026-08-10** (structural rights problems on all mechanisms evaluated; YAGNI for 1.0). Original ruling preserved: *"librarian registers, but member could actually look the library and apply for a copy. so librarian knows to bring a copy along next time they meet"* — intent stands for a future slice.
2. **Bulk flows: IN, roster-checkbox shape** — *"bulk flow where librarian looks a long list of names and marks checkboxes for lendings?"* → story 7.
3. **Librarian seat = rights on the `library` entity, edge accepted** — *"yes, edge also yes"* → story 5.
4. **Due date: optional** — *"optional."* → story 4.
5. **Renewals: out** — *"YAGNI"* → story 12.

**Additional rulings (2026-08-10 planning session):**

6. **"My loans" placement:** library browse page, collapsed form → story 1.
7. **Request mechanism: DROPPED (YAGNI).** All three options (reuse lending / `requested_by` on copy / new `copy_request` type) had structural problems; the core feature is checkout/return → stories 3, 8 deferred.
8. **Schema freedom:** no governance gate on v4E schema changes (standing ruling reaffirmed).

## Deliberately not in these stories

Copy requests (YAGNI-deferred from Lending 1.0) · full reservations (queues, holds on specific copies) · reminders/notifications · lost/damaged workflow · cataloguing/editing the collection (stays an Entu admin act) · barcode scanning · lending `notes` on any member surface (private, stays so) · any enforcement mechanics.

---

*(PO-drafted 2026-08-08 unattended on Mihkel's commission; all settle-first items ruled by him 2026-08-09, verbatim carried above; revised 2026-08-10 — request mechanism dropped per YAGNI ruling, scope narrowed to checkout/return + "my loans"; grounded in T6.1's live-verified schema, the T6.2/T6.2b visibility record, and the T5.1 rights mechanism.)* (*PO:Gama*)
