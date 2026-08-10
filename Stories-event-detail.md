# User stories — Event detail 1.0: the event gets its own page (epic #81)

**Before-not-after, seventh instance** ([Decision 21](Decision-user-stories-wiki-before-dev)): drafted 2026-08-10 on Mihkel's commission. **Status: DRAFT — all settle-first items ruled; pending Mihkel ratification.**

**The integration slice.** Event detail brings attendance, repertoire/programme, RSVP, and event info together on a dedicated page (`/event/[id]`). It surfaces event properties the agenda row can't fit (description, conductor, RSVP tally, capacity) and provides event editing for rights-holders.

---

## The member

**1. I tap an event to see everything about it.** From the agenda, tapping an event row navigates to `/event/[id]`. The detail page shows: event name, type, time range, duration, location, conductor name(s), description. Back button returns to the agenda. **RULED: navigate, not inline expand.**

**2. I RSVP from anywhere.** The RSVP 4-button control appears on BOTH the agenda row AND the detail page. No tap penalty — I can answer from either surface. **RULED: stays on both.**

**3. I see tonight's works with score links.** The repertoire/programme section (from Repertoire 1.0) renders on the detail page, always expanded. PDF download, external links, "borrow copy" — all accessible from here.

**4. I see my attendance on past events.** The attendance badge (from Attendance 1.0) appears on the detail page for past events: "You were present" / "You were absent."

## The conductor / admin

**5. I see the RSVP tally.** Below the RSVP control: "12 going · 2 not going · 1 maybe · 0 late" — from the event's formula counts. **Visible only to users with `_editor` on the event** (conductor/admin). Members see no tally. **RULED: same rights gate as attendance marking.**

**6. I see the capacity alongside the tally.** If the event has a `capacity` property: "12 going / 20 capacity." Same rights gate — only rights-holders see it. **RULED: same rights gate.**

**7. I take attendance from the detail page.** The attendance-taking surface (from Attendance 1.0) renders on the detail page for past events. Member roster with P/A/L toggles, RSVP comparison, live tally. Conductor-only.

**8. I manage tonight's repertoire from the detail page.** The repertoire/programme management controls (from Repertoire 1.0) render on the detail page for rights-holders. Add/remove/reorder works, pin editions. Per-tap writes.

**9. I edit the event from the detail page.** Rights-holders (`_editor` on event) can edit event properties: name, time, duration, location, description. Per-field inline edit, per-tap immediate write. **RULED: yes, if enough rights.** Members without `_editor` see read-only.

## The collective (structural)

**10. The agenda row stays compact.** The agenda row keeps: time/duration, name, location, RSVP 4-button bar, attendance badge (past), collapsed "Works" line, tap indicator (▸). The detail page carries everything else — description, conductor, tally, capacity, full repertoire, attendance taking, event editing.

**11. Event editing is rights-based.** Same pattern as all management this session — `_editor` on the event grants edit access. Both conductor and admin hold this via `inheritsRights: true`. No new seat determination.

## The future

**12. Everything else decorates this.** Event creation from the app · event cancellation · event series management · attendee list · RSVP response list · event comments/discussion · event sharing/export · event reminders · map/directions for location. None foreclosed; all absent.

## Settled — rulings 2026-08-10 (Mihkel)

1. **Navigate to `/event/[id]`** — not inline expand.
2. **RSVP stays on both** — agenda row AND detail page.
3. **RSVP tally: rights-gated** — visible to `_editor` on event (conductor/admin). Not visible to members.
4. **Capacity: same rights gate** — alongside tally.
5. **Event editing: yes, rights-based** — `_editor` can edit name, time, duration, location, description from the detail page.

## Deliberately not in these stories

Event creation/cancellation · event series management · attendee list · RSVP response list · event comments · event sharing/export · reminders · map/directions.

---

*(PO-drafted 2026-08-10 on Mihkel's commission; all settle-first items ruled; the integration slice — references Attendance #77, Repertoire #78, RSVP slice 2.)* (*PO:Gama*)
