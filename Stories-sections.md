# User stories — Sections 1.0: the roster grouped by voice sections (epic #80)

**Before-not-after, sixth instance** ([Decision 21](Decision-user-stories-wiki-before-dev)): drafted 2026-08-10 on Mihkel's commission. **Status: DRAFT — all settle-first items ruled; pending Mihkel ratification.**

**Zero new types needed.** `section` (recursive voice grouping) and `voice` (global taxonomy) exist in the v4E schema. `member.current_section` (ref to section) is already fetched by the roster data layer but not rendered. This slice surfaces the grouping and adds management.

---

## The member

**1. I see who sings what.** The roster is grouped by sections (Soprano, Alto, Tenor, Bass, etc.). I see my section and everyone else's at a glance. Section headers show member counts.

**2. I can still find anyone by name.** Tapping the column header switches between grouped view (section+name) and flat alphabetical (name only). The flat view still shows each member's section as secondary text. Not a toggle — the column header IS the sort control.

**3. I see sub-sections.** If sections have sub-sections (Soprano 1, Soprano 2), they nest under their parent with indentation. The parent header shows the total count (recursive).

## The admin / conductor

**4. I assign members to sections from the roster.** Each member row has an inline section picker (dropdown). I tap it, pick a section, the member moves — per-tap immediate write. I can also unassign (move to "Unassigned"). **RULED: "section management in app, not Entu admin act."**

**5. I create new sections on the spot.** The section picker includes a "New section..." option. Tapping it shows an inline form: name + optional parent section. "Create + assign" creates the section AND assigns the current member in one action. **RULED: always assigns current member.**

**6. I reorder sections by dragging.** When sections are collapsed, drag handles appear on section headers. I drag to reorder — per-drag immediate write updates `display_order`. **Only available when collapsed** — expanded sections show members, not drag handles. Touch: long-press to initiate. **RULED: "admins can drag-reorder sections in the app, when sections are collapsed."**

**7. I don't rename or delete sections from the app (yet).** Delete and rename are parked for a later version. **RULED: parked.**

## The collective (structural)

**8. Section assignment = `current_section` ref.** Moving a member between sections updates `member.current_section` (a reference to the section entity). The multi-parent relationship (member as child of section) exists in the schema but `current_section` is the primary/displayed one for 1.0.

**9. No voice type display.** Sections are identified by name only (e.g., "Soprano"), not by the `voice` taxonomy ref. For a choir, all sections are vocals — voice type is redundant. **RULED: not in 1.0.**

## The future

**10. Everything else decorates this.** Section rename/delete · voice-type display · per-section attendance/repertoire views · section-leader role (schema `roleMapping._editor = 'section-leader'`) · section-specific events · multi-section membership display · section capacity/balance tools. None foreclosed; all absent.

## Settled — rulings 2026-08-10 (Mihkel)

1. **Column header sorting** — section+name (grouped, default) or name (flat). Column header is the sort control.
2. **Sub-sections supported** — recursive nesting, used in polyphony.
3. **Section management in app** — not Entu admin act.
4. **No voice type display** in 1.0.
5. **Collapsible sections** with member counts in headers.
6. **Section picker on member rows** — inline dropdown, per-tap immediate assignment.
7. **"New section" = create + assign** — always assigns current member.
8. **Delete/rename parked** for later version.
9. **Drag-reorder sections** — collapsed headers, admin, per-drag immediate write on `display_order`.

## Deliberately not in these stories

Section rename/delete · voice-type display · per-section attendance views · per-section repertoire · section-leader role · section-specific events · multi-section membership display · section capacity/balance.

---

*(PO-drafted 2026-08-10 on Mihkel's commission; all settle-first items ruled; grounded in v4E schema (section, voice, member.current_section) and the current roster data layer.)* (*PO:Gama*)
