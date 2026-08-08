# Runbook — Entu visibility, rights, and db-selection

- **Status:** Active · 2026-08-06
- **Built from:** the verified anchor `mvox_v4e_web docs/architecture/entu-rights-and-visibility-model.md` @`6a519b9`; slice-1 live behaviour
- **Companion:** [Entu & mvox glossary](Reference-entu-glossary) — terms and mechanics. This page is the *doing* half.

**How to use this.** Each entry states the goal or symptom, the mechanism that governs it, and the check to run. Mechanism claims carry the anchor's `file:line` provenance so you can verify rather than trust. **Do not extend this page from a repo doc** — extend it from `entu-api` source or from something observed live, and say which.

---

## 0. Where a `person` comes from — the invite path

*Rewritten 2026-08-08, the rewrite the previous revision's QUALIFIED note promised at T4.9's live gate (mvox-app#29, closed 2026-08-07). The pre-slice-4 text — written when NO create path existed and auto-provision was the open question — is in this page's git history.*

**Read this before assuming a signed-in user has a record.** Person creation is **invite-only**, by design in the app and by disarmament in the data:

- **Auto-provision is off by construction** · [SRC] `mvox-app src/routes/auth/[provider]/build-oauth-init-url.ts:16`, `src/lib/auth/exchange.ts:29` — the app passes no `?db=` at OAuth init (*"DB-AGNOSTIC / DB-LESS BY DESIGN (T3)"*), and Entu auto-creates a person only on a `db=`-scoped sign-in (`entu-api routes/auth/index.get.js:224`, `:289`). Not a missing flag: a considered T3 decision (one deployment, runtime db-selection from the token).
- **…and disarmed at the data.** Entu's auto-create additionally requires the database entity to carry `add_user` — read behind a bare **`$exists`** check, value never validated (`index.get.js:236, 295-303`, Finn's source read on #29): **ANY `add_user` value re-arms public auto-provision; there is no safe shape.** polyphony's sole value is **deleted** (mvox-app#22) and nothing in the invite flow reads it — the person-parent is derived from the database entity's own `_id` instead (the `resolvePersonParentId` fix, live-confirmed at the #29 gate). The guard is that no value exists; keep it that way.

**The one create path is the invite chain** — full narrative in [Invite flow](Reference-invite-flow), authority in the repo anchor `docs/architecture/invite-flow.md`. What the rest of this page depends on:

1. **An admin mints the slot deliberately** — creates the `person` + `member` rows and generates the invite (fixed trigger constant, never the invitee's email — #34, compile-time-enforced). **Who may invite is Entu's admin config, not app code:** person-create under the db entity requires the caller in the parent's `_expander`/`_editor`/`_owner` — [LIVE, #29 check 1] a non-admin gets a 400 there. The parent-expander list is the de facto who-may-invite register.
2. **The ticket is an anonymous bearer JWT** `{db, entityId}` — first-claim-wins, redeem-once, expiry enforced at redemption. [LIVE] lifetime **24h** on the deploy (source at the pinned commit says 7d — deployed ≠ pinned; recorded on #23/#29).
3. **The person is an identity link, nothing more** — `_sharing: domain`, admin-owned, the member holds `_editor`; it carries **no name or email** (T3.5/#36 dropped the fields). Names live exclusively in the member-owned **profile entities** (public/domain/private, lazy-created on first save, create path type-enforcing `_inheritrights: false` + explicit `_sharing` — #25): **profiles are the sole name source.** The completion gate (#28) redirects a member without a readable name to the profile page — satisfied by a name at **domain OR public** tier (Mihkel ruling, #58).

**Consequences:**
- A fresh identity signing in **without an invite** still gets no `person` — "no collectives yet" is accurate, not the bug it resembles.
- The pre-rewrite text called the create path "the onboarding slice's opening question" — **answered**: the dedicated create path (its option 2) was chosen and shipped as the slice-3/4 invite chain; option 1 (passing `db=`) stays rejected with T3's reasoning intact.
- **Test fixtures:** a second test account is stood up **via the invite path** — which now means the fixture exercises the real product mechanism end-to-end, rather than being a side-door construction that tells you nothing about a real member's record.

---

## 1. Make a field visible to members but not outsiders

**Goal:** in-collective readers see `phone`; nobody else does.

**Mechanism:** exposure requires *both* levels to permit it — the **property definition's** `_sharing` decides the bucket (`aggregate.js:113-121`, `:148-154`), and the **entity's own** `_sharing` must allow that tier or the whole bucket is deleted (`aggregate.js:269-275`). The entity **type's** `_sharing` acts as a cap on top (`aggregate.js:94`).

**Do:** set the prop-def `phone` to `_sharing: domain`; leave `idcode`, `birthdate`, `notes` at `private` (or unset — unset exposes nothing); ensure the `person` entity itself is `domain`.

**Check:** read the entity as an in-collective user (expect `phone`, no `idcode`) and as an authenticated user from another database (expect 403 or public-only). Both directions matter — a one-sided check cannot distinguish "correctly hidden" from "broken read".

**Trap:** buckets are **write-time snapshots**. Changing a prop-def's `_sharing` does **not** retroactively update entities already written; they keep the buckets they were stored with until re-aggregated. Under [import is last](Decision-import-is-last) this never bites — set sharing at type-creation while no instances exist. If real data ever precedes a sharing change, re-aggregation becomes a required migration step, not an optional one.

> **QUALIFIED 2026-08-08 — the "never bites" condition fired; the library round is the worked example.** The library domain's 586 instances predated any sharing ruling (v4E-era data), so the widen ran as exactly the migration the paragraph predicts — and its first pass (T6.2, mvox-app#56) was still insufficient, because the scope named the prop-defs and triggered re-aggregation but left every instance's **own** `_sharing` private. **The rule that came out of it (mvox-app#54, T6.2b/#57): a visibility scope is complete only when it names all THREE gates — prop-def tier ∧ type tier ∧ instance tier; the narrowest wins.** Before executing any widen over existing data, read the instance `tierHistogram` from the dry-run ledger: a histogram of `{private: N}` means the prop-def work changes nothing a member can read. End-state proof is a real non-omniscient reader seeing the ruled fields ([LIVE] 2026-08-08, Mihkel's member seat). (*PO:Gama*)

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
