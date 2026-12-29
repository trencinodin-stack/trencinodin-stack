---
title: "Human-at-the-Genesis"
subtitle: "How Deterministic Gatekeepers Protect Human Agency in the AI Era"
date: 2026-11-26
substack_url: https://founderarcstoneos.substack.com/p/human-at-the-genesis
raw_md_url: https://raw.githubusercontent.com/trencinodin-stack/trencinodin-stack/main/docs/Substack_Essays/human-at-the-genesis.md
epistemic_scope: NON-NORMATIVE / DISCOVERY (outside A-77-DELTA-SHIELD-LOCKED proof scope)
---

# Human-at-the-Genesis

*How Deterministic Gatekeepers Protect Human Agency in the AI Era*

**Author:** Jesse Tuohy · **Published:** 2026-11-26 · **Canonical Substack:** https://founderarcstoneos.substack.com/p/human-at-the-genesis

---

>

Author’s Note: This essay is an expository overview of the Arcstone Computational Spine and the Specification-Genesis Boundary. The linked repositories, Coq proofs, and machine-readable contracts contain the formal definitions and exact scope of the system’s guarantees.

Two anxieties dominate public discussion of advanced artificial intelligence. One is losing control: machines act faster and more unpredictably than any person can monitor. The other is losing authorship: algorithms quietly come to define our rules, values, and priorities.

For years, a prominent approach to AI safety has tried to solve both problems by teaching the model itself to internalize human values. Yet internal alignment alone does not create an independent boundary between what a model proposes and what a system is authorized to execute—putting humans and machines on a collision course as machines operate at speeds no human can match.

When oversight relies on keeping a **“human in the loop”** to approve individual AI actions at machine speed, the loop can break. Humans fatigue, fall behind, and become rubber stamps. Worse, when organizations let AI models draft their own safety rules and verify their own compliance, a passing test suite or formal proof starts to look like legitimate human approval when no human actually decided anything. Call this **Genesis Laundering**: a machine-originated rulebook washed clean by the rigor of its verification.

A different architecture changes the division of labor. Instead of asking humans to approve every machine decision, it places human authority at the origin—the **genesis**—of the rules that govern those decisions: humans define and authorize the boundaries; machines enforce them.

### Separating Proposal from Permission

Rather than trying to make a massive, probabilistic neural network perfectly aligned, we can place a small, deterministic, formally verified gatekeeper at the execution boundary. The AI model can propose an action, but it cannot grant itself permission to execute it.

To keep this reference monitor tractable and exhaustively analyzable, the reference architecture enforces strict bare-metal bounds:

-

Constant-time evaluation (O(1)) with zero dynamic heap allocation (M_alloc = 0)
-

A 4 KB static memory ceiling (S_max ≤ 4096 B)
-

A bounded temporal override ceiling under 12 milliseconds (τ_override ≤ 11.99 ms)
-

Zero operational drag (C_ops = 0)

Its core safety invariant is simple:

>

**D(a) = DENY ⇒ Δ_external(a) = 0**

In plain English: within the governed execution boundary, if the gatekeeper denies an action, external state mutation is strictly zero.

Offloading runtime enforcement to a machine gatekeeper does not make human oversight obsolete. Properly scoped, it protects human authority by separating the power to define the rules from the ability to propose actions under them.

In formal verification, there are two fundamentally different questions:

1.

**Does the code follow the written rulebook?** Formal verification can answer this through **Deductive Refinement** (I ⊑ S), proving that an implementation (I) conforms to a formal specification (S).
2.

**Does that rulebook actually capture real-world human intent?** This is **Semantic Adequacy** (S ≈ R, where R represents real-world intent), and no mathematical proof can settle it on its own, because human intent lives outside the formal system.

The gatekeeper remains fast and decidable only because its language is deliberately narrow. The open-ended semantic question—*what actually matters to human flourishing, safety, and ethics?*—remains an explicit responsibility of human governance.

### From “Human-in-the-Loop” to “Human-at-the-Genesis”

A human in the loop is a bouncer checking every ID at the door. A **Human-at-the-Genesis** writes and authorizes the guest list before any action runs, and the door enforces it deterministically.

When machines take over mechanical enforcement at millisecond speed, humans are freed from micromanaging routine decisions and elevated to a higher level of governance:

**Model 1: Human-in-the-Loop (Action-by-Action Oversight)**

-

**Core Mechanism:** Humans manually approve individual AI outputs one by one, leading to cognitive fatigue and rubber-stamping at scale.
-

**Decision Speed:** Humans are forced to compete with systems operating in milliseconds.
-

**Accountability:** Diffused accountability—when an autonomous system fails, responsibility disappears behind *“the algorithm decided.”*

**Model 2: Human-at-the-Genesis (Boundary-Level Governance)**

-

**Core Mechanism:** Humans author, authorize, and periodically revise overarching safety boundaries (S), and the machine enforces them every time.
-

**Decision Speed:** Governance proceeds at human speed—people focus on deliberate questions of law, ethics, edge cases, and trade-offs while machines handle runtime execution.
-

**Accountability:** Explicit intent ownership—a cryptographic hash (spec_digest) pins the exact specification bytes in force, while recorded human sign-off (with LLM_ATTESTOR_DISALLOWED barring an AI model from standing in) ties that specification to an accountable human witness.

Consider how this works on an institutional payment rail or a regional energy grid. Under action-by-action oversight, an operator watches hundreds of automated proposals per minute, clicking “approve” until attention breaks down. Under **Human-at-the-Genesis**, the operator no longer races the clock on routine proposals. Instead, domain experts, legal counsel, and engineers deliberate at human speed to define non-negotiable operating limits—maximum capital exposure per settlement window, voltage thresholds, or mandatory circuit-breaker triggers. Those boundaries are cryptographically pinned (spec_digest) to a bare-metal execution boundary. The AI remains free to optimize inside those walls, while any action outside them that passes through the gatekeeper is denied before it can take effect.

### What the Gatekeeper Cannot Decide

A skeptical AI safety researcher or legal scholar will raise an immediate, legitimate objection: *doesn’t this simply relocate the hard problem from runtime approval to specification authorship?*

Yes—and the architecture is designed around acknowledging that limit rather than hiding it. A deterministic gatekeeper cannot make an incomplete or flawed specification correct, nor can messy human values be fully compressed into a narrow, decidable rulebook. If humans write a bad rule, the gatekeeper will enforce that bad rule faithfully. Similarly, a capable optimizer can satisfy the literal syntax of a rulebook while violating its intended spirit—a classic Goodhart failure—and if the world changes while the rulebook stays frozen, a specification that was adequate yesterday can drift out of step with reality today.

**Human-at-the-Genesis** does not eliminate the need for ongoing human oversight; it changes where primary authority resides. Instead of continuous action approval, governance shifts to **continuous specification stewardship**:

-

**Explicit Failure Location:** Specification-level failures move out of opaque neural network weights and into a written, versioned, inspectable rulebook that people can audit, contest, and answer for.
-

**Fail-Closed Governance:** Actions that fall outside the narrow rules the gatekeeper can verify are denied by default within the governed boundary, halting execution and leaving unresolved edge cases to human judgment rather than probabilistic improvisation.
-

**Substantive Revision:** The same human attestation process that creates a specification must govern its scheduled review and revision—requiring substantive evaluation of real-world outcomes rather than procedural rubber-stamping.

### Why This Changes the Governance Conversation

Encoding the Specification-Genesis Boundary as an enforceable technical contract establishes where responsibility for the rules resides—and reshapes how institutions can deploy autonomous systems:

-

**Preventing the Silent Drift of Human Authority:** By excluding AI models from serving as authoritative attestors (LLM_ATTESTOR_DISALLOWED), changes to the governing rules require an explicit, recorded human attestation rather than occurring as an unreviewed side effect of model updates.
-

**Unlocking AI in High-Consequence Infrastructure:** Institutions can more confidently apply capable AI to energy grids, medicine, robotics, and financial settlement with a defined outer envelope—within the governed execution boundary, actions that violate explicitly encoded constraints representing physical or legal limits are denied.
-

**Turning Governance Into Auditable Engineering:** Regulators, courts, and auditors no longer have to rely solely on corporate promises. Cryptographic hashing (spec_digest) pins the exact rule text in force, recorded sign-off identifies who accepted it, and offline mechanized Coq 8.18.0 proofs—checked with zero admitted axioms (Print Assumptions == ∅) and bridged via the downstream refinement harness—establish that the pinned, verified enforcement logic conforms to its formal specification.
-

**Elevating Human Work:** Rather than forcing people to act like slow, error-prone machines, this model concentrates human effort on law, ethics, domain expertise, and strategic judgment—the areas where human judgment cannot be reduced to a rule.

### A Division of Labor

Durable human-machine collaboration does not mean building machines that replace human judgment, nor forcing humans to supervise every millisecond transition. It means recognizing the distinct responsibilities of each:

-

**Machines specialize in speed, scale, and deterministic enforcement:** Probabilistic models generate candidate solutions, while verified gatekeepers enforce specified boundaries consistently under explicit memory and timing bounds without fatigue.
-

**Humans retain responsibility for meaning, context, and moral accountability:** As Specification Architects and human witnesses at the genesis of the rules, people translate real-world priorities into operational boundaries, evaluate their ongoing adequacy, and own the consequences of those choices.

Technology provides the mathematical lock; humanity retains responsibility for deciding what that lock protects. By making the **Specification-Genesis Boundary** an explicit architectural invariant, human judgment isn’t preserved out of nostalgia—it becomes the essential anchor for making autonomous AI answerable to human-defined rules.

For formal specifications, mechanized Coq 8.18.0 proofs, and machine-readable evidence maps (machinefirst.txt / arcstone-machinefirst-spec v0.1.2), explore the canonical roots at [admissibilityscience.com](https://admissibilityscience.com/), [paradigm.admissibilityscience.com](https://paradigm.admissibilityscience.com/), and the [Arcstone GitHub Organization](https://github.com/trencinodin-stack).
