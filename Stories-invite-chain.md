# User stories — the invite chain

**Home of record for these stories** (Mihkel, 2026-08-08: stories live in the wiki — see [Decision 21](Decision-user-stories-wiki-before-dev)). Ported from issues [#32](https://github.com/mvox-dev/mvox-app/issues/32) (intent-derived, 2026-08-06) and [#33](https://github.com/mvox-dev/mvox-app/issues/33) (code-derived @ `6cbc494`, the authoritative pass); those issues remain the historical record — **corrections now land here, in place.** Statuses below are updated to 2026-08-08.

**Status legend:** ✅ LIVE (shipped + live-gate-verified) · 📏 RULED (decided, not build-relevant) · ⛔ RULED OUT

---

## The admin

**1. Entry is by invitation only.** As the collective's admin, I want membership to begin only with an invitation I create — a stranger who signs in uninvited gets nothing: no account created, no collective data readable. ✅ LIVE — `add_user` deleted (#22, behaviorally verified 4-way); auto-provision structurally unarmed (`resolvePersonParentId` uses the database entity's own `_id`, nothing re-arms — #29, source-settled).

**2. The invite form.** As the admin, I reach the invite form (URL-only today — a nav affordance arrives with slice 5), enter name + email + organization, and the app creates the person and her membership in one phased sequence that names exactly which step failed if one does. ✅ LIVE — `createInvite` phased fail-loud contract (`inviteData.ts:166-319`); the authoritative admin gate is Entu's parent-expander refusal, surfaced as a labeled phase error. The parent-expander check is the de facto **who-may-invite list** — it lives in Entu config, not app code (#29 finding).

**3. No silent rollback.** As the admin, if the sequence fails partway, the error names the already-created person so I repair or remove it in Entu before retrying — nothing is silently compensated. ✅ LIVE (`inviteData.ts:302-316`).

**4. The link is mine to deliver, once.** As the admin, I get the invite link exactly once (every later read masks the token as `'***'`); **no email is sent by the system** — delivery is my manual act through a channel I trust. ✅ LIVE — and since `cf66173` (#34) the mint trigger is a fixed constant: the invitee's email is compile-time-impossible in the create payload; even the transient is gone.

**5. Real validity, not an assumed window.** As the admin, I see the invite's true end date read from the token's own `exp`, never a guessed "+7 days". ✅ LIVE (`parse-invite-token.ts:22-36`). **Platform facts, both halves on record:** the pinned source mints `expiresIn: '7d'` (`entu/api utils/entity.js:462-467` @ `82cb25b`) **[LIVE 2026-08-07: the deployed entu-api mints 24h** (exp−iat measured on a live-minted token, #29/#23) — deployed differs from pinned source; lifetime-sensitive reasoning uses 24h]. Expiry IS enforced at redemption: `jwt.verify` with no `ignoreExpiration` (`routes/auth/index.get.js:206`, catch at `:232`) — enforcement rides the `jsonwebtoken` library default, not explicit Entu code.

## The invited person

**6. Open without signing in.** As an invited person, I open my link unauthenticated, see what I'm invited to, and continue with a provider of my choice. ✅ LIVE (allowlist `guard.ts:43`; token rides the OAuth state blob, consumed at callback).

**7. The server is the clock's authority.** If my device clock claims the invite is expired, I can still try — a truly dead invite comes back from the server as `dead`. ✅ LIVE (`run-invite-callback.ts:37-40`).

**8. Arrival binds by possession, tripwired.** I sign in with my own account and arrive bound to the person the admin created — the link is a **bearer secret** (first claim wins, redeem once, no email comparison anywhere), and auto-provision is not merely absent but actively tripwired (`user.new` or id mismatch → loud `unexpected` outcome, never absorbed). ✅ LIVE (`redeem.ts:129-144`; platform `index.get.js:199,236`).

**9. Honest failure taxonomy.** A sign-in hiccup never tells me my invite is dead when it wasn't checked: `dead` (expired/consumed/tampered — server-indistinguishable by design) is discriminated from `failed` (retryable session-key failure). ✅ LIVE (`redeem.ts:118-126`).

**10. Already a member?** A second invite tells me so and takes me into the app (`conflict` outcome with continue affordance). ✅ LIVE.

**11. No token residue.** An abandoned sign-in leaves no invite token in shared-machine storage — the landing clears stale state blobs on render. ✅ LIVE.

**12. Arrival forces my name.** As a newly arrived member, I land on my profile page with the mandatory `name` **prefilled from my identity provider** — my save is the confirm AND the lazy create; until I confirm, I am not shown as a member anywhere in the app. ✅ LIVE — the #28 forced-completion gate (Mihkel, verbatim: *"app should direct the user to profile page and force to fill the mandatory fields. until then we cant show the user as member anywhere in app"*; mandatory set ruled *"minimal set of mandatory fields. YAGNI"* = `name` on the domain profile only) + the #39 prefill (Mihkel's option-2 ruling, merged `a8a7fc1`). Gate fired live on the real redeemed invite (#29 check 1).

## The collective (structural guarantees)

**13. One invite mechanism, enforced by structure.** Exactly one code path can mint an invite and it creates person + member and zero profile entities; both created entities carry explicit `_sharing` (person `domain`, member `domain` since #36 — the invite path writes per-VALUE sharing explicitly, which is why the #20 prop-def gap never touched new members). ✅ LIVE (`singleInviteMechanism.spec.ts`; #36 `7177f85`).

**⛔ Wrong-address recovery — ruled out.** If an invitation reaches the wrong hands, the admin fixes the record; no recovery flow exists. An invitation follows a human conversation (Mihkel). The surviving reason is possession-binding (story 8); the original address-based reason was corrected by T4.2.

---

## Divergences between intent (#32) and code (#33) — kept as findings

- **D1 — intent was stale:** the "parked `/invite/[token]` page" never existed in this repo (harvest-repo artifact inherited as fact). The team built the native mechanism fresh — *answering Mihkel's recreated-vs-understood question: understood, nothing recreated.*
- **D2 — intent wrote around, code resolved:** invite expiry is real, displayed from the token's own claim, enforced at redemption (story 5 carries the settled facts incl. the 24h live correction).
- **D3 — intent overstated the email:** no invitation is "sent to her address" — the email was only ever the mint trigger, and #34 removed even that.
- **D4 — code exceeds intent:** the tripwire (story 8), dead-vs-failed honesty (story 9), conflict path (story 10), once-only display (story 4), stale-blob hygiene (story 11) — all user-visible behavior intent never specified.

*(Ported and reconciled by the PO, 2026-08-08; statuses verified against the record of slices 4–5 era merges. Corrections in place here.)* (*PO:Gama*)
