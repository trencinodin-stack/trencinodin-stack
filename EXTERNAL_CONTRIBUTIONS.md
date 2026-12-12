# External Contributions, Reviews & Bug Reports

*Scope Note:* This file records pull requests, bug reports, technical reviews, and correspondence by `@trencinodin-stack` on **external** repositories outside the `trencinodin-stack` canonical release manifest (`A-77-DELTA-SHIELD-LOCKED`).

- **No Canonical Inheritance:** External activity does not confer Arcstone proof standing (`Print Assumptions == ∅`), refinement-harness standing (`Rust_Impl ⊑ Coq_Spec`), or canonical conformance status under `arcstone-spec-epistemic-01` or `ARC-ERR-2026-001`.
- **Point-in-Time Status:** Item statuses reflect what was visible in captured threads/screenshots and should be verified directly against each upstream repository for later changes.

---

## Merged Pull Requests

| Upstream Target | Item | Status (at capture) | Scoped Summary |
| ----- | ----- | ----- | ----- |
| `mbrcic/ai-safety-formalization-atlas` | [PR #90](https://github.com/mbrcic/ai-safety-formalization-atlas/pull/90) | Merged (`013976a` into `main`) | Added CT-13 supervised No-Free-Lunch example in `AISafetyAtlas/Examples/FirstContribution.lean` (closes `#28`); revised (`f0c3569`) after maintainer review to use a non-empty off-training set (`{0, 1}` over `Fin 3`) and compare data-dependent vs. constant learners via `no_free_lunch_supervised`. |
| `jdhart81/intelligence-bound-lean` | [PR #10](https://github.com/jdhart81/intelligence-bound-lean/pull/10) | Merged (`5c200a8` into `main`) | Extended axiom audit (including `check_axioms.py`) to all 22 theorems and lemmas (closes `#4`); scoped `README.md` diff (`9677788`) to `"all 22 theorems and lemmas"` after maintainer review. |
| `jdhart81/intelligence-bound-lean` | [PR #11](https://github.com/jdhart81/intelligence-bound-lean/pull/11) | Merged | Ran `#lint` in CI and resolved its 9 findings without changing theorem statements. |

---

## Open Pull Requests

| Upstream Target | Item | Status (at capture) | Scoped Summary |
| ----- | ----- | ----- | ----- |
| `jdhart81/intelligence-bound-lean` | [PR #12](https://github.com/jdhart81/intelligence-bound-lean/pull/12) | Open (rebased; checks passing) | Non-vacuity witness for `intelligence_bound` and `data_wall` (`test/NonVacuity.lean`, closes `#5`); rebased `fix/issue-5-non-vacuity` onto `main`, resolved `.github/workflows/lean.yml` conflict to keep lint and non-vacuity steps, and updated CI to run `lake env lean -DwarningAsError=true test/NonVacuity.lean` with passing checks and no conflicts. |
| `leanprover-community/mathlib4` | [PR #46728](https://github.com/leanprover-community/mathlib4/pull/46728) | Open | `chore(Tactic): mark by_cases! as tactic_alt of by_cases` (`@[tactic_alt «tacticBy_cases_:_»]`) and `docsOnAlt` docstring adjustment. |
| `mccorvie/riemann-masullo` | [PR #7779](https://github.com/mccorvie/riemann-masullo/pull/7779) | Open | Updates `pr_check.yml` and `scripts/ci/{verdict,base_state,auto_merge}.py` (with unit tests in `test_verdict_base_build.py` and `test_auto_merge.py`) for build/timeout limits and saved `main` build checks (closes `#7324`). |

---

## Technical Reviews, Bug Reports & Correspondence

| Upstream Target | Item | Status (at capture) | Scoped Summary |
| ----- | ----- | ----- | ----- |
| `MettaMazza/SFT-v4-LEAN-VERIFIED` | [Issue #1](https://github.com/MettaMazza/SFT-v4-LEAN-VERIFIED/issues/1) | External Review & Credit | Independent verification-boundary review with three recommendations addressed in upstream commit `71ef3df` (Grand Lock held-value check, duplicate JSON key last-key-wins rendering, and Lean declaration/axiom discovery); external credit noted by author. |
| `jdhart81/intelligence-bound-lean` | [Issue #13](https://github.com/jdhart81/intelligence-bound-lean/issues/13) | Open (`Backlog`) | Maintainer outreach thread (`Thanks for forking intelligence-bound-lean`); replied noting `#11` and `#12`, appreciating `SatisfiesLandauerLimit` as an explicit hypothesis in `IntelligenceBound/Basic.lean`, and noting `h_data_limited` on `data_wall` is not needed to discharge `ρ_max * B` once `intelligence_bound` and `ρ_max` are in hand. |
| `buberlo/veriscs` | [Issue #4](https://github.com/buberlo/veriscs/issues/4) | Open Issue | Specification and boundary audit of `Model.lean`, `CLI.lean`, and `TRUST.md` against classical SCS, alphabet/length/Unicode edge cases, and runtime exit code `2`; includes proposed `TRUST.md` text. |
| `wcook04/plectis-erdos` | [Issue #106](https://github.com/wcook04/plectis-erdos/issues/106) | Open Issue | Windows PowerShell `ModuleNotFoundError: No module named 'fcntl'` in `validation_singleflight.py` when running `python scripts\verify_claims.py --claim finite_prime_weighted_support` on commit `a501de956765730ba4e6c9ad284e6d65855d533a`. |
| `lilalittle/asymmetric-tensor` | [Issue #25](https://github.com/lilalittle/asymmetric-tensor/issues/25) | Verification / Correspondence Note (issue state not shown in capture) | Verified `AsymmetricTensor/Applications/Optics.lean` (lines 257–300) `Real.log` vs. `log10` / `magnitude_anomaly_log10_pos` correspondence and doc/README alignment on `main` (alongside `#81`). |
