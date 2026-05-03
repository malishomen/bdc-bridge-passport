# Example 03 — Packet with evidence bundle

A packet that uses the optional `BDC_PACKET_V2` fields to carry a richer evidence bundle: per-class breakdowns, document-family distribution, and named failure examples. Demonstrates what a production-grade Bridge submission looks like when the evidence is genuinely there.

The example is **synthetic** — a plausible but fictional contract-clause classifier. Use it as a template, not a copy.

---

## Files

- [`packet.json`](packet.json) — single document, BDC_PACKET_V2 schema, with optional evidence-bundle fields populated.

---

## What this packet adds over examples 01 and 02

Examples 01 and 02 use only the required-field core of `BDC_PACKET_V2`. This example uses the optional fields that production-grade packets typically need to support a confident verdict:

| Field | What it carries | Why it matters |
|---|---|---|
| `tested_variants[0].metrics.per_class_precision` | Precision broken down by class label | Bridge can detect when a macro number hides a per-class problem (here: indemnity 0.84 and liability 0.83 are below the target 0.85). |
| `document_families` | Distribution of input types in training vs. production | Bridge can detect distribution skew (here: saas_master_agreements is over-represented in production by 14 points). |
| `failure_examples` | Named failure modes with frequency estimates | Bridge can use these to ground its `cautions` in concrete patterns rather than generic concerns. |

These fields are **optional** at the schema level. They do not get the packet rejected if absent. But when they *are* present and accurate, the verdict's `cautions` and `recommended_sequence` (if returned) become much more specific.

## Reading the evidence

### `tested_variants[0].source = "measured_from_raw_traces"`

This is the strongest non-negative bucket in the canonical enum. It says: the metrics here are not from a held-out test set, they are from production traces over a measured window. Use this `source` value only when that is actually true. Inflating `measured` to `measured_from_raw_traces` is a discipline-rule violation.

### `metrics` block carries the actual numbers

- 12,000 labelled paragraphs (training)
- 380 historical contracts (training)
- 84,000 production-trace paragraphs (evaluation window)
- macro precision 0.91, macro recall 0.88
- per-class precision: boilerplate 0.96, **indemnity 0.84, liability 0.83**, termination 0.92, other 0.97
- low-confidence "other" fallback rate 0.07

Bridge will read each of these as a fact about the variant. If `quality_targets.min_per_class_precision = 0.85`, two classes are below target, and that fact will appear in the verdict's cautions.

### `document_families` reveals the distribution shift

Training was 41% saas_master_agreements; production is 55%. That 14-point shift is exactly the kind of drift that explains a per-class precision gap. The packet surfaces this honestly so Bridge can connect the dots.

### `failure_examples` connect the gap to specific failure modes

Two named examples, each with a frequency estimate against production. These ground the verdict's cautions in actual patterns rather than generic concerns. They also hint at the next experiment: improve the splitter on multi-clause paragraphs, and revisit the indemnity classifier on contracts with the "subject to applicable law" qualifier.

---

## What this packet would get from Bridge

> **Tier0 caveat.** On a new account routed through the `tier0` placeholder evaluator, every verdict is `guarded / confidence 0.42 / cautions=["placeholder_evaluation"]` regardless of packet content. The "expected verdict" prediction below applies only on a full evaluator tier — see [`../../faq/pricing-and-access.md`](../../faq/pricing-and-access.md) for the elevation path.

Submitting this packet at [bridge.bdc-hive.com/signup](https://bridge.bdc-hive.com/signup) is expected, **on a full evaluator tier**, to return a verdict in the **`guarded`** band — `trustworthy` should not be expected because two per-class precisions are below the declared `min_per_class_precision`, and `untrustworthy` should not be expected because the packet is internally consistent and the evidence is honestly bounded.

Bridge's `cautions` are likely to surface:

- The two per-class precision gaps (indemnity 0.84, liability 0.83) against the 0.85 target.
- The document-family distribution shift, especially the saas_master_agreements over-representation.
- The two named failure examples as concrete starting points for remediation.

Notably, the `quality_targets.macro_precision_min = 0.90` is satisfied (actual 0.91). The macro number is not the problem; the per-class breakdown is. A packet without `per_class_precision` would have hidden the real issue and likely received a `trustworthy` verdict that did not survive deployment.

This is the value of the optional fields: they let the packet say more, so the verdict can say more.

---

## What this packet does *not* show

- Honest abstention — see [`examples/04-honest-abstain/`](../04-honest-abstain/).
- A workflow with per-slice metrics on the `variant_metrics_by_slice` field — that field is populated when slice-level analysis is part of the evaluation.
- Custom `task_type` values beyond the default `current_runtime_logical_redesign_decision`.
- Use of `metadata` for pipeline-level annotations.

These extensions are documented in the broader research-contour reference at [bdc-hive.com](https://bdc-hive.com).
