# Entu & mvox glossary

- **Status:** Active reference · 2026-08-08 (slice-3/4 terms + three-gates rule folded in)
- **Built from:** the verified anchor `mvox_v4e_web docs/architecture/entu-rights-and-visibility-model.md` @`6a519b9`, plus facts confirmed live during slices 1–6
- **Maintainer:** PO Gama

**Provenance discipline — inherited from the anchor and binding here.** Every claim about Entu mechanics is either **[SRC]** (traceable to `entu-api` source `file:line` through the anchor), **[LIVE]** (empirically confirmed against the running system, with what was observed), or **[CONV]** (an mvox-app convention we chose — true because we decided it, not because Entu enforces it). Anything unmarked is not established. Repo docs are summaries, never authority — that rule exists because three confident, published, wrong conclusions in a row all began with a repo doc that read as authoritative.

---

## Entu core mechanics

**Property bucket** · [SRC] `aggregate.js:312-320`
One of three property objects — `private`, `domain`, `public` — materialized on every entity **at write time** by `aggregateEntity`. All values always populate `private`; `domain` and `public` receive selective copies. The buckets are **snapshots**, not read-time computations: a read returns whatever was last written into them. This one fact explains most surprises in this model.

**Bucket selection** · [SRC] `entity.js:569-612`, gate at `:573-586`
A read returns **exactly one** bucket, chosen by reader tier, first match wins: explicit person grant → `private` (everything); authenticated in this db → `domain`; otherwise `public`; otherwise **403 "No accessible properties"** (`routes/[db]/entity/[_id]/index.get.js:97-102`). There is no merging of buckets and no partial fallback.

**`access` array** · [SRC] `rights.js:76-97`
Built per entity by `getAccessArray`. It holds the entity's own `_sharing` value as a **literal string** (`:80-82`) alongside each granted person reference (`:84-94`). This is why `private` is structurally robust: a private entity carries the literal `'private'`, which matches neither the `'domain'` nor the `'public'` branch and is not a person id, so only an explicit grant reaches it. No string coincidence can promote it.

**`_sharing`** · [SRC] `aggregate.js:86`, `:94`, `:113-121`
The visibility marker, and it exists at **two** levels that both must permit exposure:
1. the **property definition's** `_sharing` — decides which bucket that property's value is copied into;
2. the **entity type's** `_sharing` — a **cap**: if the type is unshared nothing is exposed, and a type at `domain` demotes a property's `public` to `domain`.

Then a **second retention gate** (`aggregate.js:269-275`) deletes the `domain`/`public` objects wholesale unless the **entity's own** `_sharing` allows that tier. So exposure requires prop-def **and** entity to agree. Sharing is genuinely first-class and per-property — an older divergence doc claiming otherwise is superseded wholesale.

**`userStr`** · [SRC] `middleware/auth.js:46-48`
The reader's person id **within the database being read**, and the key that unlocks any non-public read. Set only when the JWT's `accounts` map contains an entry for that db. Absent (anonymous, or authenticated but foreign to this db) it stays `undefined` and the reader falls through to `public` or 403.

**`accounts` map** · [SRC] `routes/auth/index.get.js:132`, `:141-190`, map built `:254`
The per-database entries in a JWT. The `/auth` exchange enumerates every database on the platform and adds an entry for a db **only if a `person` entity inside that db's own collection matches the login's OAuth identity**. Real person existence, not configuration, is what populates it. [LIVE] Mihkel's real token carried five databases.

**Database boundary = read boundary** · [SRC] `middleware/auth.js:21`, `:31-33`, `:46-48`; GraphQL path independently `schema.js:87-124`
The target db comes from the **URL path**, not the token. Because the JWT secret is shared platform-wide (`auth.js:35-36`), a valid signature proves nothing about scope — the `accounts[db]` lookup is the whole boundary. A user authenticated against install X cannot read `domain` entities in install Y without a genuine person in Y. Note the honest corollary: **not** "one JWT = one collective" — one identity with real people in two dbs carries both and reads `domain` in both. That is not a bypass; each still required a real person.

**`_owner` / rights-type properties** · [SRC] `entity.js:21-29`, `:115-121`, `index.delete.js:140`
`_noaccess`, `_viewer`, `_expander`, `_editor`, `_owner`, `_sharing`, `_inheritrights`. Writing or deleting any of them requires the caller be in the entity's `_owner` list, or be a `systemUser` (service key), which bypasses the check. Consequence: an auto-provisioned person receives `_editor: self`, not `_owner`, so **a user cannot change their own person's `_sharing`** — that needs the service key. (Invite-provisioned persons land the same way by design: admin `_owner`, member `_editor` — slice 4.) Corollary from the cleanup round: entities Mihkel created through his own seat carry **his OAuth person** as `_owner`, so even the db-root service identity 403s on their rights writes — pre-check the ownership histogram before scoping a mutation; owner-acts-himself is the clean mechanism (mvox-app#45).

**`_inheritrights`** · [SRC] anchor §6
The parent→child rights cascade, and the **only** transitive-visibility mechanism in Entu. It is a structural relationship, not a rights reference.

**Dead reference** · [SRC] `entity.js:138`, `:141-153`; `rights.js:84-94`
A rights reference pointing at a non-person entity. The write path validates only that the referenced entity **exists** — any type — so the API will happily accept `_viewer: <org-entity-id>`. But the read gate matches `userStr` against `access`, and an org id matches no reader's person id, so the grant confers **nothing**. There is no group- or membership-expansion primitive: "everyone in org O can see this" cannot be expressed. Use `domain` sharing or per-person grants.

---

## mvox-app terms

**Collective** · [CONV]
One choir, and the unit the product is built around. **One Entu database = one collective = one visibility domain.** This is the design's load-bearing simplification: it makes `domain` sharing mean exactly "visible in-collective" with no org entity, no grants, and no cascade needed for basic member visibility.

**`mvox_collective` marker** · [CONV] + [LIVE]
An entity type seeded into a database to mark it as an mvox collective. At sign-in the app filters the token's `accounts` down to marker-carrying databases. [LIVE] confirmed in slice 1: a real five-database token filtered to exactly `polyphony`.

It is a **filter, not access control** — and keeping that straight matters. Reads remain gated by db membership and the property buckets exactly as before; removing the marker hides a collective from the picker but revokes nothing. Never reason about it as a permission.

**Runtime db-selection** · [CONV] + [LIVE]
One deployment serves all collectives; the database is resolved per user at runtime from the marker-filtered `accounts` — zero collectives → onboarding, one → auto-select, many → picker. There is no `PUBLIC_ENTU_DB`. Proven in slice 1.

**Contact subset** · [SRC] anchor §3 + [CONV]
The person-visibility model: on one `person` type, prop-defs `name`/`email`/`phone` are `_sharing:domain` while `idcode`/`birthdate`/`notes` are `_sharing:private`, with the person entity itself `domain`. An in-collective reader receives the first set and never the second. Source-deterministic, not a convention layered on top.

> **SUPERSEDED 2026-08-08 (slice 4 + the #44 narrowing).** The *mechanism* description stands, but the model no longer lives on `person`: the person is reduced to an **identity link carrying no name or email** (T3.5/#36), 18 person prop-defs were narrowed to `private` with the 132 persons re-aggregated (mvox-app#44), and member-visible facts live in the member-owned **profile entities** (see below) — visibility is now *placement* (which profile entity a value sits in), not per-field sharing on `person`. (*PO:Gama*)

**Profile entities** · [CONV] + [LIVE, #29 gate]
The slice-4 design of record: per member, up to **three** profile entities — `public` / `domain` / `private` — each member-owned, **lazy-created on first save**, through a sole create path whose type definition enforces `_inheritrights: false` (literal) + required explicit `_sharing` (#25; the §1b create-time-copy trap is thereby closed by construction). **Profiles are the sole name source.** Visibility = placement: a value moves tiers by create-before-delete, reads resolve narrower-wins. [LIVE] the #29 gate's admin seat saw exactly the domain child and never the private one, positive control present.

**Completion gate** · [CONV]
The #28 rule: a member without a readable name is redirected to the profile page and not shown as a member. Satisfied by a name at **domain OR public** tier — Mihkel's T5.5-walk ruling (#58) widened the original domain-only predicate (a public name is member-readable a fortiori).

**Invite ticket** · [SRC] anchor `docs/architecture/invite-flow.md` + [LIVE, #29]
Anonymous bearer JWT `{db, entityId}`: first-claim-wins, redeem-once, expiry enforced at redemption; minted from a fixed trigger constant (never the invitee's email, #34). [LIVE] lifetime 24h on the deploy vs 7d at the pinned source — deployed ≠ pinned. Narrative: [Invite flow](Reference-invite-flow).

**Parent-expander gate** · [LIVE, #29 check 1]
Who-may-invite, as enforced by Entu itself: creating a `person` under the database entity requires the caller in the parent's `_expander`/`_editor`/`_owner` list — a non-admin gets a 400. The register lives in Entu admin config, not app code.

**Three-gates rule** · [CONV, hard-won] — see [Runbook §1](Runbook-entu-visibility)
Member-readability of a field = prop-def tier ∧ type tier ∧ **instance** tier; narrowest wins (the `_sharing` mechanics above, named operationally). A visibility scope is complete only when it names all three — T6.2 executed flawlessly and changed nothing member-readable because the 586 instances' own `_sharing` stayed private (mvox-app#54/#57). Check the instance `tierHistogram` before any widen over existing data.

**Touch-save** · [CONV]
The re-aggregation trigger for existing data: re-writing an entity's current `_sharing` value forces `aggregateEntity` to rebuild its buckets under the current prop-def configuration. Converting the instance tier IS a `_sharing` write, so re-aggregation rides along free (T6.2b); a pure touch (same value) re-aggregates without changing tier (T6.2).

**polyphony** · [CONV]
The standing dev/test collective. Its data is **synthetic** and it never holds real data; real collectives are separate database clones, with polyphony as the template. Full statement: [polyphony — the dev/test collective](Decision-polyphony-dev-test-collective).

**Clone inheritance** · [CONV] — *watch item, not yet settled procedure*
A database cloned from polyphony **inherits the `mvox_collective` marker**. Today that is the feature — a new collective is born marked. The hazard is the mirror image: cloning polyphony to spin up a **non-collective** database silently produces a marked db that the filter over-includes. To be written into the db-clone provisioning runbook when that infrastructure is confirmed.

**Person-per-collective** · [CONV]
Each collective holds its own `person` entities; cross-install identity is Entu's concern and explicitly out of scope. Follows the mechanics rather than fighting them — `accounts` is populated by real person existence per db.

**Import is last** · [CONV]
Real data enters at the very end. This is why the §3 operational caveat never binds us: changing `_sharing` on an already-populated prop-def would require re-aggregating existing instances, since buckets are write-time snapshots — but with no instances yet, sharing is simply set correctly at type-creation.

---

## Domain vocabulary (choral)

**EFK** — Eesti Filharmoonia Kammerkoor; the source of the real data slice 1 read. **Season** (`hooaeg`) — a period owning rehearsals; note [LIVE] that `season.end_date` is **not** a reliable bound on the dates of its events, a real-data fact that broke the first agenda. **Rehearsal** — a dated event under a season; the agenda's unit. **Kammerkoor Crede** — the pilot collective this product is built for.

---

## Related

[Contact-subset visibility](Decision-in-collective-contact-subset-visibility) · [Collective marker db-filter](Decision-collective-marker-db-filter) · [App-extension type governance](Decision-app-extension-type-governance) · [Stack & deployment](Decision-stack-and-deployment-architecture) · [Slice 1 accepted — stack proven](Decision-slice-1-accepted-stack-proven) · operational procedures in [Runbook — Entu visibility](Runbook-entu-visibility)

(*PO:Gama*)
