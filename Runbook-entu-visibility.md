# Runbook — Entu visibility, rights, and db-selection

- **Status:** Active · 2026-08-06
- **Built from:** the verified anchor `mvox_v4e_web docs/architecture/entu-rights-and-visibility-model.md` @`6a519b9`; slice-1 live behaviour
- **Companion:** [Entu & mvox glossary](Reference-entu-glossary) — terms and mechanics. This page is the *doing* half.

**How to use this.** Each entry states the goal or symptom, the mechanism that governs it, and the check to run. Mechanism claims carry the anchor's `file:line` provenance so you can verify rather than trust. **Do not extend this page from a repo doc** — extend it from `entu-api` source or from something observed live, and say which.

---

## 0. Where a `person` comes from — and why, right now, one doesn't

**Read this before assuming a signed-in user has a record.** It is the first thing every other entry depends on, and it is currently false in the direction people assume.

**Mechanism** · [SRC] `entu-api routes/auth/index.get.js:224` (the gate), `:289` (`createUserForAccount`)
Entu auto-creates a `person` on OAuth sign-in **only when the sign-in carries `db=` scoping to a single account** (and no `invite=`). The database entity must also carry a valid self-referencing `add_user` — polyphony's does, and the auto-create has demonstrably worked through it before.

> **QUALIFIED 2026-08-07 — "valid self-referencing" overstates; the code checks only existence.** Finn's source read (slice-4 `add_user` question, mvox-app#29): the auto-create gate and its parent discovery read `add_user.reference` behind a bare **`$exists`** bar (`index.get.js:236, 295-303`) — **no self-referencing comparison, no validation of the value anywhere; `add_user` is pure admin data to entu-api.** "Self-referencing" described polyphony's *historical value* (it pointed at the db entity's own `_id`), not a code requirement. The consequence that matters: **ANY `add_user` value re-arms public auto-provision — there is no safe shape.**
> Also historical since 2026-08-06: **polyphony's sole `add_user` value is deleted** (mvox-app#22), so "polyphony's does" is past tense. The invite flow derives the person-parent from the database entity's own `_id` instead — same parent, no property, `add_user` stays deleted (fix lands at the T4.9 seam, mvox-app#29). This paragraph's §0 framing ("one doesn't get created") predates slice 4's invite path entirely; the fuller §0 rewrite follows T4.9's live gate. (*PO:Gama*)

**Our app deliberately does not pass it** · [SRC] `mvox-app src/routes/auth/[provider]/build-oauth-init-url.ts:16`, `src/lib/auth/exchange.ts:29` — both say *"DB-AGNOSTIC / DB-LESS BY DESIGN (T3): no `?db=` is passed."*

**Consequence, verified live 2026-08-06:** **a brand-new identity signing in gets no `person` in polyphony at all.** Auto-provisioning is **off by construction**, not broken. The accounts that do have persons predate the db-less login. A fresh sign-in reports "no collectives yet" — which is accurate, and not the bug it resembles.

**Do not read this as a missing parameter to switch on.** The absence was a considered T3 decision (one deployment, runtime db-selection from the token, no build-time db binding). Passing `db=` would turn auto-create on *and* revisit that decision — a design change, not a flag.

**So a new member's `person` gets created by exactly one of:**
1. **Passing `db=` at OAuth init** — enables auto-create; requires re-opening T3's db-less reasoning.
2. **A dedicated create path** — invite/onboarding flow, or an ops action.

**This is the onboarding slice's opening question**, and it is materially larger than the "what you see with zero collectives" screen the candidate description implied. Anyone grooming onboarding should start here rather than rediscovering it.

**Consequence for test fixtures:** a second test account cannot be stood up by signing in. It has to be created deliberately — which also means such a fixture is a *constructed* case and tells you nothing incidental about what a real new member's record looks like.

---

## 1. Make a field visible to members but not outsiders

**Goal:** in-collective readers see `phone`; nobody else does.

**Mechanism:** exposure requires *both* levels to permit it — the **property definition's** `_sharing` decides the bucket (`aggregate.js:113-121`, `:148-154`), and the **entity's own** `_sharing` must allow that tier or the whole bucket is deleted (`aggregate.js:269-275`). The entity **type's** `_sharing` acts as a cap on top (`aggregate.js:94`).

**Do:** set the prop-def `phone` to `_sharing: domain`; leave `idcode`, `birthdate`, `notes` at `private` (or unset — unset exposes nothing); ensure the `person` entity itself is `domain`.

**Check:** read the entity as an in-collective user (expect `phone`, no `idcode`) and as an authenticated user from another database (expect 403 or public-only). Both directions matter — a one-sided check cannot distinguish "correctly hidden" from "broken read".

**Trap:** buckets are **write-time snapshots**. Changing a prop-def's `_sharing` does **not** retroactively update entities already written; they keep the buckets they were stored with until re-aggregated. Under [import is last](Decision-import-is-last) this never bites — set sharing at type-creation while no instances exist. If real data ever precedes a sharing change, re-aggregation becomes a required migration step, not an optional one.

---

## 1b. Create an entity that must be private — the create-time `_sharing` copy

**Read this before writing any create call for an entity that carries a `_parent`.** It is the single most consequential mechanic on this page for new code, and it is invisible until it bites.

**Mechanism** · [SRC] `entu-api utils/entity.js:296-327` (`inheritParentProperties`, called from `setEntity`'s create-only branch)
On create, entu-api **copies the parent's `_sharing` onto the new child** — but **only when the create payload omits `_sharing`** (`needsSharing = !properties.some(x => x.type === '_sharing')`, `:303`/`:306`). Any explicit `_sharing` in the same POST — including `private` — **suppresses the copy entirely**. It is gated on the request carrying a `_parent` reference; where multiple parents disagree, `public` beats `domain`. Deterministic and synchronous inside the POST: no async re-aggregation, no race.

**The rule, and it applies to every entity type with a `_parent` — not just `rsvp`:**

> **Every create that wants private-by-default must set `_sharing` explicitly in the same POST. There is no other opt-out point.**

**Do:** put `{ type: '_sharing', string: 'private' }` in the create payload. **Do not** create first and correct after — the child is already materialised at the parent's tier in between, and correcting it is a second write that can fail on its own.

**Why this surprises people:** the natural assumption is that a child of a private parent is private, which is true — and the trap is the mirror case. A child of a **`domain`-shared parent silently becomes `domain`**. Our own [contact-subset decision](Decision-in-collective-contact-subset-visibility) makes `person` entities `domain`-shared, so **every child of a person is exposed by default in this product**. That is how slice 2's RSVPs briefly became readable by any member.

**This is distinct from `_inheritrights`** · [SRC] `aggregate.js:168`
The schema's statement that `_sharing` does not inherit via `_inheritrights` is **true and unrelated** — that is the *read-time rights cascade*. This is a *create-time server-side default*, a different mechanism at a different moment. Both can be true at once, and confusing them is what made this hard to pin.

**Provenance note worth keeping:** this is an **entu-api implementation detail, not a v4E design choice.** The canonical schema does not describe it because it is not a schema decision. So the schema is not wrong here — it is silent, and silence about an API's default behaviour is not a claim that no default exists.

---

## 2. Add a new property to the person type

**Do:** decide its tier *before* creating it, and treat `private` as the default. Ask whether an in-collective member has a reason to see it; if the answer needs a paragraph, it is `private`.

**Check:** after creating the prop-def, write one test instance on polyphony and read it back at both tiers. The prop-def's declared sharing and the bucket the value actually lands in are two different things — verify the second, not the first.

---

## 3. Diagnose: a read returns 403 "No accessible properties"

**Mechanism:** all four bucket-selection branches failed (`entity.js:573-586`; 403 raised at `routes/[db]/entity/[_id]/index.get.js:97-102`).

**Work down this list — the first miss is the cause:**
1. **Is there a Bearer token?** No token → the auth block is skipped and `userStr` stays undefined (`middleware/auth.js:31-33`). Anonymous readers only ever reach `public`.
2. **Does the token carry *this* database?** `userStr` is set only if `token.accounts[db]` exists (`auth.js:46-48`). A perfectly valid token for another install fails here — and the platform-wide shared secret (`auth.js:35-36`) means signature validity tells you nothing about scope.
3. **Does the reader actually have a person in this db?** `accounts` is populated only where a `person` entity in that db's own collection matched the login identity (`routes/auth/index.get.js:141-190`). No person, no entry, no access.
4. **Is the entity shared at all?** A `private` entity carries the literal `'private'` in `access` (`rights.js:80-82`), which matches no tier branch. Only an explicit person grant reaches it.

**Note:** the db comes from the **URL path**, not the token (`auth.js:21`). A 403 that looks like a rights problem is often a wrong-database-in-the-path problem.

---

## 4. Diagnose: the read succeeds but a property is missing

**Mechanism:** the read returned exactly one bucket and that property was not in it. Reads never merge buckets and never partially fall back — so a missing field means "not in your tier's bucket", not "no permission for that field".

**Check, in order:** is the prop-def's `_sharing` set to the tier you expect · does the **entity's** own `_sharing` permit that tier (the wholesale retention gate at `aggregate.js:269-275` deletes the bucket otherwise) · does the **type's** `_sharing` cap it (a `domain` type demotes a `public` property to `domain`, `aggregate.js:113-121`) · was the entity **written before** the current sharing configuration (write-time snapshot — see §1's trap).

---

## 5. Diagnose: the user sees no collectives, or the wrong ones

**Mechanism:** two independent stages, and it matters which one you are in.
- **Stage 1 — Entu:** `accounts` lists every db where the user has a real person. Purely Entu's doing; the app cannot add to it.
- **Stage 2 — mvox:** the app filters that list to databases carrying the `mvox_collective` marker.

**Check:** inspect the token's raw `accounts` first. If the expected db is **absent**, it is a person-existence problem in Entu (stage 1) — the marker is irrelevant. If it is **present but not offered**, the database is missing its marker (stage 2).

**Keep straight:** the marker is a **filter, not access control**. Removing it hides a collective from the picker; it revokes nothing, because reads stay gated by db membership and the buckets. Never reason about the marker as a permission.

**Known constraint** [LIVE]: a token `/refresh` does **not** pick up a newly joined collective — that needs a fresh `/auth`. Any mid-session join flow has to account for this in its UX rather than assume a refresh suffices.

---

## 6. Seed a new entity type

**First, classify it — this decides the governance path:**

> *Would this type fit **any** Entu choral app, or **only** mvox-app?*

- **Any choral app** → it is canonical v4E schema. Route through an `entu/research` PR. **Not the PO's to grant.**
- **Only mvox-app** → it is an app extension (markers, app config). **PO sign-off suffices** and the team may seed directly; no PR. Standing ruling, full statement: [App-extension type governance](Decision-app-extension-type-governance).

Routine synthetic-data operations on polyphony — fixtures, markers, test props, refreshes — are pre-authorized and need no per-operation escalation. Genuine **schema-shape** changes still take a quick PO nod. That checkpoint is the guard that keeps the classification above from being made silently, and it has already worked in practice.

---

## 7. Rights changes at runtime

**Mechanism:** `_sharing` is a rights-type property (`entity.js:21-29`); writing or deleting one requires the caller be in `_owner`, or be a `systemUser` service key, which bypasses the check (`entity.js:115-121`, `index.delete.js:140`).

**Consequence:** an auto-provisioned person holds `_editor: self`, not `_owner` — so **a user cannot change their own person's `_sharing`**. Any runtime change needs the service key.

**Design guidance:** stay off this path. Set the sharing posture on the type's prop-defs at creation (§1); then no runtime rights write is needed and the constraint never binds.

---

## 8. Express "all members can see X"

**Short answer: you cannot, as a group.** There is no group- or membership-expansion primitive. The write path validates only that a rights reference *exists* (`entity.js:138`, `:141-153`), so the API will accept `_viewer: <org-entity-id>` — but the read gate matches the reader's own `userStr` against `access` (`rights.js:84-94`), and an org id matches no person, so the grant is **inert**. It will look configured and do nothing.

**Use instead:** `domain` sharing — which under one-db-per-collective *is* "all members" — or explicit per-person grants. The only transitive mechanism that exists at all is the `_inheritrights` parent→child cascade, a structural relationship rather than a rights reference.

---

## 9. Provision a new collective — **PLACEHOLDER, not yet procedure**

Not written as steps, because the db-clone infrastructure is not confirmed. Writing it now would produce exactly the kind of authoritative-looking-but-unverified page this wiki exists to prevent.

What is settled and must land in it when it is written:
- New collective = a **database clone** of the polyphony template.
- Clones **inherit the `mvox_collective` marker** — the feature (born marked) and the hazard (cloning polyphony for a *non-collective* database silently produces a marked db the filter over-includes) are the same mechanism.
- polyphony itself **never holds real data**.

Owner: PO Gama, at provisioning-confirm.

---

## 10. Verification discipline — the non-negotiable one

**A green test suite is not evidence that a deployed feature works.** Slice 1 shipped behind 125 passing tests *and* a completed adversarial review, and two defects still reached production, both found within minutes of a human signing in on a real phone with a real account: a post-OAuth hydration hang, and an agenda that rendered empty because it gated events on a stale `season.end_date` while the real September–December rehearsals hung off a season that had formally "ended".

Both lived where the test substrate cannot reach — a live redirect carrying a real token, and real data shapes no fixture imitates. Adversarial review shares the blind spot: it reasons over code, and the code was self-consistent.

**So:** a live pass with a real account against real data is the **gate**, not a formality after the real verification. Budget for it finding things. Never let a green suite shorten it. Corollary for this page's own claims — prefer "[LIVE] observed" over "[SRC] should follow" wherever both are available.

---

## Related

[Entu & mvox glossary](Reference-entu-glossary) · [Contact-subset visibility](Decision-in-collective-contact-subset-visibility) · [Collective marker db-filter](Decision-collective-marker-db-filter) · [polyphony — dev/test collective](Decision-polyphony-dev-test-collective) · [App-extension type governance](Decision-app-extension-type-governance) · [Slice 1 accepted — stack proven](Decision-slice-1-accepted-stack-proven)

(*PO:Gama*)
