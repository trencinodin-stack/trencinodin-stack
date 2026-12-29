# External Adjacency Observation Log

**Status:** Non-Normative Baseline (`v0.2.1` hardened; External-to-Arcstone Observation Log; Not A-77 Canonical)  
**Invariant Scope:** None (External to `A-77-DELTA-SHIELD-LOCKED`)  
**Policy Default:** Append-Only, Non-Ranking, Tombstone/Supersession Corrections  
**Date:** December 29, 2026

**Governing Principle:** An adjacency record establishes only that a bounded observation was recorded. Neither existence, repetition, nor proximity establishes causation, credit, formal refinement, independent audit standing, or repository trustworthiness—nor does an entry establish influence or its absence.

**Enforcement Disclaimer:** Guardrails G-01 through G-08 specify policy intent and schema constraints, not demonstrated runtime or external-consumer enforcement. Compliance remains `not_assessed` until implementation and export controls are independently verified.

## 1. Sign-Off Dispositions (v0.2 → v0.2.1)

| Area | Audit / Reviewer Note | Baseline Resolution |
| :--- | :--- | :--- |
| **Closed Enum Vocabularies** | Missing closed enum lists for lifecycle, channel, lineage, clock, and relationship fields. | Added Section 2a canonical `lower_snake_case` enum table; additions require a `schema_version` bump. |
| **Lifecycle & Tombstone Semantics** | Missing `target_ids` for non-observation records and payload-removal vs. immutability wording. | Added `target_ids` (required for `correction`, `dispute`, `redaction`, `tombstone`) and clarified redaction tombstones retain `entry_id` while stripping sensitive payloads. |
| **Clock Pair & Sign** | `signed_delta_seconds` lacked explicit endpoints and sign definition. | Added `from_event` and `to_event` objects; `signed_delta_seconds = to - from` (null if either timestamp is null). |
| **Verifier Independence** | A null `actor_ref` could let a verifier bypass `verifier_ref != actor_ref`. | Updated G-05 so `verified` requires non-null `actor_ref`, `verifier_ref`, and `evidence_ref`, with `verifier_ref != actor_ref`. |

## 2. Guardrails (G-01 through G-08)

* **G-01 (Observation != Attribution):** Temporal or structural adjacency never establishes authorship, influence, anticipation, or causation.
* **G-02 (Unknown Remains Unknown):** Missing, inaccessible, ambiguous, or unverified values must not be silently promoted; use closed `lower_snake_case` enums and explicit `null`s.
* **G-03 (Append-Only Correction & Tombstones):** Records are immutable except for sensitive-payload redaction, which preserves `entry_id` and appends a linked `redaction`/`tombstone` record while removing sensitive content.
* **G-04 (No Derived Scoring or Ranking):** Downstream consumers must not aggregate entries into person-level trust, originality, influence, or repository reputation rankings.
* **G-05 (No Assurance Inheritance & Independent Verification):** Ledger presence, export, or inspection never confers A-77 refinement or audit standing; promoting any field to `verified` requires non-null `actor_ref`, `verifier_ref`, and `evidence_ref` with `verifier_ref != actor_ref`.
* **G-06 (Source / Fact / Analyst Separation):** Source assertions, observed identifiers, and analyst classifications must remain distinct and bounded in scope.
* **G-07 (Retain-and-Flag Ingestion & Data-Only Text):** Capture payload/snapshot digests where available, quarantine bot or release-train bursts, retain non-positive or skewed ordering with anomaly flags (no survivorship filtering), and treat external text strictly as bounded, escaped data.
* **G-08 (Export & Selection Disclosure):** Every export must carry `non_claims`, draft/status/dispute metadata, inclusion criteria, and whether it is a complete population or a selected subset.

### 2a. Closed Enums (Additions Require Schema Bump)

| Field / Family | Permitted Values (`lower_snake_case`) |
| :--- | :--- |
| `record_type` | `adjacency_note` \| `correction` \| `dispute` \| `redaction` \| `tombstone` \| `supersession` |
| `status` | `open` \| `disputed` \| `superseded` \| `redacted` |
| `allowed_use` | `observation_only` |
| `population_scope` | `unassessed` \| `complete_population` \| `selected_subset` |
| `role` | `observer` \| `analyst` \| `verifier` |
| `channel_status` | `unknown` \| `available` \| `edited` \| `deleted` |
| `evidence_availability` | `unknown` \| `available` \| `partial` \| `unavailable` |
| `lineage_status` | `unknown` \| `original` \| `fork` \| `mirror` \| `rewritten` |
| `actor_class` | `unknown` \| `human` \| `bot` \| `ci` \| `release_automation` |
| `seam_match_status` | `unmatched` \| `candidate` \| `matched` \| `disputed` |
| `time_source` / `precision` | `time_source`: `unknown` \| `platform` \| `git` \| `observer` · `precision`: `unknown` \| `second` \| `minute` \| `hour` \| `day` |
| `ordering_status` / `overlap_status` | `ordering_status`: `unknown` \| `from_first` \| `to_first` \| `simultaneous` · `overlap_status`: `unknown` \| `overlap` \| `no_overlap` |
| `ambiguity[]` | `release_train` \| `clock_skew` \| `history_rewrite` |
| `observation_relationship[]` | `unclassified` \| `temporal_overlap` \| `structural_similarity` \| `shared_ref` |
| `provenance_credit.status` | `not_searched` \| `none_observed` \| `asserted` \| `linked` |
| Verification & Standing Enums | `not_assessed` \| `unverified` \| `verified` \| `disputed` \| `not_applicable` (plus `identifiers_status` / `reachable_at_capture`) |

## 3. Identifier & Axis Rules

* **Identifier Cardinality:** `entry_id` identifies an immutable ledger record; `observation_id` identifies a single capture instance; `event_id` is an optional, unverified grouping reference; `source_id` identifies a source label (not source authenticity); and `target_ids` references prior entry IDs (required for non-`adjacency_note` lifecycle records).
* **Provenance / Credit Axis:** Tracks `provenance_credit.status`, `search_scope`, and `as_of_utc`.
* **Temporal / Structural Adjacency Axis:** Tracks `event_id`, `observation_id`, `source_id`, `repository_identity`, `clock_delta` (including `from_event` and `to_event`), `batch_id`, `possible_duplicate_of`, and optional `observation_relationship` (deferred to mandatory until a second independent cross-channel observation).
* **Verification & Refinement Axis:** Splits `observation_verification`, `artifact_verification`, `assumption_audit_status`, and `refinement_status` using the canonical verification enum set.

## 4. Schema Example (Neutral Placeholders)

```json
{
  "schema_version": "0.2.1",
  "record_type": "adjacency_note",
  "entry_id": "obs-0001",
  "event_id": null,
  "observation_id": null,
  "source_id": null,
  "target_ids": [],
  "supersedes": [],
  "possible_duplicate_of": [],
  "status": "open",
  "allowed_use": "observation_only",
  "non_claims": ["no_causation", "no_credit", "no_refinement", "no_audit", "no_ranking"],
  "export_disclosure": {
    "draft_only": false,
    "population_scope": "unassessed",
    "inclusion_criteria": null
  },
  "appended_by": {"actor_ref": null, "role": "observer", "captured_at_utc": null},
  "channel_ref": {
    "platform": null,
    "channel_status": "unknown",
    "thread_refs": [],
    "identifiers_status": "unverified",
    "payload_sha256": null,
    "evidence_availability": "unknown"
  },
  "repository_identity": {
    "host": null,
    "namespace": null,
    "repository": null,
    "fork_parent": null,
    "lineage_status": "unknown",
    "observed_ref": null,
    "baseline_tag_ref": null,
    "commits": [
      {
        "sha_prefix": null,
        "full_sha": null,
        "tree_sha": null,
        "patch_id": null,
        "reachable_at_capture": "unverified",
        "author_utc": null,
        "committer_utc": null,
        "actor_class": "unknown"
      }
    ]
  },
  "seam": {
    "seam_id": null,
    "seam_label_raw": null,
    "seam_match_status": "unmatched"
  },
  "clock_delta": {
    "from_event": {"ref": null, "time_utc": null},
    "to_event": {"ref": null, "time_utc": null},
    "recorded_at_utc": null,
    "signed_delta_seconds": null,
    "time_source": "unknown",
    "precision": "unknown",
    "uncertainty_seconds": null,
    "ordering_status": "unknown",
    "ordering_anomaly_flagged": false,
    "overlap_status": "unknown",
    "ambiguity": [],
    "batch_id": null
  },
  "assertions": {
    "source_reported": [],
    "analyst_classified": []
  },
  "observation_relationship": ["unclassified"],
  "provenance_credit": {
    "status": "not_searched",
    "search_scope": [],
    "as_of_utc": null
  },
  "verification": {
    "observation_verification": "unverified",
    "artifact_verification": "not_assessed",
    "assumption_audit_status": "not_assessed",
    "refinement_status": "not_assessed",
    "verifier_ref": null,
    "evidence_ref": null
  }
}
```
## 5. Promotion & Fixture Rules

* Keep concrete external captures in separate fixture files outside the schema example.
* Require a second independent cross-channel observation under a pre-registered sampling rule before promoting `observation_relationship` to mandatory or linking this file from root indexes.