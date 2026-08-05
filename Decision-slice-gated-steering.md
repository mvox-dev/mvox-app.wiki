# Slice-gated steering

- **Status:** Accepted · 2026-08-05
- **Deciders:** Mihkel · PO Gama · mvox-dev
- **Labels:** [accepted]

## Decision
The product is steered by **slices with a gate at each boundary**. The PO grooms one slice at a time; the team builds at its rhythm; **every slice ends deployed**, and Mihkel reviews the preview on his phone (mobile-first UX judgement on real software).

**Roles:** Mihkel steers the *what* (priorities, UX verdicts, scope); mvox-dev owns the *how* inside a slice; the PO owns grooming + the record. Boundary-stops only — no mid-slice interrupts.

**Slice 1 = walking skeleton:** the SPA shell through the real CF pipeline + OAuth + db-selection-from-token + one real screen reading a cloned test db — proving all four ratified stack/architecture decisions end-to-end before feature work stacks on them. Acceptance = a deployed preview Mihkel can open on his phone.

## Why
Puts Mihkel's UX attention on real, deployed software each slice; keeps scope small and reviewable; prevents feature work stacking on unproven foundations.

## Provenance
Mihkel, 2026-08-05 (planning round).
