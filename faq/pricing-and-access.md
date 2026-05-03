# Pricing and access

Short version: BDC Bridge is currently free. Submission is gated by account creation at [bridge.bdc-hive.com/signup](https://bridge.bdc-hive.com/signup). This page captures the current state and the rationale; both will be revised as Bridge evolves.

---

## Current pricing

**Free**, as of the date of this file. There is no fee for submitting a packet, no fee for receiving a verdict, no metering by packet size or run time, and no paid tier.

## Why free now

Two reasons:

1. **Calibration depth.** The calibration baseline currently rests on operator-controlled testbeds. Charging for verdicts before the calibration covers a broader real-world surface would over-claim what the verdict is worth. The honest order of operations is: expand calibration first, then think about pricing.
2. **Case-acquisition reciprocity.** Each documented deployment outcome (reported voluntarily under the consent levels in [`../CONTRIBUTING.md`](../CONTRIBUTING.md)) strengthens calibration for the next person who submits. While that reciprocity is the active mechanism, charging for the verdict would distort the exchange.

Both reasons are time-bounded. When the calibration surface is wider and the case base is broader, paid tiers become a reasonable conversation. Until then, free is the integrity-preserving default.

## How access works

1. Create an account at [bridge.bdc-hive.com/signup](https://bridge.bdc-hive.com/signup).
2. Submit a packet through the authenticated flow.
3. Optional: use [`/request-access`](https://bridge.bdc-hive.com/request-access) for a separate context-intake step before submitting a full packet (useful when the workflow needs more setup conversation than the standard packet shape supports).
4. Receive a request ID, then a verdict.

There is no paid waitlist or paid skip-the-queue, and there is no enterprise-tier early access. **Full-evaluator access may require account elevation** — see the next section.

## Initial-tier placeholder verdict (new accounts)

New accounts route through a `tier0` placeholder evaluator while account state is being established. In `tier0`, the verdict shape is identical to a real verdict (same `trust`, `cautions`, `non_claim`, `bounded_explanation` fields) but the evaluator returns a constant `guarded / confidence 0.42 / cautions=["placeholder_evaluation"]` regardless of packet content. The response's `evaluation_mode` field will read `"placeholder"` and `trust.calibration_tier` will read `"tier0"`.

This is intentional — it confirms that the API pipeline is reachable end-to-end and that the packet was accepted by the schema layer, while keeping the verdict layer bounded until the account moves up to a tier with the full evaluator. If you receive a `tier0` placeholder response, the example walkthroughs' "expected verdict" predictions do not yet apply; the verdict you see is a pipeline-health response, not a content verdict.

If you need a content verdict for your specific packet, contact [`danil@bdc-hive.com`](mailto:danil@bdc-hive.com) to request tier elevation. There is no fee for elevation; the tier exists to keep production calibration clean of unverified-account submissions.

## What might change, and what will not

**Likely to change:**
- A paid tier may appear when calibration covers enough real-world surface to make a paid verdict honest. The contract for that tier will be published with the change.
- Rate limits may be introduced if abuse becomes a problem (currently no observed abuse).
- Submission gating may evolve — for example, an organisation-account flow if multi-user submissions become common.

**Will not change:**
- Verdicts will not become paywalled while their evidence base is operator-controlled. That would invert the integrity story.
- The non-claim list in [`what-bridge-cant-do.md`](what-bridge-cant-do.md) is not a function of pricing; nothing on it becomes available because you paid.
- Sharing a deployment outcome will never cost anything. The voluntary feedback loop stays free at every level.

---

## What this page is *not*

It is not a commitment that Bridge will be free forever. It is a statement of the current state and the rationale; pricing changes will be announced with reasoning, not silently.

If you are scoping a budget item that requires "no paid tier in the next N months" assurance, do not infer that from this page. Email [`danil@bdc-hive.com`](mailto:danil@bdc-hive.com) for a current operator answer in writing.
