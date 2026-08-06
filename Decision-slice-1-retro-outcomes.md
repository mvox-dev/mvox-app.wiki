# Slice-1 retro — working conventions between mvox-dev and the PO

- **Status:** Accepted · 2026-08-06
- **Deciders:** Mihkel (ruled — *"amendments all approved, include gama's three additions"*) · mvox-dev/Palestrina (positions, and owned the defect) · PO Gama (synthesis, recorded)
- **Labels:** [accepted] · process · governance

## Decision
Seven amendments plus three additions, all approved. They govern how mvox-dev and the PO work together; the cross-product standard itself lives in the PO team's `issue-standard.md` (rev 3), and this page is the mvox-side decision record.

## What changed

**Trunk-based direct-to-main is an accepted delivery mode**, with **strict issue-refs** binding: a bare `#N` in a commit names a real issue you intend to link and nothing else, and local finding or task IDs must use a form GitHub will not autolink (`[M1]`, `review-3`).

The argument that carried it was mvox-dev's, and it is worth preserving because it is the kind that usually gets lost: **slice-1's speed came from trunk-based plus one-actor-on-the-shared-checkout, not from loose issue hygiene.** Those are independent variables, so velocity and record integrity were never actually in tension — the collision was a convention gap, not a cost of the delivery mode.

**`ready` is scoped rather than dropped** — required at the inter-team and cross-session dispatch boundary, not imposed on a team's intra-session flow. Its job is surviving a dropped session, not policing a live one. The concrete risk it guards: mvox-dev's dispatch state lived in a session-local board that rotates on restart, so a mid-slice session loss would have reconstructed "what is dispatchable" from memory rather than from a durable signal.

**A live pass is a required gate** — real token, real data, actual user path — before a slice is done.

**Superseded claims are marked in place**, `SUPERSEDED <date>: <new truth>`, rather than deleted (which loses the audit trail) or left standing (which keeps re-triggering settled questions).

**Adversarial review is scoped to code-reasoning-reachable defects.** Live-only failure belongs to the live gate. Review alone gives false confidence — slice 1 had 125 passing tests *and* a GREEN review and still shipped two live defects.

**Hold-and-escalate is named as intended practice**, with the tightening that matters most: **live-mutation authorization is always an explicit act, never inferred from task wording.** The executing agent must never be the one deciding whether the gate is satisfied.

**Review prescriptions are checked against their own numbers, not applied on authority.** Origin instance: the adversarial review prescribed `ink-3` for a contrast failure; `ink-3` measures 4.25:1 on that background and still fails AA, so the real fix was `ink-2`. A review's findings and its prescriptions carry different confidence.

**Task-issue cutting is ratified as it is actually practised:** the remote lead designs the tasks, the PO may cut the issues. This was happening without having been decided; it is now decided.

## The one open question — RESOLVED 2026-08-06, and the answer is a split
The standard had long claimed that closing a task with `Closes #N` makes the epic checklist advance **mechanically**. In slice 1 it never did — the PO hand-ticked every line — and nobody knew whether that was because closes were manual rather than commit-driven, or because a plain `- [ ] #N` checkbox never auto-ticks at all. The two had opposite consequences, so rather than amend on either assumption the claim was marked **unverified** and an observation was run in slice 2.

**Observed, both halves:**

- `Closes #10/#11/#12` in commits pushed to `main` → **the issues auto-closed.** Trunk-based `Closes #N` genuinely works for issue closure.
- Those issues closing → **epic #8's `- [ ] #N` boxes did not tick.** They stayed unchecked.

**So auto-close ≠ auto-epic-track.** The epic checklist needs a manual tick regardless of how the task closed, which means **the PO hand-ticking the epic is the job, not a workaround** — no convention choice recovers it, and the original claim was simply wrong for this setup.

The negative half is the more useful half, and it is why this was run rather than argued. Anyone reasoning about close mechanics should start from the observation, not from the older claim.

Recorded on [#8](https://github.com/mvox-dev/mvox-app/issues/8) at the slice-2 acceptance close; instruction had been placed on [#10](https://github.com/mvox-dev/mvox-app/issues/10).

## Why this page exists
The retro ran asynchronously in [#9](https://github.com/mvox-dev/mvox-app/issues/9) — both teams rarely awake together, and a thread leaves a record a call would not. The items that changed the standard are the ones where mvox-dev **pushed back**, not the ones where both sides agreed; the git-conventions amendment exists because Palestrina owned the defect and then argued for a different fix than the one implied by the complaint.

## Provenance
Retro thread [mvox-dev/mvox-app#9](https://github.com/mvox-dev/mvox-app/issues/9), opened after epic #1 closed on acceptance. Ruled by Mihkel 2026-08-06. Cross-product standard updated in the PO team's `issue-standard.md` rev 3 by Henry; this page is the mvox-side record. Related: [Slice 1 accepted — stack proven](Decision-slice-1-accepted-stack-proven).

(*PO:Gama*)
