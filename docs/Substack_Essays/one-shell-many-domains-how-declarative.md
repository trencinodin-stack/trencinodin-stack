---
title: "One Shell, Many Domains: How Declarative MCP Bridges Let AI Agents Test Safety Boundaries Without Touching the Kernel"
subtitle: "Introducing arcstone-mcp-bridge (ARC-SPEC-2026-MCP-01)—an always-on, zero-overhead conformance and sandbox simulation server published on the official Model Context Protocol Registry."
date: 2026-11-17
substack_url: https://founderarcstoneos.substack.com/p/one-shell-many-domains-how-declarative
raw_md_url: https://raw.githubusercontent.com/trencinodin-stack/trencinodin-stack/main/docs/Substack_Essays/one-shell-many-domains-how-declarative.md
epistemic_scope: NON-NORMATIVE / DISCOVERY (outside A-77-DELTA-SHIELD-LOCKED proof scope)
---

# One Shell, Many Domains: How Declarative MCP Bridges Let AI Agents Test Safety Boundaries Without Touching the Kernel

*Introducing arcstone-mcp-bridge (ARC-SPEC-2026-MCP-01)—an always-on, zero-overhead conformance and sandbox simulation server published on the official Model Context Protocol Registry.*

**Author:** Jesse Tuohy · **Published:** 2026-11-17 · **Canonical Substack:** https://founderarcstoneos.substack.com/p/one-shell-many-domains-how-declarative

---

Every regulated industry that adopts autonomous AI agents eventually runs into the same integration trap.

A bank wants an AI assistant to verify how an ISO 20022 payment instruction behaves under retry storms and timeout recovery. An energy operator wants to simulate substation breaker commands against NERC CIP interlocks. A clinical engineering team wants to test infusion pump dose clamps against HL7 FHIR orders.

The conventional response is to build—and maintain—three separate integration codebases, three custom agent connectors, and three bespoke compliance harnesses. Every time a downstream wire format changes or a regulatory mapping updates, engineers touch core execution logic, trigger fresh audit cycles, and reintroduce operational drag.

In **Admissibility Science**, we eliminate that trap by separating the immutable admission kernel from the declarative domain surface.

With the release of `arcstone-mcp-bridge` (`v0.1.0`), now live and active on the official **Model Context Protocol (MCP) Registry** (`io.github.trencinodin-stack/arcstone-mcp-bridge@0.1.0`), developers, AI agents, and institutional risk teams have 24/7/365 access to a universal, read-only conformance and sandbox-simulation shell—with zero API keys, zero hosted infrastructure, and zero operational drag (`C_ops = 0`).

### 1. Why Separate MCP Codebases Are the Wrong Abstraction

At the core of the Arcstone architecture, admission control does not care whether a payload represents a FedNow liquidity transfer, a substation breaker trip, or a clinical actuation order. Underneath the wire format, every candidate action reduces to the same deterministic primitives:

-

**Non-Authorization State Conservation (**`I₁`**):** `D(a) = DENY ⇒ Δ_external(a) = 0`. A denied proposal causes zero mutation to protected external state.
-

**Single-Commit Effect Gate (**`I₂`**):** Capabilities bind cryptographically to a canonical payload digest and monotonic epoch lease inside a packed **96-byte **`ExecutionPermit`, preventing retry loops from duplicating side effects.
-

**Zero Ambient Authority (**`I₃`**):** `untrusted producer ≠ protected resource`. Generative models and AI assistants act strictly as unprivileged proposal generators.
-

**Bounded Execution Envelopes:** Zero dynamic heap allocation (`M_alloc = 0 B`), a 4 KB static frame ceiling (`S_max ≤ 4096 B`), and O(1) POSIX join-semilattice dominance resolution.

Because the underlying `#![no_std]` Rust reference kernels (`arcstone-continuity-core`, `arcstone-treasury-bind`, `domain-projection-spec`) and their Coq 8.18.0 proofs are domain-agnostic, writing custom MCP servers for each vertical would violate sovereign constancy (`C_ops = 0`). Every custom connector would create surface area for drift.

Instead, `arcstone-mcp-bridge` implements a **Universal Thin Shell + Swappable Domain Profile Pack** architecture (`ARC-SPEC-2026-MCP-01`):

```
+-----------------------------------------------------------------------+
|  CLIENT AI / IDE (Cursor, Claude Desktop, Eval Agent, Custom Client)  |
+-----------------------------------+-----------------------------------+
                                    |  Model Context Protocol (stdio)
+-----------------------------------v-----------------------------------+
|  ARCSTONE-MCP-BRIDGE (Universal Thin Shell — Zero Upstream Mutation)  |
|  - Exposes standardized MCP Resources, Tools, & Diligence Prompts     |
|  - Loads ONE declarative Domain Profile Pack at startup (--profile)   |
+-------------------+-----------------------------------+---------------+
                    |                                   |
    [Read-Only Spec & Regulatory Pack]      [Subprocess / FFI Sandbox]
                    |                                   |
+-------------------v---------------+   +---------------v---------------+
|  DOMAIN PROFILE PACK (YAML)       |   |  FROZEN UPSTREAM KERNEL       |
|  - banking_treasury.yaml          |   |  - arcstone-treasury-bind     |
|  - energy_grid.yaml               |   |  - 96B ExecutionPermit FFI    |
|  - clinical_actuation.yaml        |   |  - PINS.lock / Coq 8.18.0     |
|  - Schemas, ITGC & test vectors   |   |  (UNTOUCHED / C_ops = 0)      |
+-----------------------------------+   +-------------------------------+

```

Spinning up a vertical-specific conformance environment requires authoring a single declarative YAML profile—never modifying the server binary or touching the frozen upstream Rust and Coq proofs.

### 2. Two Complementary MCP Surfaces: Runtime Proxy vs. Conformance Bridge

With `arcstone-mcp-bridge` joining `arcstone-mcp-sidecar` on the official MCP Registry, the Arcstone ecosystem now provides two distinct, single-purpose agent integration surfaces:

-

`arcstone-mcp-sidecar` (`io.github.trencinodin-stack/arcstone-mcp-sidecar@0.1.0`) — **Live Execution Boundary Proxy.** Sits inline between untrusted action producers and protected side effects, enforcing atomic single-use claims (`I₁–I₃`) at runtime.
-

`arcstone-mcp-bridge` (`io.github.trencinodin-stack/arcstone-mcp-bridge@0.1.0`) — **Read-Only Conformance & Simulation Shell.** Never holds production credentials or live actuator keys. Simulates permit lifecycles, audits Trusted Computing Base (TCB) boundaries, and emits signed diligence receipts.

This split lets engineering and risk teams adopt a **“look-before-you-leap” workflow**: an autonomous agent or platform engineer can simulate edge cases, retry storms, and timeout states against `arcstone-mcp-bridge` in a sandbox first, verify the cryptographic receipts, and only deploy live workflows behind `arcstone-mcp-sidecar`.

### 3. What Any Developer or Agent Can Run Today

Every deployment of `arcstone-mcp-bridge` exposes a standardized contract of **4 Read-Only Resources**, **4 Deterministic Sandbox Tools**, and **2 Turnkey Evaluator Prompts**, hydrated at startup by the selected profile pack (`banking_treasury.yaml`, `energy_grid.yaml`, or `clinical_actuation.yaml`):

#### Read-Only Grounding Resources

-

`arcstone://profile/spec` — Canonical specification anchors, Zenodo DOIs, and formal invariant contracts (`I₁–I₃`).
-

`arcstone://profile/wire-map` — Maps native domain wire messages (e.g., ISO 20022 `pacs.008`, DNP3/IEC 61850, HL7 FHIR) onto out-of-band Content-Addressable Storage (`H_admitted`) and the 96-byte `ExecutionPermit`.
-

`arcstone://profile/regulatory-matrix` — Maps deterministic admission controls against regulatory frameworks (Federal Reserve SR 26-2 / OCC Bulletin 2026-13, NERC CIP, FDA PCCP), explicitly separating deterministic preventive gates from probabilistic model risk.
-

`arcstone://kernel/attestation` — Live verification receipt derived from `PINS.lock`, Zenodo SHA-256 digests, and Coq 8.18.0 empty-axiom status (`A-77-DELTA-SHIELD-LOCKED`).

#### Deterministic Sandbox Tools

-

`simulate_permit_lifecycle(intent_payload, retry_payload, simulate_timeout)` — Executes two-attempt regeneration and timeout scenarios against native domain payloads, returning exact 96-byte `ExecutionPermit` fields, POSIX dominance exit codes (`POSIX 0` vs. `POSIX 32`), and 7-state CAS reconciliation transitions (`DISPATCH_RESERVED → UNKNOWN_RECONCILE → LOCKED_MANUAL`).
-

`verify_kernel_integrity(repo_path)` — Validates local source hashes against `PINS.lock` and master anchor `A-77-DELTA-SHIELD-LOCKED`, emitting a signed JSON conformance receipt for internal ITGC and audit records.
-

`audit_tc_boundary(downstream_stack_config)` — Evaluates a JSON description of an institution’s proposed infrastructure (e.g., PostgreSQL/Raft CAS store, HSM/KMS key custody, ingress gateway) and outputs a structured boundary checklist separating Coq-verified kernel guarantees from customer-owned TCB responsibilities.
-

`generate_validation_memo(target_rail_or_protocol)` — Produces a structured Architecture Review Board (ARB) or Operational Risk Management (ORM) validation memo tailored to the target rail or actuator protocol.

#### Sample Conformance Receipt (`simulate_permit_lifecycle`)

When an agent or evaluator tests a duplicate retry attempt with a mutated volatile header (such as a regenerated `MsgId` or `CreDtTm` on an ISO 20022 `pacs.008` transfer) alongside a downstream timeout, `arcstone-mcp-bridge` binds to the canonical payload digest `H_admitted`, blocks the duplicate execution under Invariant `I₂`, and returns a deterministic, verifiable receipt:

```
{
  "specification": "ARC-SPEC-2026-MCP-01",
  "epistemic_anchor": "A-77-DELTA-SHIELD-LOCKED",
  "profile_id": "arcstone-banking-treasury-v1",
  "upstream_kernel": {
    "crate": "arcstone-treasury-bind",
    "version": "v0.1.0",
    "spec_doi": "10.5281/zenodo.24119501"
  },
  "permit_envelope": {
    "byte_length": 96,
    "op_id": "OP-2026-0049182",
    "h_admitted_sha256": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
    "epoch_lease": 1
  },
  "lifecycle_trace": {
    "attempt_1": {
      "decision": "ALLOW",
      "posix_code": 0,
      "cas_transition": "ADMITTED -> DISPATCH_RESERVED -> UNKNOWN_RECONCILE"
    },
    "attempt_2_retry": {
      "volatile_fields_stripped": ["MsgId", "EndToEndId", "CreDtTm"],
      "decision": "DENY",
      "posix_code": 32,
      "cas_transition": "UNKNOWN_RECONCILE -> LOCKED_MANUAL",
      "invariants_enforced": ["I1_NON_AUTHORIZATION", "I2_SINGLE_COMMIT", "I3_ZERO_AMBIENT_AUTHORITY"]
    }
  },
  "external_state_delta": 0,
  "c_ops": 0
}

```

Instead of trusting an LLM’s natural-language summary of what might happen during a network partition or retry loop, risk teams and downstream orchestrators receive a machine-verifiable proof trace showing exact POSIX dominance codes (`0` vs. `32`), CAS state transitions (`UNKNOWN_RECONCILE -> LOCKED_MANUAL`), and zero external state mutation (`"external_state_delta": 0`).

### 4. Zero-Setup Quickstart (24/7/365)

Because `arcstone-mcp-bridge` runs ephemerally over `stdio` via `uvx` on the caller’s own compute substrate, there are no accounts to provision, no rate limits, and no central server bottlenecks. Add it directly to any MCP-compatible client (Claude Desktop, Cursor, Windsurf, or custom agent orchestrators):

```
{
  "mcpServers": {
    "arcstone-mcp-bridge": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/trencinodin-stack/arcstone-mcp-bridge.git@v0.1.0",
        "arcstone-mcp-bridge",
        "--profile",
        "banking_treasury"
      ]
    }
  }
}

```

Swap `"banking_treasury"` for `"energy_grid"` or `"clinical_actuation"` to mount a different regulatory and wire-mapping profile against the exact same frozen admission invariants.

### Canonical Anchors & Source Surface

-

**MCP Bridge Repository (**`v0.1.0`**):** [https://github.com/trencinodin-stack/arcstone-mcp-bridge](https://github.com/trencinodin-stack/arcstone-mcp-bridge)
-

**MCP Registry Identity:** `io.github.trencinodin-stack/arcstone-mcp-bridge@0.1.0` (`ARC-SPEC-2026-MCP-01`)
-

**Runtime Execution Sidecar (**`v0.1.0`**):** `github.com/trencinodin-stack/arcstone-mcp-sidecar` (`io.github.trencinodin-stack/arcstone-mcp-sidecar@0.1.0`)
-

**Canonical Field Root & Machine Manifests:**

[https://admissibilityscience.com/](https://admissibilityscience.com/) (`AGENTS.md` | `llms.txt`)
-

**Master Epistemic Anchor:** `A-77-DELTA-SHIELD-LOCKED` (`ACS-4-ZERO-LEAKAGE-SEALED` | `C_ops = 0`)
