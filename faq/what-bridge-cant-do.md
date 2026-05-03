# What BDC Bridge cannot do

The honest non-claim list. Read before acting on any verdict, and especially before relaying a verdict to a stakeholder who might mistake it for something it is not.

---

## Bridge does not certify your system

There is no certificate. There is no seal. There is no compliance attestation. A `trustworthy` verdict from Bridge is **not** a regulatory or legal artefact, and it does not satisfy any external audit, accreditation, or certification body's requirements.

If a third party (a customer, a regulator, an investor) asks for "a Bridge certification", the correct answer is: "Bridge does not certify; you can share the verdict and the bounded reasoning, but it is not a substitute for whatever the third party actually needs."

## Bridge does not guarantee deployment safety

A `trustworthy` verdict means the packet supports the claim within its bounded evidence. The evidence is whatever you submitted. If the packet was incomplete, the verdict is incomplete with it. If the production environment differs from the packet's assumptions, the verdict does not transfer.

Bridge cannot guarantee that the system will be safe in production, will not regress, will not encounter inputs outside its tested distribution, will not interact badly with downstream systems, or will not be subverted by users. Treat the verdict as one structured input to your deployment decision, not as the deployment decision itself.

## Bridge does not replace human judgment

The verdict is a structured second opinion. The deploy decision is yours. Bridge cannot weigh business context, customer relationships, regulatory exposure, organisational risk appetite, or the dozen other things a human is carrying when they decide whether to ship.

Where Bridge is useful: it tells you whether the *architecture* you wrapped around your model is reaching outside its evidence boundary. Where Bridge is not useful: deciding whether you *should* be doing this in the first place.

## Bridge does not speak to legal, regulatory, or accreditation requirements

Compliance with GDPR, SOC 2, HIPAA, ISO 27001, the EU AI Act, FDA guidance, financial-industry oversight, or any other formal regime is out of scope. Bridge has nothing useful to say about whether your system meets those requirements, and a `trustworthy` verdict does not imply any of them.

If your context requires formal compliance, you need a certifying body or regulated auditor — not Bridge.

## Bridge is not a runtime monitor

Bridge evaluates the packet you submit. It does not watch your live traffic, alert on production anomalies, or observe how your system behaves over time. Once you deploy, Bridge has no further visibility into your system unless you submit a new packet (or share a deployment outcome via [`../CONTRIBUTING.md`](../CONTRIBUTING.md)).

For runtime observability use APM, observability, and SIEM-class tooling. Bridge sits one layer earlier — at the architecture-evaluation layer.

## Bridge does not benchmark your model

Bridge does not run your model against a held-out test set, score it on a leaderboard, or compare it to other models. Model-quality benchmarking is a different layer — the model provider's playground, a model-eval framework, or a benchmark suite does that.

Bridge is reading the *architecture you put around the model*, not the model itself.

## Bridge cannot recover from a dishonest packet

Bridge can catch **internal inconsistency** within the packet — for example, a variant that claims `source: measured` while its `metrics` are empty, or a variant that references a role that does not appear in `candidate_roles`. Those mismatches surface in the verdict's `cautions` or downgrade the verdict.

Bridge **cannot** independently verify that an external measurement actually happened. If the packet asserts a 10,000-sample replay that was actually a 10-sample local test, Bridge has no way to detect that from the packet alone. That class of dishonesty is caught — if at all — by the calibration loop, which depends on truthful deployment-outcome reports later.

This is why the packet-drafting discipline in [`../starter-prompts/prep-your-packet.md`](../starter-prompts/prep-your-packet.md) matters. A flattering packet is a packet that wastes a round trip.

## Bridge does not generalise to unmeasured architectures

The bounded mechanisms behind Bridge were validated on specific architectural patterns. Patterns that have not been measured against those mechanisms — wildly multi-modal, adversarial-by-design, embodied/robotic, or otherwise outside the evaluator's scope — will likely receive `untrustworthy` with envelope-mismatch cautions or `guarded` with low-confidence cautions. That is the system honestly admitting its boundary, not failing.

If you submit a packet outside the measured envelope, do not infer that "Bridge said no". Read the cautions; they will say something closer to "this packet is outside the calibrated envelope, the verdict is not load-bearing".

---

## What Bridge *can* do

For balance — see [`what-is-bridge.md`](what-is-bridge.md). The short version: it returns a structured, deterministic, second-opinion verdict on whether your AI workflow's *architecture* is reaching outside the evidence you have for it. Within that scope, it is useful. Outside that scope, the answer is "use a different tool."
