# External Contributions, Reviews & Bug Reports

*Scope Note:* This file records pull requests, bug reports, technical reviews, and correspondence by `@trencinodin-stack` on **external** repositories outside the `trencinodin-stack` canonical release manifest (`A-77-DELTA-SHIELD-LOCKED`).

- **Methodological Basis (Non-Normative):** External boundary checks record point-in-time structural mappings of specification, proof, and code seams (`I ⊑ S` vs. `S ≈ R`) without claiming normative authority or canonical standing. See [docs/METHODOLOGY_BOUNDARY_CHECKS.md](docs/METHODOLOGY_BOUNDARY_CHECKS.md) and [TERMINOLOGY_CROSSWALK.md](TERMINOLOGY_CROSSWALK.md) for full methodological context, non-normative analogues, and AI guardrails.

- **No Canonical Inheritance:** External activity does not confer Arcstone proof standing (`Print Assumptions == ∅`), refinement-harness standing (`Rust_Impl ⊑ Coq_Spec`), or canonical conformance status under `arcstone-spec-epistemic-01` or `ARC-ERR-2026-001`.
- **Point-in-Time Status:** Item statuses reflect what was visible in captured threads/screenshots and should be verified directly against each upstream repository for later changes.

---

## Merged Pull Requests

| Upstream Target | Item | Status (at capture) | Scoped Summary |
| ----- | ----- | ----- | ----- |
| `mbrcic/ai-safety-formalization-atlas` | [PR #90](https://github.com/mbrcic/ai-safety-formalization-atlas/pull/90) | Merged (`013976a` into `main`) | Added CT-13 supervised No-Free-Lunch example in `AISafetyAtlas/Examples/FirstContribution.lean` (closes `#28`); revised (`f0c3569`, merged `cd719f7` into `ct-13/issue-28-use-site`) after maintainer review to use a non-empty off-training set (`{0, 1}` over `Fin 3`, checking `2 ∉ trainOn01Fin3`) and compare data-dependent vs. constant learners via `no_free_lunch_supervised`. |
| `jdhart81/intelligence-bound-lean` | [PR #10](https://github.com/jdhart81/intelligence-bound-lean/pull/10) | Merged (`5c200a8` into `main`) | Extended axiom audit (including `check_axioms.py`) to all 22 theorems and lemmas (closes `#4`); scoped `README.md` diff (`9677788`) to `"all 22 theorems and lemmas"` after maintainer review. |
| `jdhart81/intelligence-bound-lean` | [PR #11](https://github.com/jdhart81/intelligence-bound-lean/pull/11) | Merged | Ran `#lint` in CI and resolved its 9 findings without changing theorem statements. |
| `jdhart81/intelligence-bound-lean` | [PR #12](https://github.com/jdhart81/intelligence-bound-lean/pull/12) | Merged (`fec1398` into `jdhart81:main`) | Non-vacuity witness for `intelligence_bound` and `data_wall` (`test/NonVacuity.lean`, closes `#5`); rebased `fix/issue-5-non-vacuity` onto `main`, resolved `.github/workflows/lean.yml` conflict to keep lint and non-vacuity steps, and updated CI to run `lake env lean -DwarningAsError=true test/NonVacuity.lean` with passing checks (`Build every proof and audit axioms`) and no conflicts. |

---

## Open Pull Requests

| Upstream Target | Item | Status (at capture) | Scoped Summary |
| ----- | ----- | ----- | ----- |
| `leanprover-community/mathlib4` | [PR #46728](https://github.com/leanprover-community/mathlib4/pull/46728) | Open (under review) | `chore(Tactic): mark by_cases! as tactic_alt of by_cases` (`@[tactic_alt «tacticBy_cases_:_»]`) and `docsOnAlt` docstring adjustment. In review discussion, `@joneugster` noted friction combining `tactic_alt` with `extend_docs` and flagged losing `by_cases!` docstring examples; `@trencinodin-stack` noted `Mathlib.Tactic.ExtendDoc` is not imported in `ByCases.lean`, pointed to the existing `push Not` note in `ByCases.lean's module docstring, and asked whether the `by_cases! h : p / a < b / a ≠ b` examples should live in `ByCases.lean's module docstring or on the main `by_cases` tactic. |
| `mccorvie/riemann-masullo` | [PR #7779](https://github.com/mccorvie/riemann-masullo/pull/7779) | Open | Updates `pr_check.yml` and `scripts/ci/{verdict,base_state,auto_merge}.py` (with unit tests in `test_verdict_base_build.py` and `test_auto_merge.py`) for build/timeout limits and saved `main` build checks (closes `#7324`). |

---

## Closed Pull Requests (Not Merged)

| Upstream Target | Item | Status (at capture) | Scoped Summary |
| ----- | ----- | ----- | ----- |
| `mbrcic/ai-safety-formalization-atlas` | Nov 27 PR (*Enforce LF line endings in .gitattributes and script text writes*) | Closed (not merged) | Closed on Nov 27 (recorded alongside the 1 merged and 2 closed Nov 27 PRs in `mbrcic/ai-safety-formalization-atlas`). |
| `mbrcic/ai-safety-formalization-atlas` | Nov 27 PR (*Fix UTF-8 encoding in scripts and guard against implicit encoding*) | Closed (not merged) | Closed on Nov 27 (recorded alongside the 1 merged and 2 closed Nov 27 PRs in `mbrcic/ai-safety-formalization-atlas`). |

---

## Technical Reviews, Bug Reports & Correspondence

| Upstream Target | Item | Status (at capture) | Scoped Summary |
| ----- | ----- | ----- | ----- |
| `MettaMazza/SFT-v4-LEAN-VERIFIED` | [Issue #1](https://github.com/MettaMazza/SFT-v4-LEAN-VERIFIED/issues/1) | External Review & Credit | Independent verification-boundary review with three recommendations addressed in upstream commit `71ef3df` (Grand Lock held-value check, duplicate JSON key last-key-wins rendering, and Lean declaration/axiom discovery); included in the published 1,250-entry edition 0.6 with credit to Jesse Tuohy, Arcstone Adaptive Science Systems, Inc. in `CONTRIBUTORS.md`, `README`, the Zenodo landing page, and manuscript section 1653 (PDF page 1960). |
| `jdhart81/intelligence-bound-lean` | [Issue #13](https://github.com/jdhart81/intelligence-bound-lean/issues/13) | Open (`Backlog`) | Maintainer outreach thread (`Thanks for forking intelligence-bound-lean`); replied noting `#11` and `#12`, appreciating `SatisfiesLandauerLimit` as an explicit hypothesis in `IntelligenceBound/Basic.lean`, and noting `h_data_limited` on `data_wall` is not needed to discharge `ρ_max * B` once `intelligence_bound` and `ρ_max` are in hand. |
| `buberlo/veriscs` | [Issue #4](https://github.com/buberlo/veriscs/issues/4) | Open Issue | Specification and boundary audit of `Model.lean`, `CLI.lean`, and `TRUST.md` against classical SCS, alphabet/length/Unicode edge cases, and runtime exit code `2`; includes proposed `TRUST.md` text. |
| `wcook04/plectis-erdos` | [Issue #106](https://github.com/wcook04/plectis-erdos/issues/106) | Open Issue | Windows PowerShell `ModuleNotFoundError: No module named 'fcntl'` in `validation_singleflight.py` when running `python scripts\verify_claims.py --claim finite_prime_weighted_support` on commit `a501de956765730ba4e6c9ad284e6d65855d533a`. |
| `lilalittle/asymmetric-tensor` | [Issue #25](https://github.com/lilalittle/asymmetric-tensor/issues/25) | Verification / Correspondence Note (issue state not shown in capture) | Verified `AsymmetricTensor/Applications/Optics.lean` (lines 257–300) `Real.log` vs. `log10` / `magnitude_anomaly_log10_pos` correspondence and doc/README alignment on `main` (alongside `#81`). |

---

## Publicly Acknowledged Boundary Audits (X + `@grok`)

*Scope & Non-Endorsement:* Entries record point-in-time observations of public acknowledgment, credit, and upstream announcements following boundary audits by `@founderarcstone` / `@trencinodin-stack` (including threads involving `@grok` as a non-normative review and probing instrument; `@grok` is not a proof oracle, co-auditor, or source of evidence). Recording an entry **does not** independently verify upstream proofs, theorem counts, hashes, CI runs, or live services, and confers **zero** Arcstone proof standing (`Print Assumptions == ∅`), refinement standing (`Rust_Impl ⊑ Coq_Spec`), canonical conformance under `A-77-DELTA-SHIELD-LOCKED`, or commercial/security endorsement.

*Record Limits & Integrity:* This is a two-party attribution record and is non-exhaustive (listing only threads that pass all admission criteria, not ignored, declined, or disputed audits). Entries are append-only by observation date; subsequent corrections, retractions, CI/source changes, or requests to review/correct records are added as dated status notes rather than silently overwriting prior observations.

*Admission Gate (All 3 Required):* (1) Substantive technical or boundary critique originated from `@founderarcstone` / `@trencinodin-stack` (not routine agreement or credit farming); (2) Author publicly acknowledged the critique; (3) Author publicly announced resulting changes with explicit attribution.

| Obs. Date (UTC) | ID | Author / Repo | Post Links | Observed Credit & Announcement | Verification & Canonical Standing | Boundary & Notes |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| `2026-12-12` | `XAE-2026-12-12-001` | `@pCwOrM` / `pCwOrM/fractal-neural-synthesis` | Origin: *not logged yet*; Ack: [2131799967354257711](https://x.com/pCwOrM/status/2131799967354257711); Credit/Announce: [2131817644575596562](https://x.com/pcworm/status/2131817644575596562) | Observed author acknowledgment of boundary check, public credit to `@founderarcstone`'s nudge, and author announcement of commit `5d222b9` mirroring `XorBoundaryProof.lean` and `WerracleProofV3.lean` under `/lean/` with `SHA256SUMS.txt`, `THEOREM_INVENTORY.json`, `lean-toolchain`, and `lean4-verify.yml` (Lean 4.21.0). Commit `5d222b9` on `master` (`Dec 12, 2026`, `Verified`, `6 / 6` checks) passed `lean4-verify.yml` (*Lean 4.21.0 Standalone Proof Verification*, `Success` in `26s`, `Verify Standalone Lean 4.21.0 Proofs (0 sorry, 0 deps)`) and detailed the 27-vs.-29 theorem count in `XorBoundaryProof.lean` (`arXiv:2612.10752`) after `@grok` suggested `post-arXiv lag` as of `2026-12-12`. | Attribution: observed in thread (`2026-12-12`). Technical claims: unverified by Arcstone (author-reported point-in-time). Arcstone standing: none (outside `A-77-DELTA-SHIELD-LOCKED`). Archive: pending. | Boundary check distinguished exact 2-input dyadic/Boolean (`Q[i]`) Lean theorems in `XorBoundaryProof.lean` (and `Z/9Z` / `Q16.16` / EVM gas lemmas in `WerracleProofV3.lean`) from continuous/scaling sweeps and live endpoints (`werr.io`, `answerr.me`, `werracle.io`, not tested/reviewed by Arcstone). Author reported no public third-party build report existed prior to the mirror/CI announcement. |
| `2026-12-16` | `XAE-2026-12-16-001` | `@lluiseriksson` / `lluiseriksson/THE-ERIKSSON-PROGRAMME` | Origin: [2132871151869108497](https://x.com/i/web/status/2132871151869108497); Ack & Announce: *X post URL not shown in capture*; Repo: [PR #585](https://github.com/lluiseriksson/THE-ERIKSSON-PROGRAMME/pull/585), [PR #586](https://github.com/lluiseriksson/THE-ERIKSSON-PROGRAMME/pull/586), commit `12a0233` | Observed author post acknowledging prior boundary audit (*"Thanks for keeping the boundary sharp"*) and tying documentation synchronization across `main` (commit `12a0233` across `README.md`, `CLAUDE.md`, `HYPOTHESIS_FRONTIER.md`, `ROADMAP.md`, `SATELLITES.md`, and `docs/FRONTIER-2026-12.md`, following merged PR #585 and PR #586) to keeping the boundary sharp. Reported figures in PR #585/586 and commit `12a0233` include `3,636 / 3,636` Lean `4.36.0` modules (`-DwarningAsError=true`), `13,806` zero-`Classical.choice` theorems/lemmas (`0 sorry`, `0 warnings`, `0` custom axioms), `261` vendored `AIRR.SCIENCE` certificates (`2,920` AIRR theorems), `428` live `ARR-2026` papers (plus 4 legacy v2 upgrades), and `CERT-1..356` cross-verifier checks. | Attribution & commit/PR updates: observed in captured post and GitHub views (`2026-12-16`). Theorem, module, certificate, and test claims: author/CI-reported and unverified by Arcstone. Arcstone standing: none (outside `A-77-DELTA-SHIELD-LOCKED`). Archive: pending. | Top-level docs explicitly distinguish `~10%` informal lattice/RG scaffolding from `~1.5%–2.5%` constructive-RG frontier baseline, carry `hRpoly` as a hypothesis, and mark `M4–M5` (4D continuum limit / Clay Millennium proof) strictly `0% / OPEN`. |
| `2026-12-21` | `XAE-2026-12-21-001` | `@DenysNUTY` / `noventiaproject-ops/protected-transfer` | Origin: *not in capture*; Ack/Announce: [2135106974668710144](https://x.com/DenysNUTY/status/2135106974668710144); CI: [Run #3 (50869309564)](https://github.com/noventiaproject-ops/protected-transfer/actions/runs/50869309564) on `main` (`a132cb5`) | Observed author update posting public CI (`build-and-check.yml`, run `#3`, `Success`, 5m 22s, stock Lean `4.36.0`) on `main` (`a132cb5`) printing `.so` SHA-256 digests, correcting token on-chain verify record from `9df105a` to `d5ec0c3` (`README.md` / `REVIEW.md` cleanup in progress), and scheduling OtterSec re-attestation after Wednesday's upgrade; `@founderarcstone` acknowledged the narrowed gap while keeping post-upgrade re-run pending. | Attribution & CI/doc update: observed in captured thread & GitHub views (`2026-12-21`). Devnet byte match, all-6 `.so` hash coverage, and post-upgrade OtterSec re-attestation: pending/unverified by Arcstone. Arcstone standing: none (outside `A-77-DELTA-SHIELD-LOCKED`). Archive: pending. | Pre-upgrade parity check is provisional until Wednesday's deployment upgrade lands and is re-verified against live devnet bytes, final `README.md`/`REVIEW.md` SHAs, and OtterSec re-attestation. |

### Append-Only Status Notes (`XAE-*`)

- `2026-12-16` (`XAE-2026-12-12-001`, `XAE-2026-12-16-001`): Cross-checked during ecosystem reference alignment alongside `SUBSTACK_INDEX.md` and `TERMINOLOGY_CROSSWALK.md`; no upstream status changes or retractions recorded in this capture.
- `2026-12-21` (`XAE-2026-12-21-001`): Initial point-in-time capture of `protected-transfer` CI/doc-drift update (`a132cb5`, `d5ec0c3`); re-audit scheduled post-Wednesday upgrade and OtterSec re-attestation.
- `2026-12-21` (`XAE-2026-12-21-001`): Linked announcement/correction status `2135106974668710144` (`@DenysNUTY`) in the `Post Links` column.
- `2026-12-21` (`XAE-2026-12-21-001`): Linked GitHub Actions workflow run `#3` (`50869309564` on `main`, `a132cb5`) in the `Post Links` column.
