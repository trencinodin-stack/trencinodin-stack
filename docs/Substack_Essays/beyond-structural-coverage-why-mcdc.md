---
title: "Beyond Structural Coverage: Why MC/DC Alone Does Not Establish Learned-Control Safety"
subtitle: "Caging Frozen Learned Planners Behind Formally Refined Continuous-to-Discrete Safety Membranes"
date: 2026-11-16
substack_url: https://founderarcstoneos.substack.com/p/beyond-structural-coverage-why-mcdc
raw_md_url: https://raw.githubusercontent.com/trencinodin-stack/trencinodin-stack/main/docs/Substack_Essays/beyond-structural-coverage-why-mcdc.md
epistemic_scope: NON-NORMATIVE / DISCOVERY (outside A-77-DELTA-SHIELD-LOCKED proof scope)
---

# Beyond Structural Coverage: Why MC/DC Alone Does Not Establish Learned-Control Safety

*Caging Frozen Learned Planners Behind Formally Refined Continuous-to-Discrete Safety Membranes*

**Author:** Jesse Tuohy · **Published:** 2026-11-16 · **Canonical Substack:** https://founderarcstoneos.substack.com/p/beyond-structural-coverage-why-mcdc

---

*Founder & Principal Invariant Architect, Arcstone Adaptive Science Systems, Inc.*

*Canonical Edge Root:* [paradigm.admissibilityscience.com](https://paradigm.admissibilityscience.com/) | [admissibilityscience.com](https://admissibilityscience.com/)

*Epistemic Anchor:* `A-77-DELTA-SHIELD-LOCKED`

*Supporting Specifications:* `ARC-SPEC-2026-DPP-01` ([10.5281/zenodo.24041851](https://doi.org/10.5281/zenodo.24041851)) | `ARC-MONO-2026-REFINEMENT-01`

*Governance & Reference Implementations:* `ADR-008` & `ADR-009` | `domain-projection-spec` (`v0.1.0`) | `arcstone-triad-system` (`v1.2.0-hardened`)

>

**Architectural Context:** This essay belongs to the downstream narrative synthesis series translating the **Arcstone Computational Spine (ACS)** into cyber-physical and safety-critical engineering architecture. It does not modify, supersede, or expand the claims of the frozen Layer 0–2 specifications. For the continuous-to-discrete projection specification and rational Bellman-Gronwall reachability certificates, see `ARC-SPEC-2026-DPP-01` (`domain-projection-spec`) and `ADR-009`. For bare-metal runtime enforcement and hardware Command MUX interlocks, see `arcstone-triad-system`.

### 1. Structural Coverage Is Not a Behavioral Envelope

RTCA DO-178C, ARP4754A, ARP4761, and DO-333 (the Formal Methods Supplement) form the assurance backbone of modern airborne software. None of these standards is broken within its intended domain. Rather, contemporary safety discourse frequently commits **Authority Substitution**: promoting structural implementation evidence—such as Modified Condition/Decision Coverage (MC/DC)—into evidence that a learned controller will remain inside a safe physical envelope across continuous operational states.

Structural coverage supports implementation assurance for the software executing an inference engine, verifying that branches and conditions in the underlying code execute as specified. It does not, by itself, establish that a frozen learned policy satisfies closed-loop behavioral safety requirements across unenumerated continuous state trajectories.

This architectural distinction sits squarely within the lineage of **Lui Sha’s Simplex Architecture** and **ASTM F3269-21 (Standard Practice for Methods to Safely Bound Flight Behavior of Unmanned Aircraft Systems Containing Complex Functions)**. Rather than attempting the intractable task of deriving complete requirements-based structural coverage over high-dimensional neural weights, runtime assurance isolates the complex planner behind an independent, high-assurance monitor and switching boundary.

### 2. Sampled-Data Staleness and Bellman-Gronwall Reachability Margins

In cyber-physical systems, software validation alone cannot secure physical actuation because continuous physics evolves between discrete observation and actuation instants. Sensor noise, actuator lag, sample-and-hold staleness, and asynchronous telemetry dropouts erode safety margins during the finite delay window between state measurement and physical response. A command that appears admissible against a sensor snapshot at `t₀` can drive the physical plant past a stability or collision boundary by the time actuation takes effect at `t₀ + Δt`.

Within the **Phase 8 Domain Projection Paradigm** (`ARC-SPEC-2026-DPP-01` / `ADR-009`), Arcstone addresses this continuous-to-discrete boundary through bounded, allocation-free invariant projection:

-

**Plonkish Discrete Projection (**`G1–G6`**):** Continuous sensor telemetry is projected onto discrete deterministic predicates via Plonkish 64-bit boolean decomposition gates (`G1–G6`), avoiding runtime floating-point drift on the critical gating path.
-

**Rational Bellman-Gronwall Certificates (**`γ ∈ ℚ`**):** Under documented plant dynamics and bounded sensor-noise assumptions, precomputed offline rational Gronwall witnesses (`γ ∈ ℚ`) conservatively bound trajectory divergence, sample-and-hold staleness, and telemetry dropouts across Arcstone’s specified evaluation and disengagement timing envelopes.
-

**Explicitly Scoped Timing Envelopes:** Within the Phase 8 specification’s documented substrate assumptions, runtime admission evaluation completes within `τ_eval ≤ 10.00 ms`, override actuation triggers within `τ_override ≤ 11.99 ms`, mechanical disengagement bounds within `Δt_max ≤ 13.19 ms` (incorporating `1.20 ms` fsync latency), and end-to-end bounded cycle execution within `T_total ≤ 16.50 ms`.

### 3. Offline Refinement and Substrate-Specific Fallback Semantics

To ensure deterministic execution without runtime verification bottlenecks, the Phase 8 gate separates formal proof construction from live boundary evaluation:

-

**Offline Proof Airlock (**`C_ops = 0`**, **`M_alloc = 0`**):** Formal verification drag (`C_ops > 0`) is absorbed entirely offline via Charon LLBC extraction, Aeneas Coq 8.18.0 functional translation, and empty-axiom forward simulation proofs (`Rust_Impl ⊑ Coq_Spec`, `Print Assumptions == ∅`). The resulting admission kernel compiles to freestanding `thumbv7em-none-eabihf` targets with zero dynamic heap allocation (`M_alloc = 0`) and zero live formal proof search (`C_ops = 0`) on the runtime execution path.
-

**Strict Command-Epoch Lease Semantics (**`I2`**):** In high-rate continuous control, Invariant `I2` is preserved strictly: time-bounded command-epoch leases govern bounded control episodes without granting unbounded multi-action producer authority.
-

**Mechanical Stop (**`M_stop`**) vs. Fail-Operational Recovery (**`I1`**):** Denial semantics must respect physical plant reality. In ground robotics and industrial automation (`arcstone-triad-system`), `D(a) = DENY` blocks the untrusted proposal and transfers control via SROS2/eBPF and hardware Command MUX adapters to a formally verified mechanical stop barrier (`M_stop`). In fail-operational aviation regimes—where halting mid-air is unsafe—denial blocks the unverified command and hands actuation authority to a separately assured recovery function (maintaining a clear engineering distinction between formally verified implementation artifacts and regulator-certified aircraft installations).

### 4. Live 2026 Regulatory Friction: EASA Proposed Issue 03 and ForMuLA

Regulatory frameworks in 2026 are actively codifying the exact boundary between learned policy generation and independent runtime oversight:

-

**EASA AI Concept Paper (Proposed Issue 03, June 3, 2026):** EASA’s consultation paper extends technical guidance to Level 3 advanced automation while explicitly restricting scope to **frozen learned models** (excluding online learning during operation), applying technology-specific Design Assurance Level ceilings (such as IDAL C for supervised and reinforcement learning versus IDAL D for unsupervised or large off-the-shelf models), and proposing functionally and technologically independent operational oversight mechanisms.
-

**Formal Methods for Learning Assurance (**`EASA ForMuLA`** / **`DO-333`**):** Parallel formal-methods initiatives recognize that while neural weights resist classical branch-coverage arguments, deterministic safety envelopes, switching logic, and sampled-data delay margins around frozen learned planners are prime candidates for formal verification.

### 5. Conclusion: Certify the Membrane, Not the Weights

Structural code coverage remains indispensable for deterministic airborne software, but it cannot be stretched into a behavioral guarantee for learned control policies. As aviation and robotics integrate frozen neural planners into consequential physical loops, safety depends on architectural separation: keep the learned planner unprivileged, bound continuous sensor-to-actuator drift with rational reachability margins, refine the discrete admission membrane offline (`C_ops = 0`, `M_alloc = 0`), and route every denied command into a separately assured physical fallback.
