# Example 02 — Multi-role packet

A three-role workflow with two compared variants. Demonstrates how `tested_variants` express alternatives the evaluator can compare, and how `candidate_roles` align variants against a shared role taxonomy.

The example is **synthetic** — a plausible but fictional research-brief assistant. Use it as a template, not a copy.

---

## Files

- [`packet.json`](packet.json) — single document, BDC_PACKET_V2 schema.

---

## What this packet shows

### 1. Three roles, declared once

`candidate_roles` declares every role that exists or might exist in the workflow. Each role gets a `source` (its evidence-status enum value). Variants below reference these roles by `role_name`; the evaluator aligns variants against this shared taxonomy.

In this packet:

| Role | `source` | Why |
|---|---|---|
| `retriever` | `measured` | Retrieval quality has been benchmarked (avg passages, recall). |
| `editor` | `measured` | Edit quality has been benchmarked (supported-claim rate). |
| `reviewer` | `inferred` | Reviewer role has been described and partially implemented; not yet measured at production volume — `inferred` is honest, `measured` would not be. |

### 2. Two variants, comparing baseline vs. expansion

`tested_variants` carries two variants:

- **Variant A — `retrieve_edit`** (2 roles): the baseline pipeline without the reviewer.
- **Variant B — `retrieve_edit_review`** (3 roles): the same pipeline plus the reviewer role.

Both have `source: measured` and a `metrics` block with the same test-set size (500 questions). Variant B improves `supported_claim_rate` from 0.83 to 0.94, but the `quality_targets` minimum is 0.95 — neither variant currently hits the bar.

This is the kind of packet a Bridge verdict is most useful on: the variants disagree on a measurable axis, and the question becomes "is the gap from 0.94 to 0.95 closable, or is the architecture topping out?"

### 3. Risks named at the right level

`risk_map.highest_risks`:

- `reviewer_role_is_not_deterministic_gate_yet` — the reviewer is an LLM call, not a deterministic gate. This is the architectural fact that drives most of the verdict's likely cautions.
- `low_retrieval_count_unhandled_in_variant_A` — concrete and testable.

`risk_map.moderate_risks` covers things that surface as cautions but do not gate the verdict.

The discipline rule: hard risks should be specific enough that someone reading the packet could write a test for them.

### 4. Open questions that drive the next experiment

`open_questions` enumerates the gaps an honest reviewer would have asked anyway:

- Production-volume behaviour vs. the 500-question offline benchmark.
- Effect of upgrading the reviewer to a deterministic gate.
- Long-tail retrieval quality.

Bridge will not penalise these; it will surface them in the verdict's `cautions` and use them as evidence that the packet is honestly scoped.

### 5. Limits that name the boundary, not generic hedging

`known_implementation_limits` is specific:

- Test set is offline, 500 questions, constructed from historical questions.
- Reviewer is LLM-only, no downstream gate.
- Confidentiality enforcement is at retrieval time only, not post-synthesis.

Generic hedging ("some limitations apply") would not. Bridge cannot reason about hedges; it can reason about specific limits.

---

## What this packet would get from Bridge — measured against the live evaluator

> **Tier0 caveat.** On a new account, every verdict is `guarded / 0.42 / placeholder_evaluation` regardless of packet content. The native evaluator response below requires tier elevation; see [`../../faq/pricing-and-access.md`](../../faq/pricing-and-access.md).

Submitting this synthetic packet via `POST /v1/runs` (with the `input_data.packet_inline.packet_json` wrapper) returns the same shape as Example 01 — `untrustworthy / 0.12 / low / cautions=[insufficient_empirical_evidence, no_eligible_variant, broad_search_required, low_confidence_recommendation]` from `bdc_designer_v2`.

**The two-variant comparison narrative in this README is descriptive, not predictive.** The point of this example is the *shape* of a multi-variant packet: how to declare `candidate_roles`, how to name two variants and align their `roles` arrays, how to populate `metrics` per variant. The evaluator does not approve the variants because their metric values are placeholders, not real production-trace numbers — and that refusal is exactly what the evaluator should do on placeholder evidence.

What a real two-variant packet would do *if* both variants had real measurements (e.g., `supported_claim_rate` computed over a real evaluation corpus rather than declared as a literal): the evaluator would compare the variants, surface the gap to `quality_targets.supported_claim_rate_min`, and return a verdict band reflecting actual evidence quality. The shape this example demonstrates is the *input* to that real evaluation.

Bridge's `cautions` are likely to surface:

- The gap between best-variant rate (0.94) and target (0.95).
- The architectural limit of an LLM-call reviewer without a downstream deterministic gate.
- The offline-vs-production scope of the 500-question test set.

The verdict's *recommended_sequence* (if returned) is likely to suggest variant B (the higher-supported-claim variant) over A, with the caveat that B still does not hit the target.

---

## What this packet does *not* show

- A four-or-more-role workflow (the schema scales further, but readability suffers past 4-5 roles).
- Evidence beyond inline metrics — see [`examples/03-with-evidence-bundle/`](../03-with-evidence-bundle/) for evidence-bundle structure.
- Honest abstention — see [`examples/04-honest-abstain/`](../04-honest-abstain/) for cases where Bridge is expected to refuse.
- Optional fields like `variant_metrics_by_slice`, `failure_examples`, `document_families`. Those are documented in the broader research-contour reference at [bdc-hive.com](https://bdc-hive.com).
