---
title: "Autonomous AI at the Execution Boundary: Controls, Coverage Gaps, and Underwriting Questions"
subtitle: "Why separating model proposals from execution authority is becoming a central question for General Counsels, CISOs, and cyber underwriters."
date: 2026-11-13
substack_url: https://founderarcstoneos.substack.com/p/autonomous-ai-at-the-execution-boundary
raw_md_url: https://raw.githubusercontent.com/trencinodin-stack/trencinodin-stack/main/docs/Substack_Essays/autonomous-ai-at-the-execution-boundary.md
epistemic_scope: NON-NORMATIVE / DISCOVERY (outside A-77-DELTA-SHIELD-LOCKED proof scope)
---

# Autonomous AI at the Execution Boundary: Controls, Coverage Gaps, and Underwriting Questions

*Why separating model proposals from execution authority is becoming a central question for General Counsels, CISOs, and cyber underwriters.*

**Author:** Jesse Tuohy · **Published:** 2026-11-13 · **Canonical Substack:** https://founderarcstoneos.substack.com/p/autonomous-ai-at-the-execution-boundary

---

*Author’s Note & Disclosure: I am the author and maintainer of the open-source reference repositories (*`arcstone-continuity-core`*, *`arcstone-treasury-bind`*, and *`arcstone-airlock-blueprint`*) and technical specifications (*`admissibilityscience.com`*) examined as a case study in this piece, and I hold commercial advisory and software interests in the broader Arcstone ecosystem. Nothing in this article constitutes legal advice or an insurance coverage determination.*

**“AI is inherently probabilistic” is a statement about models—not about the systems we choose to wire them into.**

When an enterprise gives a large language model or autonomous agent ambient service-account credentials and direct write access to payment rails, production infrastructure, or system calls—relying primarily on prompt instructions, schema validators, or post-hoc observability logs—it is making an architectural choice. If a prompt injection or malformed parameter triggers an unauthorized wire transfer or infrastructure wipe, a common corporate defense has been that model errors are an unavoidable operational risk of deploying probabilistic AI.

As deterministic controls at the execution boundary become publicly documented and open to independent evaluation, “we had no practical alternative” becomes much harder to sustain.

This article examines the legal, underwriting, and systems-engineering implications of separating probabilistic proposal generation from deterministic execution authority—and the specific evidence required to assess a fail-closed execution gate in production.

### 1. Legal & Fiduciary Implications: Feasibility Evidence vs. Custom

Two distinct bodies of law become relevant when autonomous software exercises consequential authority—and neither mandates a specific programming language or theorem prover:

-

**Reasonable Care in Negligence (*****The T.J. Hooper*****):** In negligence litigation, industry custom is relevant evidence of reasonable care, but it is not conclusive. A court may find that an organization failed to exercise reasonable care where a practical, economically proportionate precaution was available to prevent a foreseeable harm, even if peers had not yet adopted it.
-

**Board Oversight (*****Caremark***** & *****Stone v. Ritter*****):** Under Delaware corporate law, director oversight liability turns on bad faith—such as an utter failure to implement reasonable reporting and control systems for mission-critical risks, or conscious disregard of known red flags. Failure to adopt a particular technical architecture does not, by itself, establish bad faith or a *Caremark* violation. (In payment-rail disputes, commercial loss allocation is also heavily governed by contract and *UCC Article 4A* “commercially reasonable security procedures.”)

What changes when a zero-licensing-cost (`MIT` / `Apache-2.0`), machine-checked containment pattern enters the public record is **the evidentiary landscape**. A plaintiff’s expert, regulator, or internal audit committee can point to concrete public artifacts demonstrating that:

1.

**Proposal generation can be decoupled from execution authority** (an untrusted model never holds ambient credentials or direct rail access);
2.

**Denied proposals do not invoke protected operations** within the modeled execution path (`D(a) = DENY ⇒ zero external state mutation`, provided all alternative bypass paths are closed); and
3.

**Canonical payload binding and single-use epoch leases** can prevent specified payload-substitution and replay races between admission and execution.

Documenting a reasoned evaluation of available containment controls, compensating safeguards, and explicit residual-risk ownership puts management in a materially stronger position than deploying unrestricted agent privileges without a governance record.

### 2. How Cyber, Tech E&O, and Crime Underwriters Evaluate Agent Risk

Courts ask what was reasonable; underwriters ask what is observable and bounded.

Depending on the carrier, policy form, and insured risk, AI-related exposures may be addressed through underwriting questionnaires, endorsements, sublimits, higher self-insured retentions, or funds-transfer verification conditions. Moreover, different incidents implicate different insuring agreements: a customer-facing agent failure may implicate **Technology E&O**, a security intrusion **Cyber**, and an unauthorized payment **Crime / Financial Institution Bond** coverage (where “direct cause” and authorization wording are decisive).

To my knowledge, no carrier today mandates Coq proofs or a named open-source repository, and formal verification is presented here as potential supporting evidence alongside conventional underwriting information such as transaction limits, claims history, incident response, and sector exposure. For high-consequence autonomous deployments, the following five control objectives offer a structured framework for presenting verifiable evidence to underwriters:

1.

**Limit Execution Authority**

-

*Potential Underwriting Evidence:* IAM boundaries, credential-custody design, and bypass testing showing the model cannot invoke protected rails directly.
-

*Residual Limitation to Address:* Compromised gateway host or unmediated legacy service accounts.

2.

**Bind Authorization to Execution**

-

*Potential Underwriting Evidence:* Cryptographic permits tying approved canonical bytes to execution with atomic single-use consumption.
-

*Residual Limitation to Address:* Mutable downstream account state or non-atomic external bank settlement.

3.

**Implementation Assurance**

-

*Potential Underwriting Evidence:* Threat models, code review, adversarial testing, and—where used—machine-checked component proofs with explicit assumptions.
-

*Residual Limitation to Address:* Compiler, runtime, and surrounding integration assumptions outside the proof scope.

4.

**Reproducible Provenance & Audit**

-

*Potential Underwriting Evidence:* Tamper-evident decision logs, artifact digests, and independently reproducible verification receipts.
-

*Residual Limitation to Address:* Key-management compromise or drift between verified source and deployed binary.

5.

**Bound Severity & Recovery**

-

*Potential Underwriting Evidence:* Per-transaction and aggregate caps, segregation of duties, kill switches, and tested reconciliation procedures.
-

*Residual Limitation to Address:* Business interruption or settlement delays during fail-closed outages.

### 3. Case Study: Decoupling Verification Drag from Production Code

One reference implementation of this pattern is the open-source **Arcstone / Admissibility Science** architecture (`admissibilityscience.com`), which separates runtime enforcement from offline formal verification across three public repositories:

-

**Core Reference Monitor (**`trencinodin-stack/arcstone-continuity-core`**, MIT / Apache-2.0):** Defines the baseline bare-metal (`#![no_std]`), zero-heap (`M_alloc = 0`) fail-closed admission lattice separating untrusted producers from effectful execution boundaries.
-

**Bounded Financial Execution Surface (**`trencinodin-stack/arcstone-treasury-bind`**, MIT / Apache-2.0):** Implements a zero-heap reference monitor that evaluates a packed 96-byte content-addressable `ExecutionPermit` (binding payload SHA-256 digest, monotonic epoch lease, expiration, and truncated HMAC-SHA256 tag) against a closed seven-state reconciliation automaton (`ARC-SPEC-2026-BIND-01`, Zenodo DOI: `10.5281/zenodo.24119501`).
-

**Downstream Verification Airlock (**`trencinodin-stack/arcstone-airlock-blueprint`**, MIT):** Historically, wiring theorem provers directly into production repositories created heavy maintenance drag—toolchain changes required frequent proof updates or forced teams to weaken checks. The airlock pattern isolates extraction (`Charon` → `Aeneas`) and functional refinement proofs (`Rust implementation ⊑ Coq specification` in Coq 8.18.0) downstream in a read-only, `--network none`, SHA-256 digest-pinned OCI container. It enforces zero admitted proof obligations, audits dependencies against an explicit assumption allowlist (`ASSUMPTIONS.allow`), runs semantic canary mutants to confirm broken logic fails verification, rechecks artifacts with `coqchk -o`, and emits a Sigstore-attested `REFINEMENT-AUDIT.json` receipt.

### 4. Four Engineering Realities Every CISO Will Rightly Question

Deploying a deterministic execution gate in a real enterprise requires confronting four operational trade-offs directly:

1.

**Sidecar Integration Still Requires Perimeter Discipline:** You do not need to rewrite Python or TypeScript agent workflows in bare-metal Rust; the gate can sit as an isolated sidecar or gateway in front of high-consequence actions (treasury releases, wire instructions, production infrastructure mutations). However, avoiding an application rewrite does not eliminate integration work across IAM, KMS/HSM key custody, SIEM logging, and network enforcement to ensure no legacy credential or asynchronous job can bypass the gate.
2.

**Scope of the Trusted Computing Base (TCB) and Upstream-Only **`C_ops = 0`**:** Here, `C_ops = 0` refers strictly to zero upstream verification intrusion—keeping proof macros and solver dependencies out of the core Rust crate. Downstream proof maintenance, toolchain pinning, and release qualification still require dedicated engineering ownership. Furthermore, a machine-checked proof establishes that the modeled Rust logic satisfies its formal specification under documented assumptions (`docs/TRUST_BASE.md`)—it does not automatically verify the compiler, host OS, key custody, or external banking connectors.
3.

**Authorization Integrity Is Not Business Correctness:** Content-addressable binding proves that the bytes executed match the bytes admitted, and single-use leases prevent replay. Neither prevents a validly formatted, policy-conformant payment to an unintended counterparty if the upstream authorization policy itself is flawed. Deterministic gates must still be paired with transaction caps, anomaly detection, and post-settlement reconciliation.
4.

**Fail-Closed Enforcement Trades Availability for Safety:** When a fail-closed gate, lease store, or signing dependency experiences an outage or clock/epoch mismatch, legitimate transactions stop. For financial rails or physical actuators, an unplanned halt carries real operational and business-interruption risk. Production deployments require explicit SLOs, redundancy, tested recovery runbooks, and narrowly scoped, audited break-glass procedures included inside the threat model.

### 5. Reference Artifacts & Inspectable Specifications

All specifications and reference templates cited in this case study are publicly archived and open-source for independent reproduction and review:

-

**Canonical Architecture & Invariants: [admissibilityscience.com](http://admissibilityscience.com)**
-

**Architecture Specification:** *The Mechanics of Admissibility* — [doi.org/10.5281/zenodo.24093739](https://zenodo.org/records/24093739)
-

**Financial Binding Specification:** *Deterministic Financial Admission* (`ARC-SPEC-2026-BIND-01`) — [doi.org/10.5281/zenodo.24119501](https://zenodo.org/records/24119501)
-

**Core Reference Monitor (MIT / Apache-2.0): **

**[github.com/trencinodin-stack/arcstone-continuity-core](https://github.com/trencinodin-stack/arcstone-continuity-core)**
-

**Treasury Execution Permit Reference (MIT / Apache-2.0): [github.com/trencinodin-stack/arcstone-treasury-bind](https://github.com/trencinodin-stack/arcstone-treasury-bind)**
-

**Downstream Verification Airlock Template (MIT): **

**[github.com/trencinodin-stack/arcstone-airlock-blueprint](https://github.com/trencinodin-stack/arcstone-airlock-blueprint)**

A machine-checked proof is not a substitute for enterprise governance, a production security assessment, or an insurance contract. Its value lies in making specific control claims precise enough to test—and, where the proof and its assumptions hold, to verify.

Before granting an autonomous agent consequential execution authority, identify the control that can refuse the action, verify that the agent cannot bypass it, and document what happens when that control fails or becomes unavailable.
