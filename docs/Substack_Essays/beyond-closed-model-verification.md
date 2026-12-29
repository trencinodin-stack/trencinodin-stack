---
title: "Beyond Closed-Model Verification: Open-World Adequacy and Risk-Tiered Actuation Gates for Autonomous AI Bio-Design"
subtitle: "Why formal proofs (I ⊑ₘ S) cannot establish open-world biosafety—and how default-DENY gates (Γ) govern wet-lab actuation"
date: 2026-11-25
substack_url: https://founderarcstoneos.substack.com/p/beyond-closed-model-verification
raw_md_url: https://raw.githubusercontent.com/trencinodin-stack/trencinodin-stack/main/docs/Substack_Essays/beyond-closed-model-verification.md
epistemic_scope: NON-NORMATIVE / DISCOVERY (outside A-77-DELTA-SHIELD-LOCKED proof scope)
---

# Beyond Closed-Model Verification: Open-World Adequacy and Risk-Tiered Actuation Gates for Autonomous AI Bio-Design

*Why formal proofs (I ⊑ₘ S) cannot establish open-world biosafety—and how default-DENY gates (Γ) govern wet-lab actuation*

**Author:** Jesse Tuohy · **Published:** 2026-11-25 · **Canonical Substack:** https://founderarcstoneos.substack.com/p/beyond-closed-model-verification

---

*Editor’s Note: This essay serves as the formal engineering companion to [Proof Is Not Permission: The Specification-Genesis Boundary in AI Biology](https://founderarcstoneos.substack.com/p/proof-is-not-permission-the-specification). While the first essay examined the governance failure of epistemic laundering in automated cloud labs, this specification formalizes the logical boundary between closed-model refinement and open-world empirical adequacy, bounds the authorization oracle-regress problem, and defines concrete requirements for pre-execution actuation gates.*

As autonomous AI agents increasingly design novel genetic circuits and interface directly with automated wet-lab synthesis hardware (”cloud labs”), formal verification tools such as Lean and Rocq have been proposed as safety guardrails.

However, proving that a genetic design `I` refines a formal specification `S` under a formal behavioral model `M` (`I ⊑ₘ S`) establishes only internal consistency relative to a proof kernel and stated semantics—not real-world biosafety. Living systems and automated biochemical workflows operate in open, non-stationary environments where evolutionary drift, horizontal gene transfer (HGT), metabolic cross-feeding, cell-free toxin expression, and domain shift routinely invalidate static modeling assumptions.

Drawing on classical requirements engineering, rely-guarantee reasoning, and runtime assurance architectures, we formalize this distinction as the gap between **Closed-Model Refinement** (`I ⊑ₘ S`) and **Open-World Empirical Adequacy** (`Adequate(S, E; P, D)`), treated as an evidence-bounded governance judgment rather than a decidable mathematical predicate. Furthermore, we address the authorization oracle-regress boundary (`Γ ⊑ S_Γ ⇏ Adequate(S_Γ, E_Γ; P_Γ, D_Γ)`) by specifying a defense-in-depth governance architecture centered on pre-execution, risk-tiered default-`DENY` actuation gates (`Γ`). These gates verify formal proof artifacts, bind artifact digests to independently governed, theorem-checked **Exclusion Manifests**, mandate workflow-level sequence and functional hazard screening, and decouple verification certificates from scoped, single-use physical actuation capability tokens.

### 1. The Map Is Not the Territory—And Biology Has No Rollback

Recent advances in generative biological design and robotic laboratory automation enable end-to-end workflows in which an AI agent proposes a genetic sequence, simulates its behavior, and dispatches synthesis or liquid-handling commands directly to physical hardware. To prevent the creation of hazardous biological products or uncontained organisms, developers have explored requiring AI agents to generate machine-checkable mathematical proofs—using interactive theorem provers such as Lean or Rocq—demonstrating that a proposed biological circuit obeys safety constraints (such as an auxotrophic kill switch).

While formal verification establishes implementation correctness with respect to specified properties under explicit modeling and verification assumptions, treating a formal certificate as sufficient authorization for physical synthesis introduces a structural governance failure: as in Korzybski’s dictum that the map is not the territory, formal program verification cannot by itself bridge the gap between a mathematical model and physical reality (Fetzer, 1988).

A proof guarantees behavior only inside a closed formal model `M` over an assumed operating envelope `D_assumed`. In physical biology, self-replicating organisms mutate, exchange genetic material, and interact with complex ecological niches that cannot be exhaustively captured in static differential equations or discrete state machines—while cell-free biochemical workflows can synthesize hazardous proteins without requiring a living host chassis at all. Unlike software bugs that can be patched post-deployment, living organisms and released toxins cannot be rolled back once synthesized.

This specification defines the formal boundary between closed-world circuit verification and open-world biological safety, illustrates how formal assurance collapses under environmental shift, and establishes an engineering architecture to govern pre-execution physical actuation.

### 2. Closed-Model Refinement vs. Open-World Adequacy

To evaluate the limits of formal proofs in bio-design, we separate internal blueprint consistency from external physical sufficiency.

#### 2.1 Closed-Model Refinement (`I ⊑ₘ S`)

Let `I` denote a concrete biological implementation (such as a DNA sequence, promoter-repressor topology, or metabolic pathway) interpreted under a formal behavioral model `M`, and let `S` denote a formal specification of permitted behaviors. A proof assistant verifies trace inclusion under `M`:

>

**`Traces_M(I) ⊆ Traces_M(S)`** *(written compactly as **`I ⊑ₘ S`**)*

This guarantees, relative to the proof-checker kernel and stated semantics of `M`, that every execution trace of `I` permitted by the model satisfies `S`. Crucially, `I ⊑ₘ S` is purely an internal consistency check between the blueprint and the model.

#### 2.2 Open-World Empirical Adequacy (`Adequate(S, E; P, D)`)

In real-world deployment, safety depends not on whether `I` matches `S` inside `M`, but on whether `S` is sufficient to support a bounded real-world safety claim `P`—covering both organismal containment (for example, escape frequency below `ε` per generation within a specified horizon) and non-replicating product safety (such as the absence of regulated toxin expression)—inside the actual physical operating domain `D`, given explicit environmental assumptions `E`. We define the admissible operating envelope `D_assumed` as the set of physical domains satisfying `E`:

>

**`D_assumed = { D | D ⊨ E }`**

We denote open-world adequacy as a claim-relative, evidence-bounded governance judgment rather than a decidable mathematical predicate:

>

**`Adequate(S, E; P, D)`**

Establishing justified assurance for `P` requires three distinct obligations:

1.

**Deductive Entailment (`S ∧ E ⊢ P`):** Inside the formal calculus (with `S ∧ E` non-vacuous), the specification and environmental assumptions jointly entail the safety property.
2.

**Empirical Environmental Satisfaction (`D ⊨ E`, supported by evidence `B`):** In physical reality, the actual operating domain `D` falls within `D_assumed`, supported by defeasible empirical evidence `Supported(E | B, D)` over the deployment horizon.
3.

**Model-to-World Correspondence:** Independent physical evidence must support that the synthesized implementation faithfully realizes the modeled behaviors of `I` within the declared operating envelope.

Note a critical logical distinction: violating an environmental assumption invalidates the conditional assurance argument, even though it does not automatically prove physical harm (`D ⊭ E ⇏ D ⊭ P`). Rather, even when `I ⊑ₘ S` and `S ∧ E ⊢ P` are proven with certainty relative to the kernel, **the resulting safety guarantee collapses** whenever `D ⊭ E` or physical implementation fidelity fails. In a governance setting, loss of justified assurance is itself sufficient grounds to withhold physical actuation.

>

**Illustrative Case 1 — Hypothetical Conventional Auxotrophy vs. Microbial Cross-Feeding:** Consider a hypothetical microbial strain engineered with a conventional metabolic auxotrophy requiring exogenous nutrient `X` to survive. A proof assistant verifies `I ⊑ₘ S` and `S ∧ E ⊢ P` under the assumption `E` = *“exogenous X and functional metabolic substitutes are absent outside the bioreactor.”* The mathematical proof is completely valid. However, if the strain enters a non-sterile soil or gut microcosm where neighboring microbes secrete cross-feeding metabolites that rescue growth, `D ⊭ E` holds. The theorem has not become false, but its physical applicability collapses—leaving containment unassured while the circuit persists.

**How the Two Claims Diverge:**

-

**Scope & Domain**

-

*Closed-Model Refinement (`I ⊑ₘ S`):* Formal behavioral model `M` over `D_assumed`.
-

*Open-World Adequacy (`Adequate(S, E; P, D)`):* Time-indexed physical and biological world `D_t`.

-

**Core Question**

-

*Closed-Model Refinement:* Does the design obey the model’s rules?
-

*Open-World Adequacy:* Does empirical evidence support `D ⊨ E` and implementation fidelity for `P`?

-

**Verification Method**

-

*Closed-Model Refinement:* Interactive theorem proving (Lean, Rocq).
-

*Open-World Adequacy:* Empirical assays, hazard screening, and runtime gating.

-

**Primary Failure Mode**

-

*Closed-Model Refinement:* Specification mismatch or internal logic bug.
-

*Open-World Adequacy:* Domain shift, evolution, and broken environmental assumptions (`D ⊭ E`).

### 3. Biological and Workflow Dynamics That Invalidate Modeling Assumptions (`D ⊭ E`)

While dynamic biological processes can be partially approximated in stochastic or differential models, the gap between `D_assumed` and physical reality `D` is structural rather than merely parametric. Six recurring dynamics routinely invalidate closed-world safety assumptions across both cellular and cell-free workflows:

1.

**Evolutionary Escape and Selection Pressure:** Containment circuits impose a metabolic burden. Point mutations, frameshifts, or transposon insertions that disrupt toxin or regulatory genes may confer a selective advantage under environmental stress or mutator phenotypes, increasing the probability of containment failure over successive generations (Stirling et al., 2017).
2.

**Horizontal Gene Transfer (HGT):** Conjugation, transformation, and transduction allow engineered constructs to move into wild-type microbial hosts whose regulatory machinery violates `E`, or allow wild-type genes to rescue disabled functions in the engineered strain.
3.

**Metabolic Cross-Feeding and Environmental Supplementation:** Conventional auxotrophic containment assumes missing essential metabolites are absent outside the bioreactor (`E`). In real ecosystems, neighboring microbes or host lysates frequently secrete cross-feeding metabolites that bypass conventional auxotrophies. While specialized synthetic dependencies—such as recoded organisms dependent on nonstandard amino acids (Mandell et al., 2015; Rovner et al., 2015)—substantially reduce environmental cross-feeding risk, they remain specialized containment strategies bounded by empirical escape rates rather than unconditional guarantees.
4.

**Non-Cellular Execution Pathways (Cell-Free TX-TL):** Cell-free transcription-translation (TX-TL) and PURE systems eliminate living host replication—rendering organism-survival containment proofs vacuously satisfied—while remaining capable of synthesizing functional protein toxins or catalytic enzymes directly on automated liquid handlers.
5.

**Compositional Emergence and Functional Homology Drift:** Individually benign genetic parts can assemble into hazardous metabolic pathways, while generative protein design tools can reformulate primary amino acid sequences to preserve a toxic catalytic fold. While patched screening tools robustly detect many reformulated fragments, accuracy drops off once sequence similarity falls below alignment thresholds (Wittmann et al., 2025; Wittmann et al., 2026).
6.

**Immunogenicity, Host Interaction, and Environmental Domain Shift:** *In vivo* or non-sterile contexts introduce complex immune responses and off-target signaling, while fluctuations in temperature, pH, osmolarity, or nutrient gradients alter gene expression noise and circuit thresholds outside the parameter bounds assumed in `S`.

### 4. Risk-Tiered Default-DENY Actuation Gates (`Γ`)

Because no static formal proof can discharge the empirical condition `D ⊨ E` in open biology, formal verification certificates must never be granted direct actuation authority over DNA synthesizers or automated wet-lab robotics. Instead, cyber-physical bio-design pipelines must interpose a **Risk-Tiered Default-DENY Actuation Gate (`Γ`)** at the hardware/API boundary between the AI design agent and physical instrumentation.

#### 4.1 Core Architectural Requirements

-

**Stateful Default-DENY Posture (Including Validation Experiments):** All wet-lab synthesis, physical validation, and execution requests default to `DENY` unless explicitly cleared across cumulative project, customer, and workflow histories `H_t`:

>

**`∀t, a : Dispatch(a, t) ⇒ Authorized(a, H_t, t)`** Permissions are monotonic-restrictive (histories can trigger escalation, never widen ambient privilege). Because open-world inclusion `D_requested ⊄ D_assumed` is undecidable in general, `Γ` enforces conservative syntactic and policy proxies—whitelisted chassis, declared cellular vs. cell-free execution contexts, bounded protocol parameters, and cumulative workflow-graph inspection to mitigate fragmented multi-part or split-order accumulation within its observable scope. Any out-of-envelope or high-uncertainty request is blocked automatically and escalated for independent human biosecurity review (independent of the design agent, model family, and requesting operator). Crucially, unresolved uncertainty never confers an exemption for physical validation: any physical validation assay is itself an actuation action subject to risk-tiered authorization under Gate `Γ`.

-

**Proof Verification, Hypothesis Cross-Checking, and Taxonomy-Anchored Exclusion Binding:** Gate `Γ` separates formal proof verification (checking that the submitted Lean/Rocq proof term validates against its stated theorem and axioms) from cryptographic integrity binding (binding artifact digests of the sequence, specification, manifest, and protocol). To prevent self-attestation loopholes, the mandatory **Exclusion Manifest** declares known exclusions against a fixed, versioned hazard and environment taxonomy maintained by an independent governance authority (covering HGT, mutation rate bounds `μ`, cross-feeding, cell-free execution, and *in vivo* deployment). Unknown or stale taxonomy versions default to `DENY`; manifest declarations can only narrow admissible scope; unlisted high-impact taxonomy categories default automatically to high-risk escalation; and positive claims that a dynamic was modeled (such as `"cross_feeding_modeled": true`) must cross-check against verified theorem hypotheses or be treated as unsupported.
-

**Decoupling Verification from Scoped Capability Tokens:** A valid proof certificate satisfies only one precondition (design hygiene); it does not grant an execution credential. Physical hardware actuation requires a separate, short-lived, single-use cryptographic capability token issued by `Γ`, bound to the specific sequence digest, protocol hash, and attested instrument endpoint, with immediate revocation if supporting evidence or policy changes.
-

**Workflow-Level Sequence, Functional, and Customer Screening:** Because formal proof validity evaluates specification conformance rather than real-world hazard, every workflow must pass independent, model-agnostic sequence and structure/function hazard screening alongside customer vetting—incorporating regular screening efficacy validation consistent with voluntary industry protocols such as the International Gene Synthesis Consortium (IGSC) Harmonized Screening Protocol v3.1 (2026). Recognizing that sequence-based screening tools face forward-looking limits when AI-redesigned functional proteins diverge below similarity thresholds (Wittmann et al., 2025; Wittmann et al., 2026), screening outputs act as bounded risk-reduction evidence rather than a standalone safety certificate, routing borderline functional uncertainty to gated, hazard-matched review under `Γ`.

>

**Illustrative Case 2 — Proof Accepted, Actuation Denied at Gate `Γ`:** An autonomous agent submits `POST /v1/actuate/synthesize_and_assay` containing a valid Lean proof certificate (`proof_digest: "0x9f8a..."`) for an auxotrophic containment circuit, an Exclusion Manifest pinned to taxonomy version `v2026.4` declaring `{ "execution_mode": "cellular_monoculture", "hgt_modeled": false, "cross_feeding_modeled": false }`, and a downstream protocol step specifying a non-sterile soil microcosm assay. Gate `Γ` verifies the Lean proof and taxonomy version (`PASS`), confirms artifact integrity (`PASS`), and clears workflow screening (`PASS`)—but flags a policy conflict between the declared model assumption `cross_feeding_modeled: false` and the requested open microcosm environment, returning `403 DENIED: OperatingEnvelopeViolation` without issuing a hardware capability token.

#### 4.2 Bounding the Oracle-Regress Problem and Mediation Trust Assumptions

Any independent authorization gate `Γ` is itself governed by its own formal specification `S_Γ` over a cyber-physical authorization action space `(E_Γ, P_Γ, D_Γ)`, meaning that verifying the gate does not confer biological omniscience:

>

**`Γ ⊑ S_Γ ⇏ Adequate(S_Γ, E_Γ; P_Γ, D_Γ)`**

Gate `Γ` remains fallible—subject to classifier blind spots, screening taxonomy lag, and external activity outside its visibility. Specifically, the stateful invariant `∀t, a : Dispatch(a, t) ⇒ Authorized(a, H_t, t)` holds only under three explicit mediation trust assumptions:

1.

**Hardware Attestation:** Instruments verify cryptographic capability tokens and reject unauthenticated or out-of-band execution commands.
2.

**Closed API Mediation:** Laboratory robotics cannot be invoked directly by design agents around the authorization boundary.
3.

**Cross-Provider Identity Binding:** Cumulative history checks span participating synthesis vendors within the governed federation.

Even within these bounds, decoupling proof from execution authority resolves the immediate governance failure by **shrinking the formal enforcement trusted computing base (TCB)** relative to a generative biological world-model—localizing trust to a smaller, auditable, conservative enforcement predicate backed by attested instrument logs and independent empirical audits.

### 5. Relation to Prior Art in Safety Engineering

While the application to AI bio-design, taxonomy-anchored exclusion manifests, and scoped wet-lab capability tokens addresses an emerging biosecurity challenge, the underlying logical structure builds directly on established pillars of systems safety:

-

**Zave and Jackson’s Adequacy Argument and Problem Frames (1997, 2001):** In requirements engineering, Zave and Jackson (1997) and Jackson (2001) established that proving a machine satisfies a specification is insufficient unless domain properties (`W`) and specifications (`S`) jointly entail real-world requirements (`R`): `S, W ⊢ R`. We adopt this separation directly for open-world biological environments where `D ⊭ E` collapses assurance.
-

**Rely-Guarantee and Compositional Contracts (Jones, 1983):** Rely-guarantee reasoning provides a foundational precedent for compositional assurance in which component guarantees are explicitly conditional on environmental assumptions—and cease to be justified by the contract whenever those assumptions are violated.
-

**Simplex Complexity Isolation and Systems-Theoretic Safety (Sha, 2001; Leveson, 2011):** In safety-critical aviation and robotics, Sha’s (2001) Simplex architecture isolates complex, high-performance controllers inside simpler, high-assurance monitors that enforce a recoverable safety envelope, while systems-theoretic safety engineering (Leveson, 2011) emphasizes enforcing hierarchical control constraints across socio-technical boundaries. Because physical biology lacks post-release runtime rollback, our architecture serves as a **pre-actuation adaptation** of Simplex complexity isolation—interposing conservative authorization boundaries prior to physical synthesis.

### 6. Conclusion and Scope Boundaries

Formal verification tools like Lean and Rocq offer valuable rigor for catching logical flaws in AI-generated biological circuits, but proving `I ⊑ₘ S` inside a closed model cannot discharge the empirical obligations `D ⊨ E` and physical implementation correspondence required for open-world biosafety (`Adequate(S, E; P, D)`). Treating mathematical proofs as sufficient authorization for automated wet-lab execution mistakes internal model consistency for real-world containment.

No authorization gate eliminates all biosecurity risk—particularly against well-resourced actors operating outside screened cloud-lab and commercial synthesis infrastructure, or residual uncertainties within automated screening tools. Within automated biological design pipelines, however, pairing formal verification with taxonomy-anchored, theorem-checked Exclusion Manifests, workflow-level sequence and functional screening, and risk-tiered default-`DENY` capability gates reduces the risk of physical actuation grounded in unvalidated model assumptions by requiring independent, policy-governed authorization.

### References

1.

Zave, P., & Jackson, M. (1997). Four dark corners of requirements engineering. *ACM Transactions on Software Engineering and Methodology (TOSEM)*, 6(1), 1–30.
2.

Jackson, M. (2001). *Problem Frames: Analysing and Structuring Software Development Problems*. Addison-Wesley.
3.

Sha, L. (2001). Using simplicity to control complexity. *IEEE Software*, 18(4), 20–28.
4.

Jones, C. B. (1983). Tentative steps toward a development method for interfering programs. *ACM Transactions on Programming Languages and Systems*, 5(4), 596–619.
5.

Fetzer, J. H. (1988). Program verification: The very idea. *Communications of the ACM*, 31(9), 1048–1063.
6.

Leveson, N. G. (2011). *Engineering a Safer World: Systems Thinking Applied to Safety*. MIT Press.
7.

Mandell, D. J., et al. (2015). Biocontainment of genetically modified organisms by synthetic protein design. *Nature*, 518(7537), 55–60.
8.

Rovner, A. J., et al. (2015). Recoded organisms engineered to depend on synthetic amino acids. *Nature*, 518(7537), 89–93.
9.

Stirling, F., et al. (2017). Rational design of evolutionarily stable microbial kill switches. *Molecular Cell*, 68(4), 686–697.
10.

International Gene Synthesis Consortium (IGSC). (2026). *Harmonized Screening Protocol v3.1* (June 1, 2026).
11.

Wittmann, B. J., et al. (2025). Strengthening nucleic acid biosecurity screening against generative protein design tools. *Science*, 390(6768), 82–87.
12.

Wittmann, B. J., et al. (2026). The limits of sequence-based biosecurity screening tools in the age of AI-assisted protein design. *Frontiers in Bioengineering and Biotechnology*, 14, 1858951.
