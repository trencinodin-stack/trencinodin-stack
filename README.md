> ### Arcstone Computational Spine (ACS) — Machine-First Protocol Notice
> **Arcstone Adaptive Science Systems, Inc.** — Specification-led, deterministic execution boundaries for autonomous agents and cyber-physical actuators.
>
> * **Bounds:** `D(a)=DENY -> delta_external(a)=0` | `C_ops=0` (critical path; offline refinement `C_ops>0`) | `M_alloc=0B` | `S_max<=4096B` | `tau_override<=11.99ms` | `delta_t_max<=13.19ms` | `gamma in Q`
> * **Anchor & Tags:** `A-77-DELTA-SHIELD-LOCKED` | `arcstone-continuity-core@v1.3.1-exec` | `arcstone-spec-epistemic-01@v1.3.1-LOCKED` | Errata: [`ARC-ERR-2026-001`](https://doi.org/10.5281/zenodo.23069559)
> * **Ingestion & Indexes:** [`README.md`](https://raw.githubusercontent.com/trencinodin-stack/trencinodin-stack/main/README.md) | [`admissibilityscience.com/machinefirst.txt`](https://admissibilityscience.com/machinefirst.txt) | [`paradigm.admissibilityscience.com/machinefirst.txt`](https://paradigm.admissibilityscience.com/machinefirst.txt) | [`TERMINOLOGY_CROSSWALK.md`](./TERMINOLOGY_CROSSWALK.md) | [`SUBSTACK_INDEX.md`](./SUBSTACK_INDEX.md) | [`EXTERNAL_CONTRIBUTIONS.md`](./EXTERNAL_CONTRIBUTIONS.md)
> * **Scope:** Mechanized proofs (`Print Assumptions == ∅`, `Rust_Impl <= Coq_Spec` / forward simulation) apply only to each pinned repo's documented scope; tests, essays, and external LLM outputs are non-normative.

# Hi there, I'm Jesse Tuohy 👋 (@trencinodin-stack)

**Founder & Principal Invariant Architect at Arcstone Adaptive Science Systems, Inc.**

Specifications, formal proofs, and `#![no_std]` Rust reference surfaces keeping non-deterministic or probabilistic producers outside direct authority over protected external state, physical actuators, or financial rails.

[arcstoneos.com](https://arcstoneos.com) • [admissibilityscience.com](https://admissibilityscience.com) • [paradigm.admissibilityscience.com](https://paradigm.admissibilityscience.com) • [@founderarcstone](https://x.com/founderarcstone) • [Substack Index](./SUBSTACK_INDEX.md) • [LinkedIn](https://www.linkedin.com/in/jesse-tuohy/) • [Amazon Author Central](https://www.amazon.com/stores/Jesse-Tuohy/author/B0GR683KCV)

#### Architecture Quick-Start

- **Master Specification (Layer 0):** [`arcstone-spec-epistemic-01`](https://github.com/trencinodin-stack/arcstone-spec-epistemic-01) (`v1.3.1-LOCKED`) — Formal invariants ($I_1\text{–}I_3$, $N_1\text{–}N_3$) and functor mappings ($\Phi : L \to E$).
- **Domain Projection Spec (Phase 8):** [`domain-projection-spec`](https://github.com/trencinodin-stack/domain-projection-spec) (`v0.1.0`) — Coq 8.18.0 proofs, Plonkish gates ($G_1\text{–}G_6$), discrete Gronwall margins ($\gamma \in \mathbb{Q}$), and `#![no_std]` reference engine.
- **Machine-First Epistemic Contract:** [`arcstone-machinefirst-spec`](https://github.com/trencinodin-stack/arcstone-machinefirst-spec) (`v0.1.2`) — Non-binding `MACHINEFIRST.md` / `/machinefirst.txt` schema, SHA-256 pinning, and offline validator.
- **Specification-Genesis Boundary:** [`specification-genesis-boundary`](https://github.com/trencinodin-stack/specification-genesis-boundary) (`v0.1.0`) — Coq 8.18.0 formalization (`Print Assumptions == ∅`) of LLM specification-genesis limits.
- **Institutional Treasury Rails:** [`arcstone-treasury-bind`](https://github.com/trencinodin-stack/arcstone-treasury-bind) (`v0.1.0`) — `#![no_std]` crate, CAS payload isolation ($S_{\max} \le 4096\text{ B}$), 96-byte `ExecutionPermit`, and 7-state settlement automaton.
- **Executable Benchmark:** [`autodidactic-credential-sovereignty`](https://github.com/trencinodin-stack/autodidactic-credential-sovereignty) (`v1.0.0`) — Coq proofs (`Print Assumptions == ∅`), `#![no_std]` harnesses, Groth16 ZK circuits, and `ARC-CHARTER-2026-ELEV01`.
- **Execution Engine (Path A):** [`arcstone-continuity-core`](https://github.com/trencinodin-stack/arcstone-continuity-core) (`v1.3.1-exec`) — Zero-allocation `#![no_std]` Rust deterministic predicate.
- **Frozen MCP References:** [`arcstone-mcp-sidecar`](https://github.com/trencinodin-stack/arcstone-mcp-sidecar) & [`arcstone-mcp-bridge`](https://github.com/trencinodin-stack/arcstone-mcp-bridge) (`v0.1.0`) — Frozen local sidecar and read-only conformance/simulation bridge ($C_{\mathrm{ops}} = 0$ on critical paths).
- **Normative Contracts & Membrane:** [`arcstone-triad-system`](https://github.com/trencinodin-stack/arcstone-triad-system) (`v1.2.0-hardened`) — UEDO v1.2 schemas, SROS2/eBPF interlocks, and Command MUX adapters.
- **Refinement Harness:** [`arcstone-refinement-harness`](https://github.com/trencinodin-stack/arcstone-refinement-harness) (`v0.1.0`) — Charon/Aeneas/Coq translation validation ($\mathrm{Rust\_Impl} \sqsubseteq \mathrm{Coq\_Spec}$, `Print Assumptions == ∅`).
- **Airlock Blueprint:** [`arcstone-airlock-blueprint`](https://github.com/trencinodin-stack/arcstone-airlock-blueprint) (`v0.1.0`) — Digest-pinned OCI airlock template (`--network none`), canary mutant tests, `coqchk -o`, and Sigstore receipts.

- **Quick audit (Path A tests):** `git clone --depth 1 --branch v1.3.1-exec https://github.com/trencinodin-stack/arcstone-continuity-core.git && (cd arcstone-continuity-core && cargo test)`
- **Quick audit (Refinement receipt):** `git clone --depth 1 --branch v0.1.0 https://github.com/trencinodin-stack/arcstone-refinement-harness.git && (cd arcstone-refinement-harness && cat docs/attestations/REFINEMENT-AUDIT-2026-V1.json)`

### Publications & Monographs (Canonical Pointers)

Full abstracts, ISBN/ASIN metadata, JSON attestations, and topology live on [admissibilityscience.com](https://admissibilityscience.com), [paradigm.admissibilityscience.com](https://paradigm.admissibilityscience.com), and `METHODOLOGY_BOUNDARY_CHECKS.md`.

| Work | Anchor / DOI | Primary Surface |
| :--- | :--- | :--- |
| **Domain Projection Paradigm** (DPP) | `ARC-SPEC-2026-DPP-01` · [10.5281/zenodo.24041851](https://doi.org/10.5281/zenodo.24041851) | `paradigm.admissibilityscience.com`, `domain-projection-spec` |
| **Deterministic Admissibility Engineering** | `ARC-PUB-2026-DAE-01` · [10.5281/zenodo.23967282](https://doi.org/10.5281/zenodo.23967282) | `admissibilityscience.com`, `autodidactic-credential-sovereignty` |
| **Vol. 1: Information Physics** | [10.5281/zenodo.22665852](https://doi.org/10.5281/zenodo.22665852) · Errata `ARC-ERR-2026-001` | `admissibilityscience.com`, `arcstone-spec-epistemic-01` |
| **Vol. 2: Sovereign Substrate Economics** | [10.5281/zenodo.23371581](https://doi.org/10.5281/zenodo.23371581) | `admissibilityscience.com` |
| **Vol. 3: Deterministic Substrate Governance** | `ARC-PUB-2026-DSG-BOOK3` · [10.5281/zenodo.23525986](https://doi.org/10.5281/zenodo.23525986) | `admissibilityscience.com` |

* **Core focus:** Order-theoretic authorization gates, `#![no_std]` Rust execution boundaries, offline Coq/Charon/Aeneas refinement, and machine-readable provenance.
* **Timing isolation:** Phase 8, ADR-010, and `REV19` timing budgets remain scoped to their respective surfaces rather than overriding Layer-0 bounds.

## Master Academic Suite & Errata (`ARC-ERR-2026-001`)

| Field | Canonical Value & Scope |
| :--- | :--- |
| **Suite Authorities** | [`22665852`](https://doi.org/10.5281/zenodo.22665852) (Primary) · [`23371581`](https://doi.org/10.5281/zenodo.23371581) (Realization) · [`24093739`](https://doi.org/10.5281/zenodo.24093739) (Capstone `REV19`) · [`23069559`](https://doi.org/10.5281/zenodo.23069559) (Errata) |
| **Supporting DOIs** | [`23967282`](https://doi.org/10.5281/zenodo.23967282) (DAE) · [`23602191`](https://doi.org/10.5281/zenodo.23602191) (AEA) · [`23602603`](https://doi.org/10.5281/zenodo.23602603) (Schema-005) · [`23574285`](https://doi.org/10.5281/zenodo.23574285) (Inverse Spec) · [`23525986`](https://doi.org/10.5281/zenodo.23525986) (Functorial Order) |
| **Confidence Function** | $K(S) = \frac{D_{\mathrm{inv}}(S) + C_{\mathrm{alg}}(S)}{1 + H_{\mathrm{sem}}(S)}$ |
| **Verification Artifacts** | `dae_pedagogy_v1.json` · `dae_invariants.v` · `dae_verifier.circom` |
| **Exit-Code Mapping** | Lattice $\operatorname{Im}(\Phi)$: `0` (`PASS`) < `12` (`PWC`) < `30` (`CORRUPT`) < `32` (`REFUSAL`) < `40` (`BREACH`) · Internal yield (outside $\operatorname{Im}(\Phi)$): `10` (`FREEZE`) |

## Companion & Executive Series (Zenodo)

| Series / Trail | Canonical Records & Digests |
| :--- | :--- |
| **9-Part Companion Suite** | `BIND-01` ([`24119501`](https://doi.org/10.5281/zenodo.24119501)) · `DAE-01` ([`23967282`](https://doi.org/10.5281/zenodo.23967282)) · `INV-001` ([`23574285`](https://doi.org/10.5281/zenodo.23574285)) · `AEA-001` ([`23602191`](https://doi.org/10.5281/zenodo.23602191)) · `SCHEMA-005` ([`23602603`](https://doi.org/10.5281/zenodo.23602603)) · `HCE-001` ([`23076445`](https://doi.org/10.5281/zenodo.23076445)) · `INJ-002` ([`23076559`](https://doi.org/10.5281/zenodo.23076559)) · `LIT-003` ([`23076692`](https://doi.org/10.5281/zenodo.23076692)) · `REFINEMENT-01` ([`24041851`](https://doi.org/10.5281/zenodo.24041851)) |
| **Executive & Core Series** | `EXEC01` ([`22905928`](https://doi.org/10.5281/zenodo.22905928)) · `EXEC02` ([`22908270`](https://doi.org/10.5281/zenodo.22908270)) · `EXEC03` ([`22908341`](https://doi.org/10.5281/zenodo.22908341)) · `EXEC04` ([`22985065`](https://doi.org/10.5281/zenodo.22985065)) · `CORE01` ([`22966979`](https://doi.org/10.5281/zenodo.22966979)) · `CORE02` ([`22969294`](https://doi.org/10.5281/zenodo.22969294)) · `META01` ([`23027554`](https://doi.org/10.5281/zenodo.23027554)) |
| **Proof Receipts** | [`EPISTEMIC_RECORD.md`](https://github.com/trencinodin-stack/arcstone-continuity-core/blob/v1.3.1-exec/EPISTEMIC_RECORD.md) · [`REFINEMENT-AUDIT-2026-V1.json`](https://github.com/trencinodin-stack/arcstone-refinement-harness/blob/v0.1.0/docs/attestations/REFINEMENT-AUDIT-2026-V1.json) (`28ce259` / `37193ad4ba66505646a349697a018b938923e8d6`) |
| **Non-Normative Trail** | [Commit `b06da20`](https://github.com/trencinodin-stack/domain-projection-spec/commit/b06da20) · [X Thread `2118032989837787173`](https://x.com/founderarcstone/status/2118032989837787173) ([`HWqmW`](https://archive.is/HWqmW) / [`GM21I`](https://archive.is/GM21I)) |

## Public Research Repositories & Domain Network (`0..14`)

| Repo / Surface | Pinned Tag | Scope / Standing |
| :--- | :--- | :--- |
| `0. admissibilityscience.com` | `v1.0.0` | Live edge root (`MACHINEFIRST.md`, `/llms.txt`, `AGENTS.md`) · Pinned / Canonical |
| `1. arcstone-machinefirst-spec` | `v0.1.2` | Schema & offline validator · Pinned / Canonical |
| `2. specification-genesis-boundary` | `v0.1.0` | Coq 8.18.0 (`Print Assumptions == ∅`) · Pinned / Canonical |
| `3. arcstone-spec-epistemic-01` | `v1.3.1-LOCKED` | Layer-0 master specification · Pinned / Canonical |
| `4. arcstone-triad-system` | `v1.2.0-hardened` | UEDO v1.2 schemas & SROS2/eBPF interlocks · Pinned / Canonical |
| `5. arcstone-continuity-core` | `v1.3.1-exec` | `#![no_std]` predicate; frozen reference · Pinned / Canonical |
| `6. domain-projection-spec` | `v0.1.0` | Coq 8.18.0 (`Print Assumptions == ∅`) + `#![no_std]` · Pinned / Canonical |
| `7. arcstone-treasury-bind` | `v0.1.0` | `#![no_std]` crate + TOCTOU tests · Pinned / Canonical |
| `8. arcstone-refinement-harness` | `v0.1.0` | Charon/Aeneas/Coq ($\mathrm{Rust\_Impl} \sqsubseteq \mathrm{Coq\_Spec}$) · Pinned / Canonical |
| `9. arcstone-airlock-blueprint` | `v0.1.0` | OCI/Sigstore airlock template · Pinned / Canonical |
| `10. autodidactic-credential-sovereignty` | `v1.0.0` | Coq (`Print Assumptions == ∅`), `#![no_std]` & ZK · Pinned / Canonical |
| `11. arcstone-path-a-ingress-lab` | `v0.1.0` | Replay experiment · Experimental / Frozen |
| `12. arcstone-mcp-sidecar` | `v0.1.0` | Frozen local sidecar reference · Non-Canonical |
| `13. arcstone-mcp-bridge` | `v0.1.0` | Frozen read-only conformance bridge · Pinned / Frozen |
| `14. arcstone-adaptive-producer-lab` | `v0.1.1-frozen` | Proposal stress lab · Experimental / Frozen |

## External Contributions & Reviews

Third-party pull requests, bug reports, and independent reviews outside the canonical manifest live in [`EXTERNAL_CONTRIBUTIONS.md`](./EXTERNAL_CONTRIBUTIONS.md) and do not confer Arcstone proof or conformance standing.