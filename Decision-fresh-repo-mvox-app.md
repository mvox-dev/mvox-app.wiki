# Fresh repo: mvox-app

- **Status:** Accepted · 2026-08-05
- **Deciders:** Mihkel · PO Gama
- **Labels:** [accepted]

## Decision
New-era code lives in a **fresh repo, `mvox-dev/mvox-app`**. The old `mvox-dev/mvox_v4e_web` stays live as the **harvest source** and the superseded-era board; it is archived only **after harvest completes**.

## Why
A clean repo avoids a mixed issue-tracker across two very different eras (the heaviest cost of reusing the old repo). The old repo stays readable for harvesting and history.

## Consequences
- New-era work (board, wiki, code) targets mvox-app.
- The old board (#93–#96) is paused/superseded, not deleted.

## Provenance
Mihkel created the repo; PO verified (public, `main` default). 2026-08-05.
