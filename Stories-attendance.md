# User stories — Attendance 1.0: the conductor records who showed up (epic pending)

**Before-not-after, fourth instance** ([Decision 21](Decision-user-stories-wiki-before-dev)): drafted 2026-08-10 on Mihkel's commission during the Lending 1.0 build. **Status: DRAFT — settle-first items ruled inline; pending Mihkel ratification.** Successor to the RSVP slice (slice 2, [Decision-slice-2-accepted-rsvp](Decision-slice-2-accepted-rsvp)) — RSVP is "will you be there?", attendance is "were you there?"

**Symmetric to RSVP by design** (Mihkel's ruling). Both are per-event per-member status records. The difference: who writes (member writes RSVP, conductor writes attendance) and when (before vs after the event). The member sees both side by side on the agenda. Aggregates follow the same sentinel-formula pattern (counts visible on the event, individual records private or domain-scoped).

**Schema changes needed** — the current v4E schema defines `attendance` but lacks conductor identification. Two new prop-defs: `conductor` (person ref, multi-value) on `season` and `event`. The conductor seat is **data-driven** (a ref property names the conductor), **not rights-driven** (no `_owner`/`_editor` check like the librarian seat). RSVP→attendance comparison is 1.0 scope. **RSVP `_sharing` widen from `private` to `domain`** is a prerequisite (Mihkel ruling 2026-08-10) — the conductor needs to read individual RSVPs, not just sentinel aggregates, to compare who said "going" vs who showed up.

---

## The member

**1. I see whether I was there.** On the agenda, each past event shows my attendance status (present/absent/late) alongside my RSVP answer. "Said going, was present" or "said going, was absent" — the comparison is visible without clicking anything.

**2. I see my attendance track record.** A season summary: how many events I attended vs how many occurred. My own data, visible to me. Not a leaderboard, not a guilt tool — just a fact I can see.

**3. I don't do anything to get recorded.** The conductor marks attendance; I just show up. No check-in button, no self-report. Same as RSVP story 2 in lending ("borrowing costs me nothing") — the member's cost is zero.

## The conductor

**4. I am a conductor by name, not by rights.** **RULED (Mihkel, 2026-08-10): conductor = ref property on `season`, overridden by ref property on `event`.** The app reads the conductor ref(s) to determine who conducts. Multi-value: multiple conductors per season/event (Mihkel's ruling). Not a rights-based seat pattern — a data reference. Granting conductor-ness is an admin act (adding person refs to the property), not an Entu rights grant.

**5. I take attendance in seconds.** After a rehearsal (or during), I open the event on my phone and see the member roster with status options (present/absent/late). **Each tap saves immediately — same instant-commit pattern as RSVP** (RULED, Mihkel 2026-08-10: "inline, instant effect, no confirm button"). No batch confirm step, no discard. Tap P on Alice → saved. Tap A on Bob → saved. The tally updates from actual saved data after each tap.

**6. I see the RSVP comparison at a glance.** While marking attendance, each member's RSVP answer is visible next to their attendance slot. "Alice said going" — I tap present. "Bob said not going" — he's indeed absent, or he showed up anyway. The comparison helps me mark faster and catches discrepancies. **Prerequisite: RSVP `_sharing` widened from `private` to `domain`** (Mihkel ruling 2026-08-10). The conductor reads individual RSVPs directly, not just the aggregate sentinel counts. This is a deliberate privacy change — all members see each other's RSVP answers (who said going/not going), not just their own. No prior read logic or sentinel formulas need adjustment (Mihkel's note: sentinels bypass rights anyway).

**7. I see who's reliably present.** Per-member attendance rate for the season — the same data as story 2, but I see everyone's, not just my own. This is the conductor's planning surface: who can I count on for the concert?

## Conductor inheritance — the conditional merge/override model

**RULED (Mihkel, 2026-08-10):** the relationship between `event.conductor` and `season.conductor` is neither pure override nor pure merge:

- **No overlap** between event.conductor and season.conductor → **merge.** The event conductors supplement the season conductors. A guest conductor joins the regulars for one rehearsal; both the guest and the regular conductors see conductor tools.
- **Any overlap** between event.conductor and season.conductor → **override.** The event.conductor list replaces season.conductor entirely. Only the people listed on the event are conductors for that event.

**Why this model (Mihkel's reasoning, documented as an explicit deliverable):**

Overlap signals **intent to replace.** If you re-list a regular conductor on a specific event's conductor property, you're being deliberate about the roster for that event — "only these people conduct." You wouldn't bother re-listing someone who's already inherited unless you meant to narrow the set.

No overlap signals **addition.** A name that doesn't appear on the season's conductor list is a guest — someone brought in for one event. The regular conductors are still present and still conducting; the guest supplements them.

**The mechanics:**

```
seasonConductors = season.conductor[] (person refs, may be empty)
eventConductors  = event.conductor[]  (person refs, may be empty)

if eventConductors is empty:
    activeConductors = seasonConductors          # inherit season

else if overlap(eventConductors, seasonConductors):
    activeConductors = eventConductors            # override — deliberate reassignment

else:
    activeConductors = union(seasonConductors, eventConductors)  # merge — guest joins regulars

isConductor = activeConductors.includes(myPersonId)
```

This means three admin scenarios have clear, predictable results:
1. **Normal rehearsal** (no event.conductor set): season conductors conduct. Zero admin effort.
2. **Guest conductor joins** (event.conductor = [guest], no overlap with season): guest + regular conductors all see tools. One admin act: add the guest's person ref.
3. **Substitution** (event.conductor includes a regular conductor + anyone else, or just a subset): only the event's list conducts. Admin re-lists deliberately to signal "only these."

## The collective (structural)

**8. Attendance is domain-visible.** Attendance entities live under `event` (child of event, created by conductor). `_sharing: domain` — every member can read all attendance records (not just their own). This is the same visibility model as lending (domain-open ruling), not the RSVP model (private). The difference: RSVP is "my private intention," attendance is "the observable fact that I was in the room."

**9. The sentinel pattern carries the counts.** Attendance aggregates appear on events via the same sentinel-formula mechanism as RSVP counts (`rsvp_going_count` etc.). New formulas: `attendance_present_count`, `attendance_absent_count`, `attendance_late_count`. Everyone sees the aggregate; the individual records are domain-readable.

**10. Write paths match the conductor seat.** Attendance create/edit is the conductor's alone. No member can mark their own or anyone else's attendance. The live gate proves the seats: conductor completes a real attendance batch; member seat reaches no attendance write.

## The future

**11. Everything else decorates this.** Excused-absence tracking (derivable from RSVP + attendance, no new field needed for 1.0) · absence notifications/alerts · attendance-gated participation (e.g., "must attend 80% to perform") · section-level attendance views · multi-season trends · attendance export. None foreclosed; all deliberately absent.

## Settled — rulings 2026-08-10 (Mihkel, in planning session)

1. **Symmetric to RSVP** — both per-event per-member status records, visible side by side.
2. **Event level for 1.0** — series-level attendance not contemplated.
3. **RSVP→attendance comparison is 1.0** — visible while marking attendance and on the member's agenda.
4. **Conductor = multi-value ref property on season/event** — data-driven, not rights-driven. Conditional merge/override inheritance (documented above).
5. **Attendance child of event, domain sharing** — conductor creates, all members read.
6. **RSVP `_sharing` widen: private → domain** — the conductor needs individual RSVPs for story 6. Existing RSVP entities re-aggregated; `createRsvp` updated to send `_sharing: domain`. No formulas or read logic change (Mihkel: "no prior logic or formulas need adjustment"). This is a deliberate privacy change — members see each other's RSVP answers.

**Additional UX rulings (2026-08-10, Mihkel):**

7. **All past events shown** — no limit on recent events. "I don't get why we have to limit it at all." The season is the natural boundary.
8. **Inline, instant effect, NO confirm button** — each P/A/L tap saves immediately to the server. Same pattern as RSVP (tap → immediate save). No batch confirm, no discard. Every tap is committed. The tally updates from actual saved data.
9. **Season summary always visible** — not collapsed, not conditional on data existing.

## Deliberately not in these stories

Excused-absence tracking · absence notifications/alerts · attendance-gated rules · section-level views · multi-season trends · export · self-check-in · attendance notes on any member surface.

---

*(PO-drafted 2026-08-10 on Mihkel's commission; settle-first items ruled inline; grounded in the RSVP implementation (slice 2, `rsvpData.ts`), the v4E attendance type, and the event/season schema; conductor model and conditional inheritance are Mihkel's rulings.)* (*PO:Gama*)
