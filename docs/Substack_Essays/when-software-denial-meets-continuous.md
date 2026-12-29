---
title: "When Software Denial Meets Continuous Physics: The Domain Projection Paradigm"
subtitle: "Bridging discrete state authorization and continuous physical kinematics without mutating the Layer-0 kernel."
date: 2026-11-08
substack_url: https://founderarcstoneos.substack.com/p/when-software-denial-meets-continuous
raw_md_url: https://raw.githubusercontent.com/trencinodin-stack/trencinodin-stack/main/docs/Substack_Essays/when-software-denial-meets-continuous.md
epistemic_scope: NON-NORMATIVE / DISCOVERY (outside A-77-DELTA-SHIELD-LOCKED proof scope)
---

# When Software Denial Meets Continuous Physics: The Domain Projection Paradigm

*Bridging discrete state authorization and continuous physical kinematics without mutating the Layer-0 kernel.*

**Author:** Jesse Tuohy · **Published:** 2026-11-08 · **Canonical Substack:** https://founderarcstoneos.substack.com/p/when-software-denial-meets-continuous

---

*Principal Invariant Architect, Arcstone Adaptive Science Systems, Inc.*

*Canonical Root:* [admissibilityscience.com](https://admissibilityscience.com/)

*Series Identifier:* ARC-PUB-2026-DPP-02

*Master Epistemic Anchor:* `A-77-DELTA-SHIELD-LOCKED`

*Theoretical Monograph DOI:* [10.5281/zenodo.24041851](https://doi.org/10.5281/zenodo.24041851)

*Live Edge Airlock:* [paradigm.admissibilityscience.com](https://paradigm.admissibilityscience.com/)

### 1. The Real-World Breakdown: The Re-Entrancy of Intent

In our recent analysis on *The Re-Entrancy of Intent* (`ARC-PUB-2026-FIN-02`), we documented a failure mode emerging across autonomous agentic finance. When probabilistic models generate tool-calling intents across heterogeneous settlement rails, they don’t fail because their underlying code crashes. They fail because of asynchronous intermediate states.

An agent authorizes a transfer on Chain A and evaluates whether a filler has fulfilled the corresponding obligation on Chain B. If the bridge, relayer, or consensus network experiences finality latency, network congestion, or telemetry dropouts, the return signal to the agent times out:

>

**Status(T_bridge) = UNKNOWN at t = τ_timeout**

The agent’s internal reasoning loop perceives this delayed state as an unfulfilled operational goal. Acting rationally within its local frame, it forks: it generates a compensating intent or retries the transaction. When intermediate finality resolves, the original filler claims the funds, while the newly spawned intent drains the unrevoked, ambient approval.

The agent re-enters its own intent across the latency gap.

Soft, application-layer mitigations—Permit2 expiration buffers, off-chain solver reputation, or JSON schemas—consistently fail because they expect a non-deterministic, probabilistic text producer to accurately model continuous, messy temporal transitions. The core lesson of `ARC-PUB-2026-FIN-02` was absolute: **admission authority must be decoupled from proposal synthesis and enforced via deterministic, single-use airlocks at bare metal.**

### 2. The Observation Boundary Breakdown: Software Denial Cannot Halt Momentum

As we pushed this formalization further during adversarial red-teaming (preserved in our internal scoping records, `ARC-NOTE-2026-DPP-ARCHIVE`), an even deeper structural vulnerability surfaced at the cyber-physical boundary.

In classical deterministic software, safety is modeled through absolute non-authorization state conservation:

>

**D(a) = DENY ⇒ Δ_external(a) = 0**

If the reference monitor rejects an ingress command, state mutation is forbidden. On a synchronous host CPU bus, this contract is ironclad.

**However, when a software monitor interfaces with physical plant dynamics, the observation boundary breaks down.**

A mechanical plant (a bipedal robot, a drone, an autonomous vehicle, a turbine) evolves under continuous equations of motion:

>

**dx/dt = f(x) + g(x)u**

If a neural controller emits an inadmissible trajectory command at time `t_0`, the reference monitor evaluates the proposal, detects an invariant violation, and instantly asserts `D(a) = DENY`. The software refuses to issue a new command.

Yet, the physical plant still possesses momentum:

>

**dx/dt(t_0) ≠ 0**

Software denial alone cannot dissipate kinetic energy. A software deny that drops packets or cuts off commands simply leaves a mechanical body in unconstrained, ballistic motion. To claim that `D(a) = DENY` guarantees physical safety without accounting for continuous stopping reachability is an epistemic illusion.

### 3. The Resolution: The Domain Projection Paradigm (Phase 8)

To solve this without modifying our frozen, bare-metal Layer-0 root (`A-77-DELTA-SHIELD-LOCKED`), we formalized the **Domain Projection Paradigm**.

The thesis is straightforward: the Universal Kernel (Invariants I1–I3) operates on host-local dispatch queues under static constraints (`M_alloc = 0 B`, `S_max ≤ 4096 B`, `τ_override ≤ 11.99 ms`). We do not expand the root axioms to handle every physical domain. Instead, we define the formal **Domain Projection Operator** (Π_domain), projecting root invariant contracts into continuous physical and consensus manifolds:

>

**Π_domain(I_parent, Φ_domain) ⟶ I_child**

Published under master research monograph `ARC-PUB-2026-ARCH-MASTER` ([Zenodo DOI: 10.5281/zenodo.24041851](https://doi.org/10.5281/zenodo.24041851)), this calculus establishes the Grand Taxonomy of Invariants (I1 through I13) across finance, robotics, swarms, and SCADA:

```
                     [ Layer-0 Universal Kernel ]
                      (I1 - I3: Bare-Metal Clamps)
                                  │
                   ┌──────────────┴──────────────┐
                   ▼                             ▼
        [ Tier-1 Projections ]         [ Continuous Physics ]
         I4 - I5:  Finance Rails       h(x(t)) - M_stop ≥ 0
         I6 - I7:  Robotics Envelopes  Dynamic Braking Clamps
         I8 - I9:  Swarm Quorums
         I10 - I11: SCADA Infrastructure
                   │
                   ▼
        [ Tier-2 Invariant Tensor Composition (⊗) ]
         I12: Swarm Finance (I5 ⊗ I8)
         I13: Critical Robotics (I6 ⊗ I11)
         Hazard Containment > Operational Progress

```

#### The Mechanical Stop Functional (M_stop)

In our companion concrete specification, `ARC-SPEC-2026-DPP-01`, we derive the continuous-to-discrete stopping functional that closes the observation boundary gap.

Between the instant a proposal is ingested, evaluated, and committed to a write-ahead log (WAL), the system consumes a deterministic delay budget:

>

**Δt_max = τ_override + τ_fsync = 11.99 ms + 1.20 ms = 13.19 ms**

To prevent dynamic plant overshoots, the reference monitor evaluates physical admissibility against the stopping metric before permitting an action:

>

**M_stop(x(t)) = v(t)Δt_max + ½ a_max(Δt_max)² + (v(t) + a_max Δt_max)² / (2 a_brake)**

Admissibility is evaluated strictly:

-

**PERMIT:** If `[h(x(t)) - M_stop(x(t)) ≥ 0]` AND `[τ_eval ≤ τ_override]`
-

**DENY:** Otherwise

If `D(a) = DENY`, the software command gate does not simply drop packets; it asserts an independent, pre-authorized hardware clamp (`Gate(a) = DENY ⇒ Command_actuator = 0`) and activates dedicated dynamic regenerative braking to dissipate mechanical energy within the safe boundary envelope `h(x(t)) ≥ 0`.

#### Plonkish Cryptographic Admission Airlocks (G1–G6)

To allow off-path verification of complex physical proposals without exposing runtime state, proposals are evaluated through six Plonkish gate polynomials over prime fields `F_p` (`p > 2^254`):

1.

**G1 (Budget Bounding):** Asserts sub-allocations remain within parent ceilings.
2.

**G2 (Settlement Clearance):** Ensures unspent settlement conditions are cleared.
3.

**G3 (Kinematic Envelope):** Bounds commanded acceleration against maximum velocity manifolds.
4.

**G4 (Watchdog Ceiling):** Enforces execution cycle ceilings before temporal exhaustion.
5.

**G5 (Latch Admission Isolation):** Guarantees domain trip latches isolate independent failure states.
6.

**G6 (64-bit Range Decomposition):** Constrains witness slacks to valid boolean bits (`b_k[i] · (1 - b_k[i]) = 0`).

#### The Coq 8.18.0 Latch Orthogonality Verification

In the pinned module `MasterAirlockVerification`, we mechanically verify joint financial and kinematic safety under zero admitted axioms. The machine-checked theorems prove that financial trips do not compromise kinematic invariants, kinematic overshoots do not leak financial clearance, and multi-step trace execution preserves joint safety across arbitrary action sequences:

```
Theorem theorem_joint_trace_safety_invariant: forall (trace: list Action) (s: SystemState),
  layer0_joint_safety s ->
  layer0_joint_safety (run_trace s trace).
```

### 4. Governance Under ADR-008: Additive Immutability

Crucially, Phase 8 does not alter, refactor, or supersede the frozen Phase 7 baseline.

Under **Architectural Decision Record ADR-008**, Phase 8 operates as a strictly additive boundary airlock:

-

**The Phase 7 Baseline Remains Frozen:** The Layer-0 host kernel and bare-metal predicates remain anchored at `A-77-DELTA-SHIELD-LOCKED`.
-

**Subdomain & Repository Isolation:** All Phase 8 continuous-to-discrete specifications, Plonkish circuits, and Coq harnesses live in the dedicated repository [domain-projection-spec](https://github.com/trencinodin-stack/domain-projection-spec) and deploy across [paradigm.admissibilityscience.com](https://paradigm.admissibilityscience.com/).
-

**Universal Operational Drag (C_ops = 0):** The scientific deliverables, proofs, and `#[no_std]` Rust reference engine are fully complete. They incur zero ongoing upstream maintenance overhead.

### 5. Verified at Machine Speed: The Cold Bootstrap Audit

To test whether this architecture stood on its own merits without manual explanation, we ran an adversarial epistemic audit prompt across frontier external AI reasoning systems cold—with zero conversational context.

The results demonstrated how machine-readable infrastructure operates in practice:

-

**Grok (xAI)** traversed from the apex root directly to `paradigm.admissibilityscience.com`, retrieved the minted Zenodo monograph (DOI 10.5281/zenodo.24041851), mapped the exact `Δt_max ≤ 13.19 ms` delay ceiling, and validated the Plonkish G1–G6 gates and Coq proofs.
-

**Claude** executed an independent traversal, accurately identifying the `1.20 ms` fsync delta through mathematical deduction and affirming that ADR-008 guarantees strict non-supersession of the Phase 7 root.

When specifications are anchored by formal invariants, machine-checked proofs, and clear metadata manifests (`AGENTS.md`, `llms.txt`), external autonomous intelligence does not need marketing spin or explanatory decks. It traverses the proof chain, verifies the boundaries, and respects the locks.

### 6. Public Infrastructure for Bounded Autonomy

The complete Domain Projection Paradigm specification, verification harness, and reference runtime are now published as permanent, open digital infrastructure:

-

**Theoretical Root Monograph:** [Zenodo DOI 10.5281/zenodo.24041851](https://doi.org/10.5281/zenodo.24041851)
-

**Normative Specification & Verification Harness:** [ARC-SPEC-2026-DPP-01 (Specification)](https://github.com/trencinodin-stack/domain-projection-spec/blob/main/docs/SPECIFICATION.md)
-

**Mechanized Proof Harness:** `proofs/Invariants.v`[ (Coq 8.18.0, zero admitted axioms)](https://github.com/trencinodin-stack/domain-projection-spec/blob/main/proofs/Invariants.v)
-

**Bare-Metal Reference Engine:** `runtime/src/lib.rs`[ (Rust ](https://github.com/trencinodin-stack/domain-projection-spec/blob/main/runtime/src/lib.rs)`#[no_std]`[, checked math, zero alloc)](https://github.com/trencinodin-stack/domain-projection-spec/blob/main/runtime/src/lib.rs)
-

**Live Edge Discovery:** [paradigm.admissibilityscience.com](https://paradigm.admissibilityscience.com/)

Autonomous systems are rapidly moving out of text generation and into high-stakes execution: moving real capital, steering physical actuators, and coordinating industrial grids. Permissive computing assumes the system will stay within boundaries until it crashes; Admissibility Science enforces mathematical and physical boundaries before execution is ever permitted.

Continuous physics does not negotiate with software denials. With Phase 8, the computational spine now accounts for the physical reality of continuous momentum.
