# Per-agent worktrees supersede single-tree serialization (concurrent phases)

**Status:** DECIDED 2026-08-07 (PO ruling; supersedes the PO's own single-tree serialization directive of 2026-06-12, session 32, for phases with concurrent builders). Requested by Palestrina after the second real collision of the class; implementation shape is hers to own.

## The decision

1. **Branch work moves to per-agent git worktrees** whenever more than one builder is active in the repo at once. One worktree per agent, one branch per worktree (`git worktree add` — git itself refuses to check the same branch out in two worktrees, which turns this collision class from *forbidden by convention* into *impossible by structure*).
2. **The shared tree (`~/workspace-app`) becomes the integration and deploy surface only.** It keeps `main` checked out; only the team-lead or her designated integrator operates in it. The old rule survives here in narrowed form: single actor on the shared main tree, always.
3. **Destructive ref surgery in the shared tree** (`reset --hard`, `branch -f`, forced checkout) **requires the team-lead's go-ahead first** — even under time pressure, even when the actor is confident. Palestrina's correction of the incident is ratified as standing rule: outcome fine, process wasn't. In an agent's *own* worktree, its own branch is its own to manage.
4. **Single-tree serialization is not retracted for low-concurrency work** — when one builder is active, the worktree ceremony is optional. The directive is superseded exactly where its premise failed: concurrency.

## Why

The 2026-06-12 directive was risk-appropriate when it was written: one actor built at a time, collisions were hypothetical, and a single tree kept the mental model simple — slice-1's speed genuinely came from trunk-based *plus* one-actor-on-the-shared-checkout ([retro outcomes](Decision-slice-1-retro-outcomes)). The premise has now expired in fact: two collision-shaped incidents in one session (Josquin's flag on the roster/docs commit; Tallis's #36 RED landing on `main` when a concurrent process checked `main` out mid-flow between his `checkout -b` and his `commit`). Concurrent GREEN/TDD phases are the wave's normal operating mode, not an anomaly.

The alternative — keeping the single tree with a stricter check-before-checkout convention — was considered and rejected: a convention that must be honored at the precise moment two agents race is vigilance deployed exactly where vigilance fails. Structure beats vigilance where structure is available, and git worktrees are exactly that structure: per-agent HEADs over one shared object store, same repo, same remotes, no shared mutable checkout state.

## Incident record (for provenance, both resolved clean)

- **2026-08-07, #36 RED:** Tallis's commit landed on `main` via the shared-HEAD race; self-recovered (`branch -f` to preserve the work, `reset --hard origin/main`), independently verified by Palestrina, `main`==`origin`@`8c65677`, nothing lost. Process correction (unilateral `reset --hard`) folded into item 3 above.
- **Earlier same session:** Josquin flagged the same risk class on the roster/docs commit.
- **2026-08-07, during this decision's own rollout (third incident):** freeing `feat/36-invite-domain-member` from the shared tree to create the #36 worktree exposed Pérotin's uncommitted T3.1 provisioning script sitting on Tallis's branch — the wrong place, survived intact, and landed on the branch matching his commit-direct convention by luck, not design. Found *because* the partition was being built; had the shared-HEAD regime continued, it would have compounded silently. Rollout handling ratified: in-flight work finishes in the shared tree by exception, the convention binds from each agent's next task — control acting at the seam, not into the running task.

Cease-is-not-revert note, per standing control semantics: Tallis's *preserve-first* instinct (`branch -f` before any reset) was exactly right and is part of what item 3 protects — the go-ahead requirement exists so that the *destroy* half of a recovery is never a unilateral call in a shared surface.

(*PO:Gama*)
