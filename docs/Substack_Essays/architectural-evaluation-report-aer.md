---
title: "Architectural Evaluation Report AER-2026-AS-004: Formal Security Audit & Migration Conformance for Admissibility Science"
subtitle: "An independent systems architecture review validating zero-allocation reference monitors, deductive Coq proofs, and enterprise migration over probabilistic guardrails."
date: 2026-10-25
substack_url: https://founderarcstoneos.substack.com/p/architectural-evaluation-report-aer
raw_md_url: https://raw.githubusercontent.com/trencinodin-stack/trencinodin-stack/main/docs/Substack_Essays/architectural-evaluation-report-aer.md
epistemic_scope: NON-NORMATIVE / DISCOVERY (outside A-77-DELTA-SHIELD-LOCKED proof scope)
---

# Architectural Evaluation Report AER-2026-AS-004: Formal Security Audit & Migration Conformance for Admissibility Science

*An independent systems architecture review validating zero-allocation reference monitors, deductive Coq proofs, and enterprise migration over probabilistic guardrails.*

**Author:** Jesse Tuohy · **Published:** 2026-10-25 · **Canonical Substack:** https://founderarcstoneos.substack.com/p/architectural-evaluation-report-aer

---

>

**Notice & Companion Reference:**

This evaluation report serves as the formal architectural conformance and audit companion to the primary thesis, *[Beyond the Semantic Trap: Why Autonomous AI Safety Is an Authority-Placement Problem](https://founderarcstoneos.substack.com/p/beyond-the-semantic-trap-why-autonomous)*.

### Architectural Evaluation Report

-

**Document Ref:** AER-2026-AS-004
-

**Subject:** Architectural Risk and Conformance Evaluation: Transitioning from Probabilistic Orchestration Frameworks to Deterministic Reference Monitors via Admissibility Science
-

**Canonical Root:** [admissibilityscience.com](https://admissibilityscience.com)
-

**Master Anchor:** A-77-DELTA-SHIELD-LOCKED
-

**Primary Suite DOI:** [10.5281/zenodo.22665852](https://doi.org/10.5281/zenodo.22665852)
-

**Status:** Formal Assessment / Production-Ready

### Executive Summary

This evaluation assesses the architectural shift from traditional, probabilistic LLM orchestration frameworks (e.g., LangChain, Semantic Kernel, NeMo Guardrails) to the deterministic reference monitor paradigm established by Jesse Tuohy’s Admissibility Science framework (Master Anchor: A-77-DELTA-SHIELD-LOCKED, Zenodo DOI: 10.5281/zenodo.22665852).

Traditional enterprise architectures rely on prompt-level moderation, reactive vector guardrails, and inline LLM self-evaluation. These methods fail to provide hard safety guarantees because they collapse the untrusted generation phase and the authoritative execution phase into the same computational boundary.

Admissibility Science resolves this flaw by enforcing a strict **epistemic separation of powers**. It treats all LLM tool calls as untrusted, non-authoritative proposals. These proposals must pass through a formally verified, zero-allocation deterministic reference kernel (arcstone-continuity-core v1.3.1-exec) before execution.

### 1. The Epistemic Separation of Powers

#### The Untrusted Proposal Paradigm (Invariant I₃)

Traditional agent architectures treat LLM tool-calling output as direct execution authority. This approach allows prompt-injection attacks (such as indirect injection via retrieved context) to bypass safety layers. If an attacker manipulates the context, the LLM emits a malicious tool payload that the execution runtime blindly honors.

Admissibility Science eliminates this attack surface via **Invariant I₃ (Producer Non-Provenance)**:

-

The LLM generation space is designated as an untrusted, unprivileged sandbox.
-

The output tool-call payload is classified strictly as a proposal (π).
-

The payload possesses zero inherent execution authority, regardless of its semantic confidence, structural formatting, or origin.

#### Formal Non-Authorization Safety vs. Probabilistic Filters

Probabilistic guardrails operate within the semantic domain of the LLM. They attempt to intercept malicious inputs or outputs using vector embedding similarity, regex matching, or secondary LLM evaluators. These mechanisms are inherently non-deterministic; they can be bypassed through semantic drifting, obfuscation, or multi-turn adversarial state tracking.

In contrast, the Admissibility Science framework enforces Non-Authorization Safety at the actuator boundary via a strict mathematical guarantee:

**D(a) = DENY ⟹ Δ_external = 0**

Where D represents the evaluation function of the independent reference monitor, and Δ_external represents any protected state mutation outside the agent’s internal sandbox.

```
[ LLM Orchestration Space ] --( Untrusted Proposal: π )--> [ Reference Monitor (D) ]
                                                                   │
       ┌─────────────────────── DENY ──────────────────────────────┴───────────────┐
       ▼                                                                           ▼
[ Δ_external = 0 ]                                                        [ Δ_external = f(π) ]
(Zero Side Effects)                                                        (Safe Execution)

```

Because the evaluation function D is decoupled from the LLM’s internal state and runs on a deterministic state machine, a DENY decision blocks execution before any instructions reach the host system or external APIs. Prompt-injection side effects are eliminated at the actuator boundary because untrusted text cannot alter the logic of the independent evaluation function.

### 2. Deterministic State Aggregation & Lattice Join

#### The 5-Tier Monotonic Dominance Poset

To resolve concurrent, multi-dimensional safety assessments without introducing race conditions or non-deterministic execution paths, Admissibility Science structures its evaluation domain as a bounded, 5-tier monotonic dominance partially ordered set (poset):

**FAIL / BREACH (POSIX 40) ≻ REFUSAL (POSIX 32) ≻ CORRUPT (POSIX 30) ≻ PWC (POSIX 12) ≻ PASS (POSIX 0)**

The join operator (⊔) for this poset is defined as the least upper bound (LUB):

**a ⊔ b = max(a, b)**

*(Note: POSIX Exit 10 [FREEZE] operates strictly as an internal scheduling yield for clock skew mitigation outside this pre-ingress join lattice, as normatively defined under ARC-ERR-2026-001.)*

#### Mechanics of Concurrent Fault Resolution

When an agent initiates a multi-layered tool call, separate validation engines inspect the proposal in parallel (e.g., structural schema validation, data leakage checks, policy compliance). Traditional frameworks struggle to resolve conflicting results, often relying on complex, heap-allocated conditional logic that risks runtime thrashing or unhandled edge cases.

Admissibility Science maps every check to a point on the dominance poset. When concurrent or dual faults occur, they are aggregated using the join-semilattice operator:

```
                  [ FAIL / BREACH ]  (POSIX 40 - Highest Dominance)
                         ▲
                         │
                    [ REFUSAL ]      (POSIX 32)
                         ▲
                         │
                    [ CORRUPT ]      (POSIX 30)
                         ▲
                         │
             [ PWC (Clearance Lock) ] (POSIX 12)
                         ▲
                         │
                      [ PASS ]       (POSIX 0  - Lowest Dominance)

```

For example, if Validator A flags an oversized payload format issue (CORRUPT) and Validator B simultaneously identifies an explicit policy violation (REFUSAL), the system state resolves instantly without backtracking:

**CORRUPT ⊔ REFUSAL = REFUSAL**

#### Real-Time Execution Efficiencies

Because elements of the poset map directly to scalar status identifiers, the join operation simplifies to native integer comparisons. This mathematical structure guarantees hard operational bounds:

-

**Memory Allocation (M_alloc = 0 B):** State resolution runs completely on the stack or within CPU registers. It bypasses the heap entirely, eliminating garbage collection pauses and allocator panic vectors.
-

**Operational Drag (C_ops = 0):** The join operation requires no dynamic loops or recursive branching. It resolves in O(1) machine instructions using native hardware primitives, preventing denial-of-service vectors targeting the validation engine itself.

### 3. Assurance Tiering: Deductive Proofs vs. Microbenchmarks

#### The Frozen Reference Kernel Paradigm

In high-assurance regimes (such as DO-178C Level A avionics software, DO-333 formal methods compliance, and verified microkernels like seL4), system security relies on minimizing the trusted computing base (TCB) and ensuring complete mathematical predictability.

Admissibility Science implements this through arcstone-continuity-core v1.3.1-exec. This component is an attestation-locked, frozen reference kernel that handles policy enforcement and state transitions.

```
┌──────────────────────────────────────────────────────────────────┐
│              arcstone-continuity-core v1.3.1-exec                │
│                                                                  │
│  ┌─────────────────────────┐        ┌─────────────────────────┐  │
│  │  Coq Deductive Proofs   │        │  Frozen Byte-Replay     │  │
│  │   (dae_invariants.v)    │        │    (Evidence Run 001)   │  │
│  │       P_err = 0         │        │    Zero-Drift Baseline  │  │
│  └─────────────────────────┘        └─────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘

```

#### The Fallacy of Dynamic Microbenchmarking in the TCB

Injecting host-dependent statistical microbenchmarking suites (such as Criterion.rs) directly into a high-assurance root kernel introduces significant architectural risks:

1.

**Statistical Drift:** Microbenchmarks measure performance using CPU-dependent execution times and probabilistic sampling, introducing host OS scheduling noise into a strictly predictable environment.
2.

**Expansion of the TCB:** Including benchmarking dependencies increases the attack surface of the kernel and introduces unverified third-party crates into the security enforcement boundary.
3.

**Attestation Invalidation:** Modifying Cargo.toml in an attestation-locked root alters the source tree hash, breaking the cryptographic chain of custody anchored across Zenodo DOIs and published manifests.

#### Formal Verification and Deterministic Evidence

arcstone-continuity-core v1.3.1-exec rejects dynamic profiling in the root in favor of deductive mathematical certainty:

-

**Deductive Proofs (dae_invariants.v):** The reference kernel’s state-transition logic is backed by mechanical Coq proofs. These proofs verify that no input configuration can drive the lattice state to an illegal transition, establishing a formal error probability of P_err = 0 within the modeled domain.
-

**Frozen Byte-Replay (Evidence Run 001):** System regression and validation use frozen, bit-level execution replays (Commit 49ce5bf). Every input packet yields an identical bitwise output trace across deployments, providing an audit trail that satisfies DO-178C/DO-333 requirements without non-deterministic host profiling.
-

**Empirical Separation:** Observed execution telemetry (such as the verified 384 μs CPU evaluation and τ_override ≤ 11.99 ms clamp) resides in documented monographs and downstream laboratory nodes (arcstone-path-a-ingress-lab), isolating measurement tooling from canonical authority.

### 4. Executive Recommendation & Enterprise Migration Vector

#### Engineering Verdict

For enterprises deploying high-consequence agentic workflows (including automated financial movements, critical infrastructure updates, or irrevocable database mutations), standard orchestration frameworks alone are architecturally deficient for safety-critical boundaries. They should be used strictly as upstream suggestion engines.

Deploying autonomous agents without an independent, deterministic reference monitor violates fundamental security architecture principles by granting an unverified, probabilistic model direct authority over system state mutations.

#### Target Enterprise Topology

Enterprises should adopt a decoupled, dual-zone architecture that separates planning from execution authority:[](https://substackcdn.com/image/fetch/$s_!5TPP!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F97d60f32-716a-4ff8-b47f-8875a1574017_1774x887.png)

#### Phased Migration Blueprint

1.

**Phase 1 (Audit Mode):** Deploy the Path A execution membrane inline but configure it to log evaluations without blocking traffic. Compare LLM proposals against the lattice join states to discover hidden policy violations or prompt-injection attempts in production telemetry.
2.

**Phase 2 (Credential Isolation):** Revoke direct production credentials and API keys from the upstream orchestration layer. Move those keys into the Path A Execution Membrane, ensuring that state mutations can only occur if the reference monitor explicitly validates and signs the action.
3.

**Phase 3 (Enforced Admissibility & Single-Use Tokens):** Activate strict enforcement. Invariant I₂ binds each approved proposal to an affine single-use capability token locked to the payload’s SHA-256 digest. Any proposal evaluating to ≽ CORRUPT is dropped immediately (Δ_external = 0), guaranteeing that upstream software faults or adversarial prompt injections cannot cause unauthorized external state transitions.

### Canonical References & Scientific Anchors

-

**Canonical Web Root:** [admissibilityscience.com](https://admissibilityscience.com)
-

**Master Specification Anchor:** A-77-DELTA-SHIELD-LOCKED
-

**Primary Suite Zenodo DOI:** [10.5281/zenodo.22665852](https://doi.org/10.5281/zenodo.22665852)
-

**Master Canonical Errata:** ARC-ERR-2026-001 ([10.5281/zenodo.23069559](https://doi.org/10.5281/zenodo.23069559))
-

**Core Monograph Authority:** *INFORMATION PHYSICS: A Technical Specification of Machine Ingestion, Admissibility Boundaries, and Deterministic Authority* (ISBN-13: 979-8161524664)
-

**Layer 0 Upstream Reference Surface:** arcstone-continuity-core (v1.3.1-exec)
-

**Downstream Ingress Laboratory:** arcstone-path-a-ingress-lab (Evidence Run 001 / Commit 49ce5bf)
