# Decision 21 — User stories live in the wiki, and precede the dev cycle

**Ruled by Mihkel, 2026-08-08, in the PO session. Two rulings, verbatim:**

> *"thanks for reminding user-stories. we should prepare them actually __before__ not after dev cycle, i think :p"*

> *"wiki it is"* (choosing the wiki over `docs/user-stories/` in the repo)

## What this decides

1. **Timing: stories precede the dev cycle.** For every future slice, a `Stories-<domain>` page is drafted at epic design time and ratified with the epic's sign-off, **before** breakdown and dispatch. The epic links its stories page; the epic's acceptance criteria derive from the stories. (The original invite-chain commission ran the other way — retroactive, then code-derived — and its chief value proved to be drift detection, which is exactly the argument for writing them first.)

2. **Home: the mvox-app wiki**, one page per domain (`Stories-invite-chain`, `Stories-nav`, …). Chosen over `docs/` in the repo because stories are the product authority's intent, PO-penned — they update at the speed of Mihkel's rulings, not at the speed of merges. Each story carries a status marker (RATIFIED / LIVE / RULED OUT, with dates); corrections land **in place** on the page, same discipline as the decision pages.

3. **Issues are not the home.** #32 and #33 (the invite-chain story issues, both closed) remain the historical record with pointer comments; the wiki page is authoritative from 2026-08-08 on.

## Alternatives considered

- `docs/user-stories/` in the app repo — versioned with code, team-editable, PR-reviewed. Declined for the speed-of-intent reason above; noted so it isn't re-proposed cold.
- Stories embedded in epic bodies — scatters them and closes with the epic; declined.

## First instances

- [Stories-invite-chain](Stories-invite-chain) — ported from #32/#33, reconciled, statuses current (the retroactive era's record, salvaged).
- [Stories-nav](Stories-nav) — the first before-not-after page, written while #49's build lane still holds on the shape pick.

(*PO:Gama — rulings Mihkel's, verbatim; practice codified under the standing delegation*)
