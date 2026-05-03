# How BDC Bridge works

Five short paragraphs covering the **formal packet evaluation** surface (the structured verdict path). For the **instant preflight** surface (no-account triage with brief or one file), see [`pricing-and-access.md`](pricing-and-access.md). Anything not here is in the public claim atlas at [bridge.bdc-hive.com/how-it-works](https://bridge.bdc-hive.com/how-it-works) or in the broader research-contour reference at [bdc-hive.com](https://bdc-hive.com).

---

## 1. You hand Bridge a packet

A packet is a structured JSON document describing your AI workflow: roles, what they produce, what evidence supports each role, what the workflow is supposed to *not* do, and a manifest that ties it together. The minimum shape is in [`examples/01-minimal-packet/`](../examples/01-minimal-packet/); the discipline rules for drafting one are in [`starter-prompts/prep-your-packet.md`](../starter-prompts/prep-your-packet.md).

Bridge does not interview your code, scrape your repo, or run live traffic against your system. It reads what you put in the packet. That is intentional: a verdict bounded to the evidence you submit is reproducible; a verdict based on what Bridge guesses about your code is not.

## 2. Bridge runs a deterministic evaluation

The submitted packet goes through an evaluator that composes a small number of bounded mechanisms — each one validated independently as part of the broader BDC research line. The evaluator is deterministic: the same packet, submitted twice, returns the same verdict. There is no random sampling, no model-temperature drift, and no time-of-day effect. If two runs disagree, that is a bug in Bridge, not a feature.

Determinism is a load-bearing property here. Without it, the verdict is a coin flip dressed up as evaluation, and Bridge would be lying about what its outputs mean.

## 3. The verdict has four trust classes plus an insufficient-evidence shape

The `trust.trust_class` field returns one of four named values:

- **`trustworthy`** — the packet supports the claim within its bounded evidence. Not a certification; not a guarantee. A bounded "yes, given what you submitted."
- **`guarded`** — the packet supports the claim *with caveats*. Specific cautions are returned in the result, naming what is uncertain and why.
- **`untrustworthy`** — the packet contradicts itself, or the claim is not supported by the evidence in the packet. Read the cautions before treating this as a "Bridge said no" — it usually means the packet has internal inconsistencies or insufficient evidence, not that the workflow itself is bad.
- **`advisory`** — governance-mode response. Returns structural recommendations rather than a calibrated verdict. See governance-mode docs.

When the evaluator cannot commit to a content verdict because evidence is missing, it returns **`untrustworthy`** paired with cautions like `insufficient_empirical_evidence` and `no_eligible_variant`. That combination is Bridge's canonical "abstention" shape — a first-class outcome, by design. Bridge will not invent evidence to fill a gap. See [`../starter-prompts/interpret-the-verdict.md`](../starter-prompts/interpret-the-verdict.md) for the full mapping.

## 4. The result names what it is bounded to

Every verdict comes with a `bounded_explanation` and a `non_claim` field. The first is the structured reasoning; the second is the explicit statement of what the verdict does *not* claim — typically things like "this is not a regulatory certification", "this does not measure live system traffic", and "this is bounded to the evidence in the submitted packet". Read both before acting on the verdict.

If a verdict is missing one of these fields, that is a bug — open an issue.

## 5. Closing the loop is voluntary, and reciprocal

After the verdict, you make a deployment decision and (some time later) you observe what actually happened. Sharing that outcome — voluntarily, with explicit per-case consent levels — strengthens the calibration of Bridge for the next person who submits. This is how the calibration moves from "operator-controlled testbeds" to broader real-world coverage. The contract for outcome sharing is in [`../CONTRIBUTING.md`](../CONTRIBUTING.md). Default consent level is private (`Level 0`); anything beyond that is an explicit opt-in.

The exchange is honest: you get a verdict, Bridge gets one more measured admissible case, and the public independent-calibration tally stays clean of conflict-of-interest noise.

---

## What this page is *not*

It is not a substitute for reading the verdict carefully. The cautions returned with each verdict are case-specific; this page is general. If your verdict surfaces a caution you do not understand, ask in [Discussions](https://github.com/malishomen/bdc-bridge-passport/discussions) rather than guessing.

It is also not the public claim atlas. The atlas — at [bridge.bdc-hive.com/how-it-works](https://bridge.bdc-hive.com/how-it-works) — is the public-grade summary of what the underlying research line has measured. This page is the operational explanation of how to *use* Bridge.
