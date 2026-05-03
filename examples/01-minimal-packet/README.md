# Example 01 — Minimal Packet

The smallest valid packet that gives BDC Bridge enough to return a verdict. One JSON document, two functional steps, one tested variant, honest open questions.

The example is **synthetic** — it describes a plausible but fictional customer-support assistant. Use it as a template; do not copy it verbatim into a real submission.

> **Pre-release note.** The packet shape used here is taken from the production-grade `BDC_PACKET_V2` schema observed in the BDC test corpus. A live `L0` smoke test against the authenticated `bridge.bdc-hive.com/signup` flow is required before this example is considered "guaranteed accepted" — see [`../../CHANGELOG.md`](../../CHANGELOG.md) for the release-gate rule.

---

## Files

- [`packet.json`](packet.json) — the single document that goes into Bridge.

That is the whole submission. Real Bridge packets are one document; you do not assemble multiple files.

---

## Walkthrough

### Top-level fields

| Field | Type | Why it is required |
|---|---|---|
| `schema_version` | string | Pins the packet to a known schema. Use `"BDC_PACKET_V2"` until a breaking change is announced in [`../../CHANGELOG.md`](../../CHANGELOG.md). |
| `case_id` | string | A short snake-case identifier for *this* submission. Bridge uses it to deduplicate identical submissions and to attach the verdict. |
| `system_name` | string | A human-readable name for the system being evaluated. |
| `task_type` | string | Describes what kind of decision the verdict is supporting. `"current_runtime_logical_redesign_decision"` is the default for "deploy / change / keep" decisions on a current-runtime workflow. |
| `workflow_summary` | string | One or two sentences describing what the system does end-to-end. Avoid marketing language. |
| `primary_objective` | string | The decision Bridge is being asked to support. Frame as a question that has a "supported / supported-with-caveats / not supported" answer; avoid the word "safe" because it reads as a safety guarantee. |
| `functional_decomposition` | array | Named functions in the workflow. Each entry has `function`, `description`, and `status` (`"implemented"`, `"partially_implemented"`, or `"not_implemented"`). |
| `hard_constraints` | array of strings | Things the system **must not** do. Violations push the verdict toward `untrustworthy`. Each constraint must be testable in plain English. |
| `soft_constraints` | array of strings | Things the system **should** do. Violations surface in `cautions`, not in the verdict label. |
| `candidate_roles` | array | Roles that exist or might exist in the workflow, with their `source` (which evidence-status enum value backs that role). Used by the evaluator to align the variants below against a role taxonomy. |
| `tested_variants` | array | At least one variant that has been implemented and measured. See *Variant fields* below. |
| `quality_targets` | object | Measurable thresholds you would consider pass/fail for the workflow. `abstain_expected` is `true` only if you are intentionally submitting a case where you want Bridge to refuse. |
| `risk_map` | object | Honest enumeration of what can go wrong: `highest_risks` (would degrade the verdict if they materialise without mitigation) and `moderate_risks`. |
| `open_questions` | array of strings | Things you genuinely do not know yet. Bridge will not penalise honest open questions; it will surface missing-evidence patterns dressed up as confidence. |
| `known_implementation_limits` | array of strings | Specific operational limits ("rule table is hand-authored", "replay set is offline"). Generic hedging ("some limitations") does not count. |

### Variant fields (`tested_variants[]`)

| Field | Type | Notes |
|---|---|---|
| `variant_id` | string | Short identifier (`"A"`, `"B"`, etc). |
| `name` | string | Human-readable name for the variant. |
| `roles` | array of strings | Names of the roles this variant uses. Names should match `candidate_roles[*].role_name`. |
| `role_count` | int | Length of `roles`. |
| `description` | string | Plain-English description of what this variant does and how it differs from any others. |
| `source` | string | The evidence-status enum value for this variant (see below). |
| `metrics` | object | Measured metrics for this variant. Keys are domain-specific; values must reflect actual measurements, not hopes. |

### Canonical `source` enum

Bridge canonicalises any `source` value into one of these buckets. Use the closest match:

| Value | Meaning |
|---|---|
| `not_implemented` | Variant exists in design only; no code, no measurement. |
| `inferred` | Assumed but not measured. |
| `inferred_only` | Only inference, no production traces. |
| `measured` | Has measurement; default measured bucket. |
| `measured_from_historical_report` | Measured, sourced from an older report. |
| `measured_from_historical_report_negative` | Older report; result was negative. |
| `measured_from_raw_traces` | Measured directly from production traces. |
| `measured_negative` | Measured; result was negative. **Preserved-failure honesty: keep these as canonical, do not silent-rewrite.** |
| `missing` | Default fallback when nothing else applies. |

Anything outside these buckets canonicalises to `missing` — Bridge will read it as "no evidence claimed".

---

## What this packet would get from Bridge — measured against the live evaluator

> **Tier0 caveat.** On a new account routed through the `tier0` placeholder evaluator, every verdict is `guarded / 0.42 / cautions=["placeholder_evaluation"]` regardless of packet content. To see the actual evaluator response on this packet, request tier elevation at [`danil@bdc-hive.com`](mailto:danil@bdc-hive.com); the rest of this section assumes the full `native_evaluation` evaluator path.

Submitting this exact synthetic packet via `POST /v1/runs` (with the `input_data.packet_inline.packet_json` wrapper from [`../../starter-prompts/prep-your-packet.md`](../../starter-prompts/prep-your-packet.md)) returns:

```json
{
  "evaluation_mode": "native_evaluation",
  "evaluator": "bdc_designer_v2",
  "trust": {
    "trust_class": "untrustworthy",
    "confidence_score": 0.12,
    "confidence_band": "low",
    "calibration_tier": "tier0"
  },
  "recommendation": {
    "variant_id": "not_determined",
    "strategy_mode": "full_hybrid_search"
  },
  "cautions": [
    "insufficient_empirical_evidence",
    "no_eligible_variant",
    "broad_search_required",
    "low_confidence_recommendation"
  ],
  "supported": false,
  "trustworthy": false
}
```

**This is the correct, honest behavior.** The synthetic packet describes the right *shape* — schema-valid `BDC_PACKET_V2`, candidate roles aligned with variants, hard constraints testable, an honest `source: measured` claim. But the metrics underneath the variant are placeholder numbers (`replay_set_size: 200`, `injected_violation_detection_rate: 1.0`) — they do not carry the empirical signal a real production system would. The evaluator refuses to dress up synthetic placeholder metrics as if they were real evidence, and surfaces `insufficient_empirical_evidence` + `no_eligible_variant` exactly to say so.

A real packet of this shape — same two roles, same hard constraints, but with real production-trace metrics (e.g., `replay_set_size: 84000` from actual production traffic, real per-class precision numbers, real failure-mode frequency estimates) — would receive a different verdict reflecting its actual evidence quality. See [`examples/03-with-evidence-bundle/`](../03-with-evidence-bundle/) for what a richer-evidence packet *shape* looks like (note: the evaluator returns `untrustworthy` on the synthetic example-03 too, because the metrics there are also placeholder numbers; only real production data unlocks `guarded` or `trustworthy` verdicts).

If you want a content verdict on your own workflow, build a packet that mirrors this shape but populated with your real measurements, and submit. The evaluator will give you back what your evidence actually supports.

---

## What it does not show

- Multi-variant packets with two or more `tested_variants` → see [`examples/02-multi-role-packet/`](../02-multi-role-packet/) once it ships.
- Packets with bundled evidence beyond inline metrics → see [`examples/03-with-evidence-bundle/`](../03-with-evidence-bundle/) once it ships.
- Honest abstention → see [`examples/04-honest-abstain/`](../04-honest-abstain/) once it ships.
- Optional fields in `BDC_PACKET_V2` not used here (`document_families`, `failure_examples`, `variant_metrics_by_slice`, `role_intervention_evidence`, `source_labels`, `packet_quality_level`, `metadata`). These are documented in the broader research-contour reference at [bdc-hive.com](https://bdc-hive.com).
