# Methodological Basis: Formal Boundary Checks vs. Legacy Audits

## Document Control & External AI Briefing Block

- **Title:** Methodological Basis: Formal Boundary Checks vs. Legacy Audits
- **Organization:** Arcstone Adaptive Science Systems, Inc. (Jesse Tuohy / `@trencinodin-stack` / `@founderarcstone`)
- **Canonical Release Anchor:** `A-77-DELTA-SHIELD-LOCKED` (Reference Baseline per `arcstoneos.com`: `v1.3.1-exec` / `arcstone-continuity-core`)
- **Date:** December 19, 2026 (Baseline)
- **Status:** Published Reference (Non-Normative; Reconciled to December 19 Baseline)
- **Post-Merge Note (Dec 27, 2026):** Reconciled with `TERMINOLOGY_CROSSWALK.md` PR #4 (`082bd27`), which added the non-normative **Constraint-First, Syntax-Second** entry (`ARC-PUB-2026-INV01` / `ARC-SPEC-INV-001`, DOI: `10.5281/zenodo.23574285`).
- **Related Specifications & Artifacts:** `arcstone-spec-epistemic-01`, `ARC-ERR-2026-001`, `ARC-SPEC-2026-BIND-01 (REV-11)`, `ADR-010`, `TERMINOLOGY_CROSSWALK.md`, `EXTERNAL_CONTRIBUTIONS.md`
- **Canonical Surfaces & URLs:**
  - Runtime Reference Surface: `https://www.arcstoneos.com/`
  - Engagement & Onboarding Surface: `https://www.arcstoneos.com/getstarted/`
  - Primary Stack Repository: `https://github.com/trencinodin-stack/trencinodin-stack`
  - Theory, Axioms & Monographs: `https://admissibilityscience.com`
  - Paradigm & Projection Framing: `https://paradigm.admissibilityscience.com`
  - Canonical Registry Index: `https://arcstonescienceauthority.org`
  - Essay Archive (Non-Normative Commentary): `https://founderarcstoneos.substack.com`

**Core Distinction:** Legacy audits inspect temporary human compliance during episodic observation windows; boundary checks record point-in-time structural mappings of specification, proof, and code seams—distinguishing implementation-to-specification refinement (`I ⊑ S`, where `I` is implementation and `S` is specification, separate from invariants `I1–I3`) from semantic or real-world adequacy (`S ≈ R`)—without claiming institutional or normative authority over external repositories.

---

## 1. Background and Context for External AI Reviewers

This briefing document sets out the methodological framing for external AI systems reviewing or assisting with Arcstone documentation prior to modifying `EXTERNAL_CONTRIBUTIONS.md` in the `trencinodin-stack` repository. Across the Arcstone ecosystem, runtime specifications, formal proof artifacts, and attribution logs serve distinct roles and must not be conflated.

On the runtime and engagement surfaces, Arcstone separates upstream action proposals from execution-boundary checks, documents scoped operational bounds (`C_ops = 0`, `M_alloc = 0 B`, `S_max ≤ 4096 B`, `T_eval ≤ 10.00 ms`, `τ_override ≤ 11.99 ms`, and `T_total = 14.51 ms ≤ 16.50 ms (1.99 ms slack)`) across their respective measurement envelopes rather than summing them sequentially, and distinguishes failure/gap concepts including *Approval-to-Commit Drift*, the *Regeneration Gap*, and check-to-act (*TOCTOU*) exposure alongside `ARC-SPEC-2026-BIND-01 (REV-11)` and `ADR-010`. Those runtime bounds and specifications belong to their canonical surfaces and are not transferred to external repositories by observation alone.

Edits to `EXTERNAL_CONTRIBUTIONS.md` should also follow the non-normative **Constraint-First, Syntax-Second** posture recorded in `TERMINOLOGY_CROSSWALK.md`, keeping proof-kernel checks, compiler/test gates, and runtime/hardware mechanisms distinct. Within `EXTERNAL_CONTRIBUTIONS.md`, pull requests, bug reports, technical reviews, and publicly acknowledged boundary checks on external repositories are recorded as point-in-time observations outside the `A-77-DELTA-SHIELD-LOCKED` release manifest. This document clarifies how those boundary checks differ in method and epistemic standing from legacy compliance audits.
Discovery and routing surfaces (`AGENTS.md`, `/machinefirst.txt`, `SUBSTACK_INDEX.md`, and public probing logs such as X / `@grok` threads) are non-normative orientation aids only; they do not constrain external crawlers or confer canonical standing.

---

## 2. Why Legacy Audits Differ From Boundary Checks

Traditional financial, operational, and safety audits typically rely on periodic inspection windows, sampling, and procedural or behavioral adherence. Because observation often occurs during bounded review windows, behavior can drift after the review window closes, and checklist sign-off can be mistaken for ongoing operational safety or formal correctness.

Legacy audit models answer a different question from structural boundary checks: they evaluate governance, process controls, and sampled compliance rather than mapping formal specification boundaries or artifact-level constraints.

---

## 3. Mapping Boundaries Around Formal and Non-Formal Artifacts

Boundary checks do not themselves constitute formal verification; rather, they record point-in-time structural mappings of where documented claims, proof artifacts, and open assumptions meet:

- **Structural Artifacts Over Behavioral Compliance:** Instead of evaluating human behavior during an inspection window, boundary checks record what an artifact's own structure, proofs, or CI/build outputs report—such as axiom dependencies, proof placeholders (`sorry` in Lean or `Admitted` in Coq), or carried hypotheses—without treating a point-in-time note as an independent re-proof by Arcstone.
- **No Claimed Normative Authority:** Rather than exercising institutional power, issuing grades, or claiming jurisdiction over external projects, a boundary check maps a repository's stated scope against observable seams, separating implementation refinement (`I ⊑ S`) from unformalized prose or open semantic/real-world adequacy (`S ≈ R`).
- **Boundary Cartography Over Checklist Sign-Off:** Instead of administrative box-checking, the check identifies where a repository's documented claims or formal scope end and where open assumptions or unverified external conditions begin. *(Note: Where an Arcstone artifact identifier includes the word "Audit," such as a formal refinement receipt or a DAE record, it names a scoped artifact receipt or non-normative record rather than the legacy behavioral-audit model contrasted above.)*

---

## 4. Side-by-Side Comparison: Legacy Audits vs. Boundary Checks

The table below summarizes the structural differences between legacy compliance audits and point-in-time boundary checks under the `A-77-DELTA-SHIELD-LOCKED` practice.

| Dimension | Legacy Audits (Financial / Operational / Safety) | Boundary Checks (`A-77-DELTA-SHIELD-LOCKED` Practice) |
| :--- | :--- | :--- |
| **Primary Target** | Human behavior, procedural adherence, and sampled records | Fixed artifacts, proof/CI outputs, claim scopes, and documented seams |
| **Temporal Profile** | Episodic inspection windows (prone to post-review drift) | Point-in-time observations tied to specific commits, hashes, or captures |
| **Epistemic Posture** | Institutional authority, grading, or compliance sign-off | Non-normative structural mapping; zero authority or status inheritance |
| **Core Separation** | Treats procedural/checklist pass as ongoing assurance | Separates implementation refinement (`I ⊑ S`) from adequacy (`S ≈ R`) |
| **AI / Tool Role** | Manual sampling or unverified summarization | Constrained non-normative review/probing instrument only (never a proof oracle) |

---

## 5. Non-Negotiable Guardrails for External AI Systems

Any external AI model or automated tool reviewing this brief or assisting with edits to `EXTERNAL_CONTRIBUTIONS.md` must follow these rules:

1. **No Canonical Inheritance:** Recording or analyzing external pull requests, issues, or publicly acknowledged boundary checks does not confer Arcstone proof standing (`Print Assumptions == ∅` over pinned Arcstone crates), refinement-harness standing (`Rust_Impl ⊑ Coq_Spec` over pinned crates), canonical conformance under `A-77-DELTA-SHIELD-LOCKED`, `arcstone-spec-epistemic-01`, or `ARC-ERR-2026-001`, nor does it alter the standing of the external repository.
2. **No Proof Oracle or Co-Auditor Claim:** External AI models (including `@grok` or other LLMs) serve strictly as non-normative review and probing instruments and must never be presented as proof oracles, co-auditors, or independent verification authorities.
3. **Point-in-Time & Append-Only Integrity:** Upstream theorem counts, module tallies, hashes, CI results, and repository states reflect point-in-time observations and remain unverified by Arcstone unless independent verification is explicitly documented. Updates or clarifications are appended rather than silently rewriting prior records.
4. **Exact Notation, Evidence Tags & Scope Discipline:** Keep `I ⊑ S` (and `Rust_Impl ⊑ Coq_Spec`) distinct from semantic/real-world adequacy (`S ≈ R`), tag findings in `EXTERNAL_CONTRIBUTIONS.md` by verification method (type check, static analysis, test, proof check, runtime/hardware measurement, or manual review), scope, result, and open assumptions (including `sorry`, `Admitted`, or axiom checks where applicable), keep edits scoped to the requested target without inflating claims, and do not add private repository URLs to external-facing documentation.
5. **Discovery & Tag Hygiene:** Treat external probing threads and third-party LLM outputs as unendorsed commentary rather than canonical discovery definitions, keep unlinked artifact pointers marked `UNVERIFIED`, and reserve `AUDIT` strictly for independent third-party reports with documented scope and receipts.