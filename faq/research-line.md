# The research line behind Bridge

Bridge is the productised face of a longer-running research line called **BDC** (Bio Digital Core). This file is a short, controlled overview of what is publicly disclosable about that research line — enough to make Bridge's verdicts legible, not enough to substitute for the broader BDC documentation at [bdc-hive.com](https://bdc-hive.com).

---

## What is publicly known

Bridge runs on a measured research programme. The current public-grade summary:

- **Six bounded mechanisms**, cooperatively assembled, each validated in isolation and in cooperation. The mechanisms are not "modules" in the engineering sense — they are bounded architectural primitives that the evaluator composes for each verdict.
- **Thirty-four measured gates**, of which **thirty-two passed** and **two are preserved as canonical failures**. The two failures are kept on purpose: they mark the edges of what the system honestly does and does not generalise across.
- **External chaotic-validation experiment** with **6 of 12 architectural laws confirmed** across two LLM providers and two languages on real-world chunks. Six confirmed, six open — that is the honest number.
- **Baseline calibration** at the operator-controlled tier, on a small admissible sample. Bridge currently has documented evidence that calibration holds across the operator's own systems; it has **not yet** demonstrated the same across teams the operator does not control.

The numbers above are the spine. They appear in the public claim atlas and across the research-contour documentation; they are not marketing claims.

---

## What is not publicly disclosed

The research line includes internal gate names, mechanism taxonomies, experiment IDs, owner-operated testbed identifiers, and ongoing scientific decisions that are not appropriate for a product passport. They are referenced indirectly here as the *spine* but their full surface lives in the research contour.

If you have a specific scientific question (replication, methodology, peer review), open a [Discussion](https://github.com/malishomen/bdc-bridge-passport/discussions) — the operator will route you to the appropriate research-contour resource.

---

## Why your deployment outcome matters

The honest gap in the calibration is the boundary between **owner-operated testbeds** and **independent third-party deployments**. The current baseline holds across the former. Whether it holds across the latter is a measured-evidence question, not a marketing one.

Each documented third-party deployment outcome you choose to share contributes to closing that gap. Concretely:

- A real packet, with a real verdict, followed by a real deployment decision and a real outcome, becomes one admissible documented case.
- Enough of those cases recompute the calibration on a broader, non-operator-controlled sample.
- That recomputation is itself a bounded experiment with a published outcome — including the outcome where it shows Bridge over-abstains on independent teams. **That outcome would also be published, not silently rewritten.**

The shape of the research line is bounded, not aspirational. Each layer adds cases, recomputes the calibration, and either confirms or preserves a failure. The ambition over time is not "make Bridge claim more" — it is "make Bridge's bounded claim cover more documented surface."

---

## What this means for you, the user

If you submit a packet through Bridge, you get a verdict. That is the product transaction.

If you also share the deployment outcome — voluntarily, with consent on what's published — you become part of the research record. The benefit is reciprocal:

- For you: a documented external evaluation of your workflow, with a verdict that exists outside your own assumptions.
- For Bridge: one more measured admissible case that strengthens the calibration for the next person who submits.

Submission is free. Sharing the deployment outcome is voluntary. Both are honest exchanges, not vanity loops.

See [`../CONTRIBUTING.md`](../CONTRIBUTING.md) for the outcome-sharing protocol.

---

## Where to go next

- For the deeper research context: [bdc-hive.com](https://bdc-hive.com)
- For the public claim atlas: [bridge.bdc-hive.com/how-it-works](https://bridge.bdc-hive.com/how-it-works)
- For the live product: [bridge.bdc-hive.com](https://bridge.bdc-hive.com)
- For onboarding help: stay in this repo
