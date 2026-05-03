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

## How access works — two surfaces, one service

Bridge has two distinct entry points. Both are free; they fit different stages of evaluation readiness.

### Surface 1 — Instant preflight (no account)

For casual triage and first-time visitors:

1. Go to **[bridge.bdc-hive.com](https://bridge.bdc-hive.com)** and click **"Start instant preflight"**, or go directly to [`/request-access`](https://bridge.bdc-hive.com/request-access).
2. Enter your email + a project name; paste a brief or attach one file (JSON / CSV / MD / TXT / YAML / PDF / ZIP, up to 10 MB).
3. You receive a `req-...` ID and a starter package: `Evidence basis`, `Specificity` rating, `Action confidence` coaching note, and three starter architecture variants (`Lean` / `Balanced` / `Guarded`) with one recommended.
4. The page is reopenable later via `/request-status/{req-id}`.

Privacy notice (verbatim from the instant-preflight page): *"The brief, prompts, and supporting materials you provide in this onboarding flow are used only to understand your system, prepare your Bridge-compatible contour, and help configure your current session. On the BDC onboarding side, session data is temporary and is not retained as a long-term customer knowledge base. We do not use your brief or supporting materials to train external models. If a later Bridge run requires a formal evaluation packet, that run should be treated as a separate explicit submission step."*

### Surface 2 — Formal packet evaluation (account required)

For real deployment decisions, repeatable verdicts, integration into a pipeline:

1. Create an account at [bridge.bdc-hive.com/signup](https://bridge.bdc-hive.com/signup) (free beta — full access after email verification).
2. Receive your API token.
3. Submit a packet via `POST /v1/runs` with the `input_data.packet_inline.packet_json` wrapper around your `BDC_PACKET_V2` content. See [`../starter-prompts/prep-your-packet.md`](../starter-prompts/prep-your-packet.md) for the curl example and full API contract.
4. Poll `GET /v1/runs/{run_id}/result` for the structured `RunResultResponse` with `trust_class`, `confidence_score`, `cautions`, `bounded_explanation`, and `non_claim`.

There is no paid waitlist, no paid skip-the-queue, no enterprise-tier early access on either surface. **Full-evaluator access may require account elevation** — see the next section.

### Which surface fits you

| Question | Surface |
|---|---|
| "Is Bridge even the right tool for my workflow?" | Instant preflight (Surface 1) |
| "I have a brief but no structured packet yet." | Instant preflight (Surface 1) |
| "I need a structured verdict I can defend to a stakeholder." | Formal packet (Surface 2) |
| "I want to integrate Bridge into my CI / pipeline." | Formal packet (Surface 2) — API |
| "I have a real production system with measured metrics." | Formal packet (Surface 2) |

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
