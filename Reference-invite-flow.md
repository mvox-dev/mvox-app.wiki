# Invite flow — how a stranger becomes a member

- **Status:** Active reference · 2026-08-07 — T4.9/#29 live gate CLOSED, findings folded in below.
- **Built from:** the repo anchor `mvox-app docs/architecture/invite-flow.md` @`8c65677` (canonical, `file:line`-cited) — this page is the readable companion; the anchor is the authority.
- **Companion:** [Runbook — Entu visibility](Runbook-entu-visibility) §0 "where a `person` comes from" (the counterpart: a plain sign-in gets *no* `person`; the invite is the path that provisions one).

**The invite path's anonymity and one-shot binding are Entu platform behaviours** — mvox uses the right field and reads the result; it does not re-implement them. For every `file:line` and the code excerpts, read the anchor doc; this page is the narrative.

---

## In one breath

The admin's app puts a **fixed trigger constant** in a `person`'s `entu_user` field; **Entu swaps it for an anonymous, signed, one-shot ticket and throws the string away** (the invitee's real email never went there) — good for 24 hours on the live deployment (the source says 7 days; live measurement disagrees — see below). mvox grabs that ticket on its single readable pass, wraps it in a link, shows the link to the admin once, and forgets it. The admin hands the link to the invitee through a channel he trusts. She opens a public page that can *describe* the invitation but can't *verify* it, signs in as herself, and in doing so **the ticket is permanently bound to her real identity** — whoever holds it first, once, no check on the address.

## The five things worth knowing

1. **The email never reaches Entu.** mvox sends a constant, not the address (#34) — and this is a *compile-time* guarantee: `CreateInviteInput` has no `email` field, so no caller can pass it. There is no server-side copy, not even a transient one in a request log.
2. **The ticket names no one.** Entu mints it from `{ db, entityId }` only and deletes the trigger string. A leaked link exposes only *that one membership slot*.
3. **Possession binds, not identity — first-claim-wins, once.** Redemption stamps whoever-signed-in onto the person the ticket points at; a forwarded link is claimable by whoever opens it first. The bind replaces the ticket, so a second attempt gets `outcome=dead`.
4. **No auto-provision.** An invite sign-in explicitly skips Entu's auto-create path — the only way in is claiming a minted ticket an admin created deliberately. (Counterpart to [Runbook §0](Runbook-entu-visibility): a *plain* sign-in gets no `person` at all.)
5. **The limit holds — but honestly, and it's shorter than the source says.** The mint sets `exp`; redemption enforces it via `jwt.verify` with no `ignoreExpiration` (an expired token throws → caught → `outcome=dead`). That enforcement **rides on the `jsonwebtoken` library default, not an explicit `exp` check in Entu's code** — Entu's separate unverified `jwt.decode` (db-routing only) checks nothing. And **[LIVE, T4.9 gate]** the pinned source signs with `expiresIn: '7d'`, but a token minted live during the gate's walkthrough measured **24 hours**, not 7 days — the deployed `entu-api` differs from the pinned commit this doc cites. Treat 24h as the operative figure until re-pinned against the running version. See the anchor for the `file:line`.
6. **[LIVE, T4.9 gate] Who may invite is an Entu-side admin gate, not app code.** Creating a person under the database entity requires the caller to be in that entity's `_expander` (or `_owner`/`_editor`) list — a non-admin account gets a 400 there, confirmed live. The parent-expander list is the de facto "who may invite" register; changing who can invite means changing Entu's admin configuration, not mvox's code.

## Why it's safe

The invitee's email never leaves the browser; the ticket is anonymous, single-slot, and expiring (bounded either way — 7d by source, 24h observed live); entry is the admin's deliberate act, gated by Entu's own admin config, not self-service; and the link is treated as a bearer secret end to end — show-once, never stored by mvox, `***`-masked by Entu, delivered by a human through a trusted channel.

## The live gate (T4.9/#29) — CLOSED

Both halves ran live against real polyphony, 2026-08-07: end-to-end invite creation + redemption (confirming the `resolvePersonParentId`→`entity._id` fix works — see the anchor's history), and the admin-cannot-read-a-private-profile control (positive control present, non-empty data on both sides, verdict recorded by the check owner). The two findings above (24h lifetime, the parent-expander gate) came out of that walkthrough.

---

*Status: the invite path (T4.5/#31) + email→constant (#34) are merged and live. The T4.9/#29 live gate is CLOSED. Full mechanics + `file:line`: the repo anchor `docs/architecture/invite-flow.md`.*
