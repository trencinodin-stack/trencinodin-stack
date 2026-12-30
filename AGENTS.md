# Agent Instructions for `trencinodin-stack`

## Scope & Verification Rules

- Treat `README.md` as the ecosystem map and treat claims as verified only where explicitly scoped.
- Keep `trencinodin-stack` canonical releases, proofs, and harnesses distinct from `EXTERNAL_CONTRIBUTIONS.md` (third-party PRs, issues, and reviews).
- Do not treat open PRs or open issues as merged or resolved unless explicitly verified in the source thread/commit.
- Do not infer formal proof standing (`Print Assumptions == ∅`) or refinement standing for repositories, tests, manifests, or external items that do not have scoped proof backing.

## Editing & Hygiene

- Keep links intact and use relative paths for files within this repository (`./README.md`, `./AGENTS.md`, `./llms.txt`, `./EXTERNAL_CONTRIBUTIONS.md`, `./SUBSTACK_INDEX.md`, `./TERMINOLOGY_CROSSWALK.md`, `./CITATION.cff`, `./CITATIONS.bib`, `./docs/METHODOLOGY_BOUNDARY_CHECKS.md`).
- Treat `SUBSTACK_INDEX.md` as personal commentary and a non-normative index; do not treat Substack essays as canonical specifications, pinned release claims, or proof standing.
- Treat `TERMINOLOGY_CROSSWALK.md` as a non-normative orientation and vocabulary translation aid; do not treat external analogues, symbol summaries, or crosswalk mappings as canonical definitions, formal proof standing, runtime guarantees, or claim equivalence.
- Record point-in-time statuses accurately when updating `EXTERNAL_CONTRIBUTIONS.md`.
- Keep `SUBSTACK_INDEX.md` synchronized with published essays and avoid stale counts in summary surfaces.
- Anchor canonical claims to `A-77-DELTA-SHIELD-LOCKED` and `ARC-ERR-2026-001`; do not promote internal working baselines (such as `v1.4.7-EXEC`—an out-of-scope internal draft label with no public release standing—or unverified captures) into canonical conformance claims.
- Precedence on conflict: pinned repository manifests win for technical claims; README.md is for topology orientation; SUBSTACK_INDEX.md and EXTERNAL_CONTRIBUTIONS.md remain point-in-time or non-normative.
- Enforce zero fenced code blocks in core and companion docs; prefer compact tables or ASCII pipe-delimited metadata.
- Keep internal scheduling yield `10 (FREEZE)` outside the lattice image `Im(Φ)` (`0, 12, 30, 32, 40`).
- Cross-check pinned tags against `README.md` (`arcstone-continuity-core@v1.3.1-exec`, `arcstone-spec-epistemic-01@v1.3.1-LOCKED`).
