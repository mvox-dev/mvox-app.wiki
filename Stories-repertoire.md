# User stories — Repertoire 1.0: what are we rehearsing, what are we performing (epic #78)

**Before-not-after, fifth instance** ([Decision 21](Decision-user-stories-wiki-before-dev)): drafted 2026-08-10 on Mihkel's commission. **Status: DRAFT — all settle-first items ruled; pending Mihkel ratification.** Absorbs Programme 1.0 (#79) — both junction types (`repertoire_item` + `program_item`) in one slice.

**Two junction types, zero new types needed.** `repertoire_item` (season→work) and `program_item` (event→edition) both exist in the v4E schema. This slice connects the library (what we have) to the agenda (what we're doing). Members see which works are on tonight's rehearsal and can access the score directly.

**Semantic precision (Mihkel, 2026-08-10):**
- **Season editions** = "works we are going to rehearse this season" (the repertoire)
- **Event editions** = context-dependent: rehearsal = "works we rehearse tonight" (subset/narrowing); concert = "works being performed" (the programme, with ordering)
- **Fallback:** no event-level editions → season repertoire shows (full set)
- **Collapsed label:** "Works" (neutral, fits both contexts)
- **Ordered (concert with ordinals):** numbered ("1. Spem in alium"). **Unordered (rehearsal):** just names. The ordering signals the context.

---

## The member

**1. I see what we're rehearsing tonight.** On each event row on the agenda, a collapsed "Works" line shows the repertoire. Tapping expands to the full list with editions and score links. Source: event-level editions if set, otherwise the season's active repertoire.

**2. I can download the score.** In the expanded repertoire view, each work's pinned edition shows functional links: **PDF download** (if `edition.file` exists, direct S3 link) and **external links** (IMSLP, YouTube, publisher site). The member taps and gets the score. **Prerequisite: `edition.file` and `edition.external_link` widened from private to domain** (Mihkel ruling 2026-08-10).

**3. I can borrow a copy from here.** The expanded view links to the library page filtered to this edition's copies — "borrow a copy" connects repertoire to lending. The member sees which copies are available without navigating away.

**4. I see what we're performing at a concert.** For concert events, the expanded view shows works in performance order (numbered by `program_item.ordinal`): "1. Spem in alium, 2. Mass in B minor." The ordering signals this is a concert programme, not a rehearsal list.

**5. I see the repertoire status on the library page.** On the library browse tree, works in the current season's repertoire show a status badge (`active` / `learning`). "What should I practice?" is answered at a glance. Retired/dropped works are hidden from members on the agenda (ruling #4).

## The conductor / admin

**6. I manage the season's repertoire.** From the expanded repertoire view on any event, rights-holders (admin or conductor — **RULED: "whoever has enough rights"**) see management controls:
- **Add work** — picker from the library's works. Creates a `repertoire_item` under the current season. Per-tap immediate write.
- **Status toggle** — inline: learning ↔ active ↔ retired ↔ dropped. Per-tap immediate write.
- **Pin edition** — picker from the work's editions. Sets `repertoire_item.edition`. Per-tap immediate write.
- **Remove** — deletes the `repertoire_item`. Work stays in the library.

**7. I set tonight's specific programme.** For a specific event, the conductor can narrow or override the season repertoire:
- **Add to tonight** — picks from the season's repertoire or directly from works. Creates a `program_item` for this event.
- **Reorder** — sets `program_item.ordinal` (concert programme ordering).
- **Remove from tonight** — deletes the `program_item`.

Once any `program_item` exists on an event, the event shows its own list instead of the season fallback.

**8. I don't need a special role.** Rights-based access: `_editor` on season (for repertoire_items) and `_editor` on event (for program_items). Both conductor and admin hold these rights via `inheritsRights: true` from organization. No new seat determination needed — the existing rights chain carries it.

## The collective (structural)

**9. The source hierarchy is clear.** Event editions → season repertoire fallback. The conductor narrows per-event by adding event editions. The member sees whichever level applies. No mixing — if event editions exist, they replace the season list entirely for that event.

**10. Files become accessible.** `edition.file` and `edition.external_link` prop-defs widened from private to domain. Members can see and download uploaded PDFs and external links. This is a deliberate sharing change — the score library becomes functionally useful, not just a catalog.

## The future

**11. Everything else decorates this.** Rehearsal notes per event ("focus on mm. 34-50") · per-section repertoire (soprano rehearses different works than bass) · rehearsal scheduling from repertoire · version comparison between editions · score annotations · integration with external score platforms. None foreclosed; all absent.

## Settled — rulings 2026-08-10 (Mihkel)

1. **Integrated into agenda, not separate view** — collapsed "Works" element per event with PDF links.
2. **Rights-based management** — "whoever has enough rights" (admin + conductor).
3. **Both levels: per-season AND per-event** — absorbs Programme #79.
4. **Only active repertoire on agenda** — retired/dropped hidden from members.
5. **Pinned edition = functional link** — PDF download + lending link + external links.
6. **Edition file/external_link widen: private → domain** — members see PDFs.
7. **Concert programme ordering in 1.0** — `program_item.ordinal` rendered as numbered list.
8. **Library badges in scope** — works in repertoire show status badge on library browse.
9. **Close #79 as absorbed.**
10. **Collapsed label: "Works"** — neutral, fits rehearsal and concert.
11. **Ordered = concert (numbered), unordered = rehearsal (names only)** — ordering signals context.

## Deliberately not in these stories

Rehearsal notes per event · per-section repertoire · rehearsal scheduling · version comparison · score annotations · external platform integration · rehearsal planning from repertoire.

---

*(PO-drafted 2026-08-10 on Mihkel's commission; all settle-first items ruled; grounded in v4E schema (repertoire_item, program_item, edition.file), the library data layer, and the agenda page layout; absorbs Programme 1.0 #79.)* (*PO:Gama*)
