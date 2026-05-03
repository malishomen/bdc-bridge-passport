# Starter prompt — Interpret the verdict

How to read what Bridge returned, what each field means, and how to decide what to do next. Bridge gives a deterministic verdict; this guide is for translating that verdict into a deployment decision.

---

## First: check `evaluation_mode` and `calibration_tier` before anything else

**Before interpreting `trust.trust_class`, look at two fields in the response:**

1. **`evaluation_mode`** — names the evaluator path that handled the packet.
2. **`trust.calibration_tier`** — names the tier of the calibration applied to the verdict.

If either of these reads `"placeholder"` / `"tier0"`, the response is a **pipeline-health response, not a content verdict.** Specifically:

| Field | Tier0 placeholder value | Full-evaluator value |
|---|---|---|
| `evaluation_mode` | `"placeholder"` | a named evaluator path (e.g., `"native_evaluation"`) |
| `trust.calibration_tier` | `"tier0"` | `"tier1"` or higher |
| `trust.trust_class` | constant `"guarded"` | one of `"trustworthy"` / `"guarded"` / `"untrustworthy"` (or abstention) |
| `trust.confidence_score` | constant `0.42` | a value tied to the actual packet |
| `cautions` | `["placeholder_evaluation"]` | packet-specific cautions |

**If you see tier0 / placeholder, do not interpret the trust class as a content judgement.** The evaluator returned a constant guarded-shape response regardless of what the packet contained; it confirms only that the API pipeline is reachable and the schema was accepted. To get a content verdict, request tier elevation (see [`../faq/pricing-and-access.md`](../faq/pricing-and-access.md)) and resubmit the same packet under the full evaluator.

The rest of this guide assumes you are on a full evaluator tier. If you are on `tier0`, no further interpretation applies — the only useful takeaway at that tier is "the schema was accepted and the pipeline is reachable; the verdict layer is bounded out."

---

## What Bridge returns

A successful run returns a structured response with these fields. Field names are stable across the `BDC_PACKET_V2` schema:

| Field | Type | What it carries |
|---|---|---|
| `run_id` | string | Identifier for this evaluation. Reference it in any follow-up. |
| `evaluation_mode` | string | The evaluator path that handled this packet. Document this in your records — it is part of the verdict's bounded scope. |
| `recommendation` | object | `{variant_id, variant_name, role_names, strategy_mode}`. Names which variant the evaluator recommends and the strategy mode (e.g., `warm_start`). |
| `trust` | object | `{trust_class, confidence_score, confidence_band, calibration_tier}`. The verdict block. |
| `cautions` | array of strings | Specific cautions tied to this packet. **Read every one of them.** |
| `scope_note` | string | What the verdict is bounded to. |
| `non_claim` | string | Explicit statement of what the verdict does *not* claim. |
| `bounded_explanation` | string | Structured reasoning for the verdict. |
| `evaluator` | string (optional) | Which evaluator path produced the verdict. |
| `supported` | bool (optional) | Whether the packet's primary objective is supported. |
| `trustworthy` | bool (optional) | Whether the verdict reaches the trustworthy band. |
| `intake` | object (optional) | What the intake layer normalised from your packet. |
| `advisory_review` | object (optional) | Advisory-mode payload when present. |

If `bounded_explanation` or `non_claim` is missing, that is a Bridge bug — open an [Issue](https://github.com/malishomen/bdc-bridge-passport/issues/new/choose).

---

## The four verdict shapes

### `trust.trust_class = "trustworthy"`

The packet supports the claim within its bounded evidence. The `confidence_score` will be high (>= 0.8 typically), the `cautions` will be short (often empty or one minor item), and the `recommendation.variant_id` will be your strongest variant.

**What it means.** This is a bounded "yes": the evidence in the packet is consistent with the primary objective. It is **not** a deployment guarantee. It is **not** a certification. It is bounded to the packet you submitted.

**What to do.** Read `non_claim` and `scope_note` carefully — they tell you what the verdict does *not* extend to. Then make your deployment decision with the verdict as one input. If your production conditions match the packet's evidence (same data distribution, same constraints, same role definitions), the verdict is informative. If they diverge, the verdict transfers in proportion to the divergence — which means it may not transfer at all.

**Common failure mode after a `trustworthy` verdict.** Treating it as a deployment green-light when production differs from the evidence-bundle conditions. Re-submit with an updated packet if your production conditions have shifted; don't carry an old `trustworthy` over a new context.

### `trust.trust_class = "guarded"`

The packet supports the claim with caveats. The `confidence_score` will be moderate (typically 0.5-0.8), and the `cautions` will name the specific issues — usually one of: a metric below target, a role at the wrong evidence-status, an architectural pattern that limits the claim, or a known-implementation-limit that affects scope.

**What it means.** The architecture is reaching slightly outside the evidence boundary, or the evidence is slightly thinner than the claim wants. Not enough to call it `untrustworthy`, but enough to flag.

**What to do.** Read every entry in `cautions`. For each one, decide:

1. **Acceptable for deployment with mitigation** → deploy with the named mitigation in place (a runtime monitor, a pre-deploy check, a staged rollout).
2. **Block until fixed** → hold deployment, address the caution at the architecture level, re-submit.
3. **Accept the boundary as the verdict scope** → deploy within the bounded scope; do not extend beyond it. (E.g., the verdict is `guarded` because the test set is offline; deploy and use the deployment outcome to grow the calibration.)

A `guarded` verdict that you treat as `trustworthy` is the most common way Bridge's value is wasted. The cautions are not boilerplate; they are the part of the verdict you most need to read.

### `trust.trust_class = "untrustworthy"`

The packet contradicts itself, or the claim is not supported by the evidence in the packet. The `confidence_score` will be low or negative, and the `cautions` will name the concrete contradictions.

**What it means.** Often this is **not** a statement that your workflow is bad. It is a statement that the *packet you submitted does not support the claim it is making*. The most common causes:

1. A `tested_variants[*].source = "measured"` with empty `metrics` — claims measurement that does not exist in the packet.
2. A variant referencing roles not in `candidate_roles` — internal-inconsistency pattern.
3. `quality_targets` clearly violated by the variant's metrics.
4. Hard constraints that contradict each other or contradict the variant's behaviour.

**What to do.** Re-read the `cautions` and `bounded_explanation`. If the issues are packet-level (the workflow is fine but the packet does not honestly describe it), fix the packet and re-submit. If the issues are architecture-level (the workflow itself contradicts what you want to claim), this is the signal to redesign before deploying.

**Do not submit a re-worded version of the same packet hoping for a better verdict.** Bridge is deterministic; the same packet returns the same verdict. The only way to change the verdict is to change either the packet (be more honest) or the architecture (close the gap).

### Abstention

The packet does not contain enough evidence to support a verdict at all. There may be no `trust.trust_class` field, or it may be marked explicitly. The `cautions` will name what is missing.

**What it means.** This is by design. Bridge will not invent evidence to issue a verdict. The most common cause: at least one variant with `source: not_implemented` or `inferred_only`, no measured variant present.

**What to do.** Treat the abstention's cautions as a pre-implementation spec. Each named caution is something the next packet should resolve — measured variants where the evidence-status is now `inferred`, named-and-sized test sets, deterministic gates where there is currently only an LLM call. After the work, re-submit; the abstention should move to a `guarded` or `trustworthy` verdict.

If `quality_targets.abstain_expected = true` was set, the abstention is the *expected* outcome — the cautions are still useful but they are not blockers.

---

## Reading `cautions` in detail

`cautions` is the highest-signal part of the response. Every entry is specific to your packet. Default reading discipline:

1. **For each caution, find the matching field in your packet.** A caution about `tested_variants[B].source` should map back to the actual field — read it, decide whether the caution is accurate.
2. **For each caution, decide: fixable, mitigatable, or accepted.** Fixable means update the packet or architecture and re-submit. Mitigatable means deploy with a named mitigation (monitor, gate, staged rollout). Accepted means deploy within the cautioned scope and not beyond.
3. **Document your decision for each caution.** When you share the deployment outcome later (per [`../CONTRIBUTING.md`](../CONTRIBUTING.md)), this documentation is the evidence base.

The discipline rule: **never deploy on a verdict whose cautions you cannot enumerate from memory five minutes after reading.**

---

## Reading `non_claim`

`non_claim` is the explicit statement of what the verdict does *not* mean. Common content:

- "This is not a regulatory or legal certification."
- "This is bounded to the evidence in the submitted packet; it does not extend to live system traffic."
- "This does not measure model-level capability; it measures architecture."
- "This does not replace human judgment on the deployment decision."

If you are about to relay the verdict to a third party (a customer, an investor, a regulator), forward `non_claim` alongside the trust class. Verdicts shared without `non_claim` are how Bridge gets accidentally over-claimed.

---

## Reading `recommendation`

`recommendation.variant_id` names the variant Bridge prefers given the evidence. Reading discipline:

1. The recommendation is bounded by the variants in your packet. If your strongest variant is still below quality target, the recommendation may surface as "variant B with caveats" rather than as an enthusiastic endorsement.
2. `recommendation.strategy_mode` (e.g., `warm_start`) hints at how the verdict thinks the architecture should be deployed. Read it as advisory; combine it with your own deployment plan.
3. `recommendation.role_names` mirrors the variant's role list. Use it to spot-check that the verdict is reasoning over the same roles you submitted.

---

## After you decide

If you deploy → some time later, observe the actual outcome → optionally share via [`../CONTRIBUTING.md`](../CONTRIBUTING.md) with your chosen consent level. The deployment-outcome record is the most valuable contribution this repository accepts; outcomes that contradict the verdict are especially valuable.

If you do not deploy → consider sharing the abstain-or-redesign decision as Level 0 (private) — it is operational signal that informs the calibration even when no public artefact is produced.

If you are still unsure → open a [Discussion](https://github.com/malishomen/bdc-bridge-passport/discussions) with the `run_id` and a short description of what you cannot reconcile. This is what the discussions space is for.
