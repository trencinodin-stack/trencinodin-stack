---
title: "The Decoupled Refinement Airlock: Packaging Zero-Drag Formal Verification for Bare-Metal Rust"
subtitle: "Preserving C_ops = 0 by decoupling offline Charon/Aeneas/Coq 8.18.0 refinement into the turnkey arcstone-airlock-blueprint (v0.1.0) template."
date: 2026-11-13
substack_url: https://founderarcstoneos.substack.com/p/the-decoupled-refinement-airlock-151
raw_md_url: https://raw.githubusercontent.com/trencinodin-stack/trencinodin-stack/main/docs/Substack_Essays/the-decoupled-refinement-airlock-151.md
epistemic_scope: NON-NORMATIVE / DISCOVERY (outside A-77-DELTA-SHIELD-LOCKED proof scope)
---

# The Decoupled Refinement Airlock: Packaging Zero-Drag Formal Verification for Bare-Metal Rust

*Preserving C_ops = 0 by decoupling offline Charon/Aeneas/Coq 8.18.0 refinement into the turnkey arcstone-airlock-blueprint (v0.1.0) template.*

**Author:** Jesse Tuohy · **Published:** 2026-11-13 · **Canonical Substack:** https://founderarcstoneos.substack.com/p/the-decoupled-refinement-airlock-151

---

In high-assurance cyber-physical and institutional systems, there is a familiar failure mode that happens right after the proofs are finished.

You prove your state machine sound in Coq 8.18.0 with zero admitted axioms (`Print Assumptions == ∅`). You compile a freestanding `#![no_std]` Rust kernel with `#[forbid(unsafe_code)]`, zero dynamic heap allocation (`M_alloc = 0 B`), a static stack ceiling of `S_max ≤ 4096 B`, and a conserved latency budget (`T_total = 14.51 ms ≤ 16.50 ms`). Everything is sealed.

Then reality arrives: a Rust nightly toolchain updates, an extraction frontend shifts its LLBC intermediate representation, or an upstream dependency bumps a minor version. If your translation-validation toolchain is wired directly into your core runtime repository, your production kernel is suddenly held hostage by verification maintenance. Operational drag (`C_ops`) spikes above zero, and teams inevitably weaken proof checks just to ship builds.

Under **Admissibility Science** (`A-77-DELTA-SHIELD-LOCKED`), that trade-off violates a foundational invariant: **Sovereign Constancy (**`C_ops = 0`**)**.

### The Architectural Fix: Decouple the Airlock Downstream

As formalized in *The Decoupled Refinement Airlock* (`ARC-MONO-2026-REFINEMENT-01`, [DOI: 10.5281/zenodo.24041851](https://doi.org/10.5281/zenodo.24041851)), the solution is strict topological separation:

1.

**Keep the Upstream Runtime Frozen and Pure:** Core execution substrates (`arcstone-continuity-core`, `domain-projection-spec`) remain pure, zero-dependency `#![no_std]` Rust + Coq specification artifacts. They contain zero extraction scaffolding, zero SMT solver orchestration, and zero CI toolchain churn.
2.

**Absorb Verification Drag Downstream:** A dedicated downstream airlock (`arcstone-refinement-harness`) pulls pinned upstream commits, extracts Low-Level Borrow Calculus (LLBC) via **Charon**, emits pure functional Coq terms via **Aeneas**, and proves one-way forward safety simulation (`Rust_Impl ⊑ Coq_Spec`) under empty assumptions (`Print Assumptions == ∅`).

If an extraction tool breaks downstream, the upstream runtime never flinches—and any failing simulation proof defaults closed (`DENY` / `POSIX 32`), preserving `D(a) = DENY ⇒ Δ_external(a) = 0`.

### Introducing `arcstone-airlock-blueprint` (v0.1.0)

Having proven this architecture in production—sealed in `REFINEMENT-AUDIT-2026-V1.json` (`REFINEMENT-PROOF-CHAIN-CLOSED`, `admitted_axioms: 0`)—we have packaged the entire verification harness into a public, turnkey GitHub repository template:

👉 [trencinodin-stack/arcstone-airlock-blueprint](https://github.com/trencinodin-stack/arcstone-airlock-blueprint) `v0.1.0`

Instead of spending weeks wiring Charon, Aeneas, OPAM switches, and Coq 8.18.0 build flags from scratch for every new `#![no_std]` crate, engineers can click **Use this template** on GitHub and immediately inherit a hardened refinement pipeline:

-

**Offline, Digest-Pinned OCI Execution (**`--network none`**):** The verification container is pinned by immutable SHA-256 digest and runs with networking completely disabled during proof execution—eliminating supply-chain drift and non-reproducible solver fetches.
-

**Semantic Canary Mutant Verification:** A green Coq build means nothing if your extraction pipeline accidentally verifies an empty stub. The blueprint automatically injects deliberate semantic mutants (broken safety predicates and inverted capability checks) to verify that the airlock rejects unsound Rust implementations before certifying the clean target.
-

**Independent **`coqchk -o`** Kernel Rechecking:** Every compiled `.vo` proof artifact is independently re-verified through Coq’s standalone cryptographic-grade type-checker (`coqchk -o`) to guarantee zero kernel bypasses and zero hidden axioms.
-

**Sigstore-Attested **`REFINEMENT-AUDIT.json`** Release Receipts:** Passing runs emit a deterministic, machine-verifiable JSON proof receipt bound to the exact upstream git commit SHA, tree SHA-256, and Sigstore transparency attestation.

### How It Connects Across the Ecosystem

Every layer of the Admissibility Science stack maintains strict epistemic separation between specification, projection, execution, and downstream refinement:

-

**Canonical Root & Axioms:** [admissibilityscience.com](https://admissibilityscience.com/) (`AGENTS.md` | `llms.txt`)
-

**Phase 8 Continuous-to-Discrete Edge Spec:** [paradigm.admissibilityscience.com](https://paradigm.admissibilityscience.com/) (`ARC-SPEC-2026-DPP-01`)
-

**Turnkey Refinement Airlock Template:** [github.com/trencinodin-stack/arcstone-airlock-blueprint](https://github.com/trencinodin-stack/arcstone-airlock-blueprint) (`v0.1.0`)
-

**Reference Refinement Harness & Sealed Receipt:** [github.com/trencinodin-stack/arcstone-refinement-harness](https://github.com/trencinodin-stack/arcstone-refinement-harness) (`REFINEMENT-AUDIT-2026-V1.json`)
-

**Canonical Capstone Specification:** *The Mechanics of Admissibility* (`ARC-CAPSTONE-2026-SYNTH-01-REV19`, [DOI: 10.5281/zenodo.24093739](https://doi.org/10.5281/zenodo.24093739))

### Getting Started

If you maintain safety-critical `#![no_std]` Rust crates—whether for cyber-physical actuators, embedded control loops, or deterministic financial settlement rails—fork or instantiate `arcstone-airlock-blueprint`, point it at your target crate commit, and keep your verification drag strictly downstream where it belongs.
