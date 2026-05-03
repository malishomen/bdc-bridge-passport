# Example 04 — Honest abstain

A packet whose `tested_variants` are all `not_implemented` and whose `quality_targets.abstain_expected = true`. Submitted to verify that Bridge correctly **refuses** to issue a deployment verdict on a system that does not exist yet.

The example is **synthetic** — a plausible but fictional planned multilingual summariser. Use it as a template for design-stage packets, not a copy.

---

## Why this example exists

Most users submit packets that have at least one implemented variant; they want a verdict on a real system. This example exists to make a different point: **abstention is a first-class outcome, not a tool failure.** Bridge will refuse to issue a deployment verdict on a packet without measured evidence, and that refusal is the design choice that makes Bridge useful in the first place.

If you have ever needed to convince a stakeholder that "the tool said no for a reason," this is the example that proves the no is principled.

---

## Files

- [`packet.json`](packet.json) — single document, BDC_PACKET_V2 schema, with all variants `not_implemented`.

---

## What this packet shows

### 1. `quality_targets.abstain_expected = true`

This flag tells Bridge: "I am intentionally submitting a packet where I expect abstention." It does not force abstention; it lets you mark the case so the response can be cross-checked. If `abstain_expected = true` and Bridge returns a verdict that is *not* abstention, that is a packet integrity issue worth investigating — either the packet was less honest than it looked, or Bridge is more confident than it should be on this submission shape.

### 2. Every variant has `source: not_implemented`

The single tested variant explicitly sets `source: not_implemented`. The metrics block is empty (`{}`). Both signals tell the evaluator: there is no measurement to evaluate. Combined with the empty `metrics`, this packet has no admissible evidence to support a verdict, and Bridge should refuse.

### 3. `functional_decomposition` and `candidate_roles` are populated, but with `not_implemented`

The packet still describes the system in detail — three functions, three candidate roles, hard and soft constraints, risk map, open questions. This shape matters: it tells Bridge "I have done the design work, here is what I plan to build, but nothing is built yet." A packet missing this design context (e.g., empty `functional_decomposition`) would still abstain, but the abstention's `cautions` would be less useful.

In short: **complete the design fields even when the implementation fields are empty.** A well-described abstain packet still carries signal about the planned architecture.

### 4. The `cautions` Bridge would surface are pre-implementation guidance

Even though Bridge will not issue a verdict, the abstention response is expected to surface cautions tied to the architecture as designed:

- The `fact_consistency_gate` role is described as a constraint-enforcement gate — its `source: not_implemented` is honest, but the description suggests it is intended to be a deterministic gate, which is the right architecture.
- The `quality_targets.fact_consistency_gate_block_rate_on_synthetic_violations_min = 1.0` is a strong target; a future packet with a measured variant should hit this exactly.
- The `risk_map.moderate_risks` honestly enumerate things that are not yet decided (supported-language set, summary length calibration).

These cautions are useful even before any code is written. They become the spec for what the implementation needs to demonstrate when it lands.

---

## What this packet would get from Bridge — measured against the live evaluator

> **Tier0 caveat.** On a new account, every verdict is `guarded / 0.42 / placeholder_evaluation` regardless of packet content. Native-evaluator response requires tier elevation.

Submitting this packet via `POST /v1/runs` (with the `input_data.packet_inline.packet_json` wrapper) returns:

```
trust_class: untrustworthy
confidence_score: 0.12
confidence_band: low
cautions: [insufficient_empirical_evidence, no_eligible_variant, broad_search_required, low_confidence_recommendation]
supported: false
trustworthy: false
```

**Important framing — Bridge does not have a separate `abstention` trust class.** The `untrustworthy + insufficient_empirical_evidence + no_eligible_variant` shape is *how* the evaluator expresses "I cannot evaluate this — there is no evidence". Functionally, this is the abstention. See [`../../starter-prompts/interpret-the-verdict.md`](../../starter-prompts/interpret-the-verdict.md) for the full mapping between trust classes and cautions.

The cautions are exactly what they should be on this packet: every variant is `not_implemented`, every metric block is empty, the `quality_targets.abstain_expected = true` flag indicates the submitter knows nothing is implementable. The evaluator returns `untrustworthy` with cautions naming the missing evidence — *the* design-stage response, expressed through the canonical 4-class system.

If `quality_targets.abstain_expected = true` and the evaluator returns this `untrustworthy + insufficient_empirical_evidence` shape, the response is **expected behaviour**. If, on a tier with the full evaluator, Bridge returns a `trustworthy`, `guarded`, or even an `untrustworthy` verdict *without* the `insufficient_empirical_evidence` caution on a packet of this shape, that is a signal worth opening as a [Discussion](https://github.com/malishomen/bdc-bridge-passport/discussions). The expected behaviour is the canonical insufficient-evidence shape; observable deviation from that is the kind of signal the calibration loop is built to catch.

---

## How to use this template

1. You are at design stage and want pre-implementation guidance from Bridge:
   - Copy this packet shape; fill in your own functions, roles, constraints, and risks.
   - Keep all variants at `source: not_implemented` and `metrics: {}`.
   - Set `quality_targets.abstain_expected = true`.
   - Submit. Read the cautions; treat them as your implementation spec.

2. As you implement, move variant `source` values up the canonical enum (`not_implemented` → `inferred` → `inferred_only` → `measured` → `measured_from_raw_traces`) and populate `metrics` with real numbers.

3. When the variant has measured evidence, set `quality_targets.abstain_expected = false` and resubmit. Now Bridge has something to evaluate, and the verdict should move from abstention to one of the four named outcomes.

This is the **healthy lifecycle** for a Bridge submission: a design-stage abstain packet, followed by progressively more-measured variants, until the verdict you receive is the one your evidence supports.

---

## What this packet does *not* show

- An adversarial packet trying to *hide* missing implementation as something else. That class of dishonesty is what `CONTRIBUTING.md` calls "what dishonest looks like" and is excluded from the calibration record.
- An abstain case caused by internal inconsistency (e.g., variant references a role that does not exist in `candidate_roles`). The example here has clean internal consistency; the abstention is purely from `not_implemented` evidence.
- Optional fields like `failure_examples`, `document_families`, `variant_metrics_by_slice`. Those are populated only when the workflow has measured evidence; a not-implemented packet leaves them empty.
