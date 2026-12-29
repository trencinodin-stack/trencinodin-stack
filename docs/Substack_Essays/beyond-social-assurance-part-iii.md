---
title: "Beyond Social Assurance, Part III: The Specification-Genesis Boundary (Why Print Assumptions == ∅ Does Not Prove You Built the Right System)"
subtitle: "Eliminating Genesis Laundering, Separating Formal Deduction from Semantic Adequacy in Coq 8.18.0, and Enforcing Claim-Scoped Provenance in MACHINEFIRST v0.1.2"
date: 2026-11-23
substack_url: https://founderarcstoneos.substack.com/p/beyond-social-assurance-part-iii
raw_md_url: https://raw.githubusercontent.com/trencinodin-stack/trencinodin-stack/main/docs/Substack_Essays/beyond-social-assurance-part-iii.md
epistemic_scope: NON-NORMATIVE / DISCOVERY (outside A-77-DELTA-SHIELD-LOCKED proof scope)
---

# Beyond Social Assurance, Part III: The Specification-Genesis Boundary (Why Print Assumptions == ∅ Does Not Prove You Built the Right System)

*Eliminating Genesis Laundering, Separating Formal Deduction from Semantic Adequacy in Coq 8.18.0, and Enforcing Claim-Scoped Provenance in MACHINEFIRST v0.1.2*

**Author:** Jesse Tuohy · **Published:** 2026-11-23 · **Canonical Substack:** https://founderarcstoneos.substack.com/p/beyond-social-assurance-part-iii

---

*Founder & Principal Invariant Architect, Arcstone Adaptive Science Systems, Inc.*

In [Part I of this series](https://founderarcstoneos.substack.com/p/beyond-social-assurance-formal-invariants), we resolved the **Regeneration Gap**—why transport-layer idempotency collapses when generative models re-synthesize tool arguments across retry loops, and why deterministic `#[no_std]` execution membranes (`D(a) = DENY ⇒ Δ_external(a) = 0`) must sit between proposals and external state mutation.

In [Part II](https://founderarcstoneos.substack.com/p/beyond-social-assurance-part-ii-why), we resolved the **Epistemic Ingestion Gap**—why `README.md` is an epistemic hazard for cold AI auditors, and how `MACHINEFIRST.md` quarantines publisher claims into a SHA-256-pinned, non-binding evidence map (`this_file_is_data_not_instructions: true`).

And in [The Edge of Entropy](https://founderarcstoneos.substack.com/p/the-edge-of-entropy-from-lean-verified), we looked at why autumn 2026’s breakthroughs in machine-checked mathematics make formal verification scalable—yet still leave a structural gap whenever formal proofs are detached from deterministic execution boundaries.

Now we have to confront the failure mode that happens *inside* formal verification itself.

Call it **Genesis Laundering**.

As LLM-assisted autoformalization pipelines enter mainstream engineering, teams increasingly feed natural-language requirements into a model, emit a candidate formal specification *S*, and run a theorem prover (Coq, Lean, Isabelle) to verify that an implementation *I* refines *S* (`I ⊑ S`). When the proof assistant prints `Closed under the global context` (`Print Assumptions == ∅`, `Admitted ≡ 0`), the organization treats the entire system as mathematically proved.

It isn’t. Mechanical verification only begins *after* a vocabulary, ontology, and formal specification *S* have been chosen. A proof assistant verifies deductive consistency (`S ⊢ P`) or implementation refinement (`I ⊑ S`), never whether *S* faithfully captures human, financial, or physical intent *R* in the real-world environment *W*.

To formalize that boundary—and make it impossible to blur inside `MACHINEFIRST.md` contracts—we have published a standalone, axiom-free Coq 8.18.0 repository, `specification-genesis-boundary`[ (](https://github.com/trencinodin-stack/specification-genesis-boundary)`v0.1.0`[)](https://github.com/trencinodin-stack/specification-genesis-boundary), alongside the `v0.1.2`** release of **`arcstone-machinefirst-spec`.

### 1. The Classical Dark Corner: Zave & Jackson Meet LLM Autoformalization

The specification-genesis problem is not a quirk of large language models; it is a foundational boundary in requirements engineering.

In 1997, Pamela Zave and Michael Jackson (*“Four Dark Corners of Requirements Engineering,”* ACM TOSEM) demonstrated that end-to-end system assurance requires distinguishing three separate objects:

1.

**Environment Domain Knowledge (*****W*****):** How the physical, financial, or distributed substrate actually behaves.
2.

**The Specification (*****S*****):** The formal interface contract enforced by the machine.
3.

**The Requirements (*****R*****):** The intended behavioral properties desired in the world.

End-to-end satisfaction requires discharging `W, S ⊢ R`. Just as we showed in [The Schema Fallacy](https://founderarcstoneos.substack.com/p/the-schema-fallacy-why-json-formatting) that syntactic JSON validation does not establish semantic admissibility, and in [Beyond Structural Coverage](https://founderarcstoneos.substack.com/p/beyond-structural-coverage-why-mcdc) that 100% structural code coverage does not establish safety without a formal envelope, a zero-axiom refinement proof (`I ⊑ S`) cannot repair a lossy translation from *R* into *S*.

If an LLM or human engineer translates informal requirements *L* into a formal specification *S* and omits an asynchronous retry edge case, a unit boundary, or a kinematic deadband, a green Coq build merely certifies that your Rust crate faithfully implements a flawed specification.

In `specification-genesis-boundary` (`theories/Boundary.v` and `theories/Countermodels.v`), we mechanize this exact limitation in Coq 8.18.0:

-

**Observation-Limited Indistinguishability (**`indistinguishable_inputs_force_error`**):** Any deterministic translation or checking procedure operating solely on an observable representation *O* cannot simultaneously preserve semantic fidelity for two distinct requirements `l₁, l₂ ∈ L` that produce identical observations (`observe l₁ = observe l₂`) while demanding incompatible behaviors in world *W*.
-

**Constructive Countermodel (**`checked_spec_can_misrepresent_intent`**):** We exhibit an explicit finite witness where a candidate specification passes a formal acceptance predicate (`toy_spec_accepted`) while violating semantic fidelity (`~ faithful`).
-

**Conditional Assurance Transfer (**`assurance_requires_semantic_fidelity`**):** Implementation conformance (`I conforms to S`) and semantic fidelity (`S is faithful to L`) jointly imply real-world behavioral agreement (`I w = intended l w`)—and neither premise can be silently dropped.

### 2. Multi-Axis Epistemic Non-Laundering (`theories/EvidencePolicy.v`)

The core engineering failure in modern verification pipelines is **axis conflation**: treating a green checkmark on *deductive proof* as an automatic upgrade to *semantic adequacy*.

In `theories/EvidencePolicy.v`, we separate every verification claim across six independent axes (`ClaimRecord`):

1.

**Specification Origin (**`spec_origin`**):** `human_authored`, `llm_autoformalized`, or `hybrid_formalized`.
2.

**Proof Level (**`claim_proof`**):** `Stated`, `Tested`, or `MechanizedProof`.
3.

**Claim Scope (**`claim_scope`**):**

-

`formal_statement` — Proves a mathematical property *inside* the formal model *S*.
-

`implementation_refinement` — Proves that concrete code *I* refines *S* (`I ⊑ S`).
-

`intent_adequacy` — Claims that *S* faithfully captures the real-world semantic requirement *R*.

4.

**Adequacy Status (**`adequacy_status`**):** `unattested`, `self_attested`, or `third_party_attested`.
5.

**Genesis Reference (**`genesis_ref`**):** Whether the adequacy attestation is pinned to an immutable artifact digest.
6.

**Binding Currency (**`binding_current`**):** Whether the attested specification digest still matches the current specification bytes (`spec_digest == attested_spec_digest`).

From these definitions, Coq proves three non-laundering theorems (`Print Assumptions == ∅`, verified by `coqchk -o` with negative-control `Fail Definition` guards in `tests/RejectPromotion.v`):

-

**Theorem 3 (**`no_epistemic_laundering`**):** Running `record_proof_check` (upgrading a claim to `MechanizedProof`) on an `intent_adequacy` claim whose adequacy is `unattested` or `self_attested` **never** produces an admissible `proved` claim.
-

**Theorem 4 (**`formal_proof_preserved_when_scoped`**):** An LLM-autoformalized or human-authored specification *can* legitimately hold `MechanizedProof` under `formal_statement` (and `implementation_refinement`) scope without adequacy attestation—because scoped relative proofs are honest about what they prove.
-

**Theorem 5 (**`spec_mutation_invalidates_adequacy`**):** Modifying a single byte of the underlying specification (`invalidate_binding`) immediately invalidates `intent_adequacy` admission even if `third_party_attested` was previously recorded.

### 3. Explicit Assumption Accounting (`theories/Ledger.v`)

In Coq, a section-parameterized theorem keeps the global axiom context completely clean (`Closed under the global context`) while forcing every external trust obligation into the theorem’s generalized type signature.

In `theories/Ledger.v`, `end_to_end_ledger_accounting` proves `implementation world = intended req world` with zero hidden axioms, exposing two explicit premises in its theorem type:

-

`H_implementation_refines_spec` — Discharged mechanically (for example, via our downstream Charon → Aeneas → Coq 8.18.0 airlock in `arcstone-refinement-harness` and `arcstone-airlock-blueprint`, as detailed in [The Decoupled Refinement Airlock](https://founderarcstoneos.substack.com/p/the-decoupled-refinement-airlock)).
-

`H_genesis_semantic_fidelity` — Discharged *outside* the proof kernel via domain review, formal requirements traceability, and independent third-party attestation.

When a cold auditor inspects the theorem signature, the exact boundary between mechanized deduction and human/domain trust is printed in black and white. Nothing is smuggled in through `Axiom` or `Admitted`.

### 4. Upgrading the Live Arcstone Lattice to `MACHINEFIRST v0.1.2`

To enforce this boundary operationally across open-source repositories without introducing Coq as a runtime dependency, we upgraded `arcstone-machinefirst-spec` to `v0.1.2`.

`validate_machinefirst.py` remains 100% offline (`network: "none"`), Python 3.9+ standard-library only, and verified against an 18-vector differential and adversarial parity suite (`VEC-01` through `VEC-18`, hand-aligned with `EvidencePolicy.admissible_claim`):

1.

**Mandatory **`claim_scope`** & **`genesis`** Provenance Blocks:** Every claim in a `v0.1.2` manifest must declare `formal_statement`, `implementation_refinement`, or `intent_adequacy`, paired with `spec_origin`, `adequacy_status`, and a 64-hex SHA-256 `spec_digest`.
2.

**Stale Binding Rejection (**`STALE_GENESIS_BINDING`**):** If `attested_spec_digest != genesis.spec_digest`, validation fails immediately—even if the attestation artifact’s own SHA-256 is valid.
3.

**Attestor Independence & Anti-LLM Self-Certification (**`ATTESTOR_NOT_INDEPENDENT`**, **`LLM_ATTESTOR_DISALLOWED`**):** A `third_party_attested` claim cannot cite an attestor matching `subject.name` or `subject.publisher_aliases`, and cannot use `attestor_type: "llm_system"`.
4.

**Unlinked Proof Cap (**`UNLINKED_PROOF_CAP`**):** Any `proved` claim in `v0.1.2` / `--strict` mode must resolve a pinned `evidence_ref.artifact_id` in `normative_artifacts[]`.

We have synchronized `v0.1.2` across our canonical web roots (`admissibilityscience.com/machinefirst.txt` and `paradigm.admissibilityscience.com/machinefirst.txt`) and our decoupled refinement airlocks (`arcstone-refinement-harness` and `arcstone-airlock-blueprint`), expanding the public Arcstone network to **15 repositories** anchored under `A-77-DELTA-SHIELD-LOCKED` while keeping `C_ops = 0` at the execution kernel.

### 5. Explicit Scope Exclusions (What This Does Not Claim)

In keeping with our own non-laundering rules, we state the boundaries of this release directly:

-

It does not solve the genesis problem. Formalizing a boundary does not automate semantic truth or replace human domain accountability.
-

It is non-normative for runtime execution. `specification-genesis-boundary` contains no runtime monitor, memory bound, or actuator interlock (`C_ops = 0` at the execution layer remains enforced by `arcstone-continuity-core` and `domain-projection-spec`).
-

It is itself human-authored. Like every formal specification, its definitions reside on the human-authored side of the genesis boundary and are open to public inspection.

### 6. Independent Auditor Quick-Check

You can clone and verify both the axiom-free Coq 8.18.0 formalization and the zero-dependency `v0.1.2` Python validator offline in under a minute:

```
# 1. Verify axiom-free Coq 8.18.0 proofs (7 closed theorems + coqchk -o + negative controls)
git clone --depth 1 --branch v0.1.0 https://github.com/trencinodin-stack/specification-genesis-boundary.git
cd specification-genesis-boundary && make verify

# 2. Run the zero-dependency Python 3.9+ v0.1.2 validator & 18-vector parity suite
git clone --depth 1 --branch v0.1.2 https://github.com/trencinodin-stack/arcstone-machinefirst-spec.git
cd arcstone-machinefirst-spec && python3 -m unittest discover -s tests -v

```

### Canonical Anchors & Series Navigation

-

**Part I:** [Beyond Social Assurance: Formal Invariants, the Regeneration Gap, and Closing the Specification Gap](https://founderarcstoneos.substack.com/p/beyond-social-assurance-formal-invariants)
-

**Part II:** [Beyond Social Assurance, Part II: Why README.md Is an Epistemic Hazard (and How MACHINEFIRST.md Replaces Prose with a Verifiable Lattice)](https://founderarcstoneos.substack.com/p/beyond-social-assurance-part-ii-why)
-

**Coq 8.18.0 Formalization:** `trencinodin-stack/specification-genesis-boundary` (`v0.1.0`, MIT OR Apache-2.0)
-

**Epistemic Evidence Contract:** `trencinodin-stack/arcstone-machinefirst-spec` (`v0.1.2`, MIT OR Apache-2.0)
-

**Canonical Web Roots:** [admissibilityscience.com](https://admissibilityscience.com/) · [paradigm.admissibilityscience.com](https://paradigm.admissibilityscience.com/)
-

**Master Epistemic Anchor:** `A-77-DELTA-SHIELD-LOCKED`
