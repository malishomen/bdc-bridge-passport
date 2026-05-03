# Why Bridge might refuse (abstention as feature)

Bridge will sometimes return **abstention** instead of a verdict. The packet was not rejected, the API call did not fail — Bridge read the packet and decided that issuing a verdict would be over-claiming.

This page is about why that decision is the *design*, not a tool failure, and how to respond when you get an abstention.

---

## What abstention means

When Bridge abstains, the response shape is the same as a normal verdict response (you still get `evaluation_mode`, `cautions`, `non_claim`, `bounded_explanation`), but the trust block is bounded out — the evaluator declines to commit to a `trustworthy` / `guarded` / `untrustworthy` band.

Abstention surfaces in one of two ways depending on the packet:

- **Explicit abstention** — `quality_targets.abstain_expected = true` was set in the packet, and the verdict matches the expected behaviour. This is normal for design-stage packets (see [`../examples/04-honest-abstain/`](../examples/04-honest-abstain/)).
- **Bounded-out trust block** — the packet did not request abstention, but the evidence is insufficient to support any verdict. The trust block returns with cautions naming the missing evidence.

Either way, the packet was *processed*. Abstention is a verdict shape, not a verdict failure.

---

## Why the design chose abstention

Most production AI systems fail not because the model was wrong, but because **something acted confidently outside the evidence boundary**. An agent answered a question it should have refused. A workflow shipped a recommendation that was not backed by a check it claimed to run. A model returned high confidence on a class it had never seen during training.

Bridge encodes one rule into production code: refuse to recommend when the evidence is insufficient. *No claim, no deploy.*

If Bridge gave a verdict on every packet — guessing on the ones with thin evidence — its calibration would degrade in proportion to how often it guessed. Abstention is the mechanism that keeps the calibration honest. The verdicts Bridge does issue mean more *because* the verdicts it withholds also mean something.

This is the opposite of a default many tools take. Most evaluation tools optimise for "always return something." Bridge optimises for "honest answers, including 'I don't know.'" If you find that opinionated, that is intentional.

---

## When Bridge abstains

The most common patterns:

### 1. No measured variants

If every entry in `tested_variants` has `source: not_implemented` (or `inferred` / `inferred_only` / `missing`), there is no measured evidence in the packet. Bridge has nothing to evaluate against the `quality_targets`, so it abstains.

This is the design-stage abstain pattern. The packet describes a system that does not yet exist; Bridge confirms that and surfaces pre-implementation cautions.

### 2. Evidence claims that do not match the metrics

If a variant has `source: measured` but the `metrics` block is empty or contradicts the `source` (e.g., `source: measured_from_raw_traces` but no production-trace metrics named), Bridge will surface the inconsistency in cautions and the trust block will be bounded out — abstention is the safe outcome when the packet's own evidence claims are not internally consistent.

### 3. Roles referenced but not declared

If a variant references roles via `tested_variants[].roles` that do not appear in `candidate_roles`, the packet has a structural inconsistency. Bridge cannot reason about a role it cannot see, and it will not invent reasoning to cover the gap.

### 4. Quality targets unreachable from the packet

If the `quality_targets` are specified at thresholds that no variant in the packet can demonstrably meet (e.g., `min_per_class_precision = 0.99` but the strongest variant's measured precision is 0.84), Bridge cannot honestly issue a `trustworthy` verdict, but it also will not issue a hard `untrustworthy` if the gap is small and the packet is otherwise honest. Abstention is the bounded answer.

### 5. The packet is outside the calibrated envelope

Some packets describe architectures that the underlying mechanisms behind Bridge have not been measured against — wildly multi-modal, adversarial-by-design, embodied/robotic, or otherwise outside the calibration's measured surface. Rather than guess, Bridge abstains and surfaces the envelope-mismatch in cautions.

---

## What to do when Bridge abstains

The cautions returned with the abstention are the most useful part of the response. Treat them as a **pre-implementation spec** for what the next packet needs to demonstrate.

A typical recovery loop:

1. Read every entry in `cautions`. Each names a specific gap.
2. For each caution, decide whether it is fixable in the packet (e.g., the role was actually declared, the `metrics` block was just empty by accident) or in the architecture (e.g., the deterministic gate genuinely does not exist yet).
3. Fix the fixable ones in a new packet. Re-submit.
4. For architecture-level gaps, treat them as the spec for the next implementation cycle.

Abstention should *not* be treated as "Bridge said no." It should be treated as "Bridge would say something more useful if the packet had more to work with — here is what is missing."

---

## When abstention is *not* the right outcome

If you submit a packet with measured variants, internally consistent claims, and `quality_targets` that the evidence reasonably engages with, abstention should be rare. If you receive abstention on such a packet, two things to check:

- Are you on a tier where the evaluator is producing real verdicts? (At `tier0` the placeholder evaluator returns a constant `guarded` for everything, which is *not* abstention but is not a content verdict either — see [`pricing-and-access.md`](pricing-and-access.md).)
- Did the abstention come from packet-level inconsistency you did not notice? Run [`../starter-prompts/self-audit-before-submit.md`](../starter-prompts/self-audit-before-submit.md) on your packet; it catches the most common inconsistencies before they trigger abstention.

If the packet passes self-audit and you are on a full evaluator tier and you still receive an unexpected abstention, that is worth opening as a [Discussion](https://github.com/malishomen/bdc-bridge-passport/discussions). The expected behaviour is not abstention in that scenario, and observable deviations are the kind of signal the calibration loop is built to catch.

---

## Abstention vs. `untrustworthy`

These are different responses to different conditions:

| Condition | Response |
|---|---|
| Packet has thin/missing evidence | **Abstention** |
| Packet has internal inconsistency that is not severe | **Abstention** with cautions |
| Packet has internal inconsistency that contradicts the claim | **Untrustworthy** |
| Packet has measured evidence that contradicts `quality_targets` | **Untrustworthy** |
| Packet is honest about evidence, evidence is sufficient, claim is supported | **Trustworthy** or **guarded** depending on the cautions surface |

If you are unsure which response you received, look at `trust.trust_class`. Abstention may have a special class value or `null`; untrustworthy is explicit. The `bounded_explanation` field will name the difference in plain language.
