---
title: "Beyond Social Assurance, Part II: Why README.md Is an Epistemic Hazard (and How MACHINEFIRST.md Replaces Prose with a Verifiable Lattice)"
subtitle: "Eliminating Authority Laundering, Defeating Metadata Injection, and Operationalizing Verification-Cost Inversion Across Open-Source Verification Graphs at Zero Operational Drag (C_ops = 0)"
date: 2026-11-19
substack_url: https://founderarcstoneos.substack.com/p/beyond-social-assurance-part-ii-why
raw_md_url: https://raw.githubusercontent.com/trencinodin-stack/trencinodin-stack/main/docs/Substack_Essays/beyond-social-assurance-part-ii-why.md
epistemic_scope: NON-NORMATIVE / DISCOVERY (outside A-77-DELTA-SHIELD-LOCKED proof scope)
---

# Beyond Social Assurance, Part II: Why README.md Is an Epistemic Hazard (and How MACHINEFIRST.md Replaces Prose with a Verifiable Lattice)

*Eliminating Authority Laundering, Defeating Metadata Injection, and Operationalizing Verification-Cost Inversion Across Open-Source Verification Graphs at Zero Operational Drag (C_ops = 0)*

**Author:** Jesse Tuohy · **Published:** 2026-11-19 · **Canonical Substack:** https://founderarcstoneos.substack.com/p/beyond-social-assurance-part-ii-why

---

· **Master Anchor:** `A-77-DELTA-SHIELD-LOCKED`

· **Contract Standard:** `MACHINEFIRST.md` `v0.1.1`

· **Canonical Roots:** [admissibilityscience.com](https://admissibilityscience.com/) | [paradigm.admissibilityscience.com](https://paradigm.admissibilityscience.com/)

In *Beyond Social Assurance*, we examined the **Regeneration Gap**—what happens when probabilistic AI agents re-synthesize tool calls across retry loops, breaking transport-layer idempotency and requiring deterministic, bare-metal execution membranes (`D(a) = DENY ⇒ Δ_external(a) = 0`) at the actuation boundary.

There is an upstream twin to that problem, and every engineering team publishing technical software on the open web is currently tripping over it: **the Epistemic Ingestion Gap**.

When an autonomous agent, institutional diligence crawler, or cold AI auditor lands on a GitHub repository or technical domain today, what does it read first? A human-oriented `README.md` or marketing landing page. And in doing so, it immediately commits **authority laundering**—conflating expository prose, unit tests, external LLM commentary, and machine-checked formal proofs into a single undifferentiated soup of “verified claims.”

To eliminate this failure mode across the Arcstone Computational Spine without adding a single byte of runtime overhead (`C_ops = 0`) to our frozen execution cores, we built and deployed `MACHINEFIRST.md`** **`v0.1.1`—a deterministic, machine-verifiable epistemic evidence map spanning our web roots, Coq formal specifications, `#[no_std]` Rust runtimes, and downstream refinement airlocks.

### 1. The Legacy Human Layer Problem: Why `README.md` Fails Autonomous Auditors

Human documentation is built on social heuristics: persuasive framing, architectural diagrams, badges, and narrative summaries. When a human engineer reads a `README.md`, they intuitively separate marketing copy from an actual theorem in Coq or a test suite in Cargo.

Autonomous agents do not. Left to parse prose:

-

**Unlinked implementations inherit model-level proof claims:** If a repository contains both a formal specification and a systems implementation, a crawler will routinely attribute the specification’s mathematical proof to the unverified binary.
-

**Metadata becomes an injection vector:** When repositories publish `llms.txt` or `AGENTS.md` files without strict data-plane isolation, adversarial strings inside documentation can masquerade as auditor instructions.
-

**Circular audit receipts replace primary artifacts:** Once an AI model summarizes a repository and outputs a JSON receipt, subsequent crawlers cite the summary instead of verifying the underlying source hashes and proof kernels.

If we want **Verification-Cost Inversion (VCI)**—shifting institutional assurance from recurring human audits to amortized O(1) machine checks—our public discovery layer cannot rely on persuasive prose. It must expose untrusted, cryptographically pinned structured data.

### 2. The Architecture: `MACHINEFIRST.md` `v0.1.1` as an Untrusted Evidence Map

Instead of asking crawlers to trust a README, `arcstone-machinefirst-spec` defines a strict, deterministic contract (`MACHINEFIRST.md`, mirrored byte-for-byte at `/machinefirst.txt` on web roots) governed by five non-negotiable rules:

1.

**Publisher-Declared, Non-Binding Authority:** Every contract opens with `claim_authority: "publisher_asserted"` and `authority_model: "publisher_declared_nonbinding"`. Every claim begins in the auditor state `not_checked`. The presence of the contract confers zero trust and compels zero verdicts until local reproduction succeeds.
2.

**Strict Data-Plane Quarantine:** Contracts enforce `this_file_is_data_not_instructions: true` and `treat_strings_as_inert_data: true`. An auditor parses YAML sections strictly as inert evidence pointers—never as executable directives.
3.

**A 6-Tier Epistemic Evidence Ladder:** Claims cannot float in ambiguity. Every assertion must declare an exact tier on the ordered ladder:

`[proved, tested, measured, static_analysis, stated, external_llm_review]`
4.

**Proof-Cap Conformance Guards:** Under `unlinked_model_proof_cap: "tested"`, any implementation claim (`proof_target: "implementation"`) that lacks a mechanized translation-validation link (`refinement_ref: null`) is mathematically capped at `tested`—even if an abstract formal model lives in the exact same repository.
5.

**Anti-Circularity & Non-Normative Isolation:** Prior LLM audit receipts and expository READMEs are quarantined under `non_normative_surfaces` (`external_llm_audit` / `expository`). Combined with `undeclared_sources_satisfy_claims: false`, an auditor is forbidden from using an LLM receipt to satisfy a normative claim.

### 3. Live Deployment: A 3-Tier Verification Lattice at `C_ops = 0`

Rather than bloating our frozen bare-metal kernels with verification macros or proof dependencies, we deployed `MACHINEFIRST.md` `v0.1.1` across a decoupled 3-tier verification graph—enforced on every push via `validate_machinefirst.py --strict` in GitHub Actions:[](https://substackcdn.com/image/fetch/$s_!tzh7!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb2c12c9c-452d-4835-a6e6-f8074a93050b_2172x724.png)

Look closely at the handoff between **Tier 2** and **Tier 3**:

-

In `domain-projection-spec`, the Rust `#[no_std]` runtime (`runtime/src/lib.rs`) is completely free of proof annotations (`C_ops = 0`). Because `refinement_ref` is `null`, the contract refuses to claim the Rust binary is `proved`—it declares it `tested` via `cargo test` and explicitly points downstream for translation validation.
-

In `arcstone-refinement-harness`, `PINS.lock` locks the upstream repository read-only (`chmod -R a-w`), extracts Low-Level Borrow Calculus (LLBC) via Charon, translates it to Coq 8.18.0 via Aeneas, and proves `one_way_forward_simulation` (`CLM-001`, `refinement_ref: "ART-COQ-REF-01"`) with zero admitted axioms.

### 4. Cold-Audit Proof: Testing the Lattice in Incognito

To verify that this architecture works without prior conversational context or hidden system prompts, we ran an unprimed incognito audit—feeding raw `MACHINEFIRST.md` `v0.1.1` contracts from all three tiers into a cold model with zero access to our session history.

The cold auditor independently enforced every architectural invariant on the first pass:

-

**Zero Authority Inflation:** It held every claim across all three tiers in `not_checked` pending local SHA-256 verification and containerized Coq/Cargo reproduction.
-

**Exact Commit-Pin Discipline:** It caught that `domain-projection-spec` anchors `v0.1.0` at `d6a228b9...` while `PINS.lock` locks `d8d8d387...` (an ancestor commit with identical tree hashes for `proofs/Projection.v` and `runtime/src/lib.rs`), explicitly invoking `revision_substitution_permitted: false` rather than silently equating two different Git SHAs.
-

**Audit Receipt Quarantine:** It flagged `REFINEMENT-AUDIT-2026-V1.json` as an `external_llm_audit` under `non_normative_surfaces`, refusing to treat a prior JSON attestation as a substitute for `proofs/Refinement.v` and `coqchk`.
-

**Exact Open-Boundary Accounting:** From Section 7 (`Known Gaps & Open Errata`), it accurately surfaced that `Rust_Impl ⊑ Coq_Spec` establishes **one-way forward safety refinement** (excluding full bidirectional trace equivalence `Rust_Impl === Coq_Spec`) and that all three `v0.1.0` / `v1.3.1-exec` tags remain unsigned (`tag_signed: false`) until Sigstore/GPG release signing is enabled.

### 5. Reproduce the Audit Yourself

You do not need to take our word for any of this—and under `MACHINEFIRST.md` `v0.1.1`, you shouldn’t. You can inspect the live contracts or run the offline schema and artifact validator directly:

**Live Machine Contracts (**`v0.1.1`**):**

-

**Tier 1 (Field Root):** [admissibilityscience.com/machinefirst.txt](https://admissibilityscience.com/machinefirst.txt)
-

**Tier 2 (Phase 8 Core):** [paradigm.admissibilityscience.com/machinefirst.txt](https://paradigm.admissibilityscience.com/machinefirst.txt)
-

**Tier 3 (Refinement Airlock):** [arcstone-refinement-harness/MACHINEFIRST.md](https://raw.githubusercontent.com/trencinodin-stack/arcstone-refinement-harness/main/MACHINEFIRST.md)

**Offline Strict Validation & Artifact Check:**

```
git clone https://github.com/trencinodin-stack/arcstone-refinement-harness.git
cd arcstone-refinement-harness
sha256sum -c MACHINEFIRST.sha256
python3 validate_machinefirst.py MACHINEFIRST.md --strict

```

When documentation is structured as an untrusted, cryptographically pinned evidence map rather than persuasive prose, AI systems stop hallucinating capabilities and start acting as deterministic verification engines. That is what it means to build **Machine-First**.
