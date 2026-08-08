# User stories — Nav 1.0 (slice 5, epic [#49](https://github.com/mvox-dev/mvox-app/issues/49))

**The first before-not-after stories page** (Mihkel, 2026-08-08: *"we should prepare them actually __before__ not after dev cycle"* — [Decision 21](Decision-user-stories-wiki-before-dev)). Written after #49's sign-off but **before any shell code exists** (T5.2 holds on the T5.0 shape pick); the epic's acceptance criteria derive from these stories. Future slices: stories drafted at epic design, ratified with sign-off.

**Status:** all stories below RATIFIED 2026-08-08 by #49's sign-off (Mihkel, verbatim: *"#49 is well-built. your suggestions accepted"*). **Shape story RATIFIED 2026-08-08 by the T5.0 pick, corrected form (on #49): three shapes at three breakpoints — portrait phone = A (bottom tab bar), landscape phone/tablet = C (spine rail), desktop = B (top bar).** Supersedes the interim "A+C" phrasing; T5.2 builds all three responsive states.

---

## The member

**1. One app, not five pages.** As a member, I move between Agenda, Roster, and My profile from a persistent nav — any surface within two taps of any other, the current one visibly active. I never need to know a URL.

**2. My language.** The nav reads in my language (en/et/lv/uk), works from the keyboard, and carries honest aria semantics.

**3. If I haven't finished my profile,** the nav is visible but locked: I can see the app's shape, but every entry routes me to my profile page until the mandatory name is confirmed. (Composes with invite-chain story 12 — the #28 gate.)

**4. If I belong to more than one collective,** a switcher appears in the nav; with exactly one collective I never see it.

## The admin

**5. Invite is one tap away.** As an admin, the nav shows me Invite; as a plain member, that entry simply doesn't exist for me. **Hiding is convenience, not the boundary** — the admin page's own enforcement is the security, and the live gate observes it once from a member seat (deep-link → refused).

**6. If the app cannot tell whether I'm an admin,** it shows me no admin entry — hidden is the safe default, because links are not access. (Mechanism: T5.1's report-first derivation from source.)

## The anonymous visitor

**7. No nav at all** — the login surface only. The app's shape is for members.

## The future (growth — Mihkel's rider, verbatim: *"please also consider the nav items, that are yet to come (we have librarian functionality to do)"*)

**8. When librarian functionality arrives,** its entry is a row added to a declarative list — label, route, icon, visibility predicate — not a redesign. The chosen shape (T5.0 pick pending) carries a stated path past ~5 entries, demonstrated in the visuals with a mock Library entry. Per-entry predicates anticipate librarian as a plausibly distinct seat kind (rights are roles); T5.1 reports whether scope-level rights are distinguishable — nothing librarian-shaped is built in this slice.

## Deliberately not in these stories

New surfaces of any kind · rights administration (reading admin-ness is in; changing rights is not) · notifications/badges · search · offline/PWA. Nav shows what exists.

---

*(Authored by the PO from #49's signed-off record, 2026-08-08. Corrections in place here; the epic links this page and its acceptance criteria derive from it.)* (*PO:Gama*)
