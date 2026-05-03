# What is BDC Bridge?

**Short answer.** Bridge is a structured second opinion on whether your AI workflow is reaching outside its capability envelope. It has two surfaces:

- **Instant preflight** (no account, paste a brief or attach one file at [`/request-access`](https://bridge.bdc-hive.com/request-access)) — returns a *starter package*: an `Evidence basis` indicator, a `Specificity` rating, three suggested starter architecture variants (`Lean` / `Balanced` / `Guarded`) with one recommended, and clarification questions to refine. Use this when you are not yet sure whether Bridge fits your workflow.
- **Formal packet evaluation** (account required, `POST /v1/runs` with `BDC_PACKET_V2` schema) — returns a *structured verdict* in one of four trust classes (`trustworthy`, `guarded`, `untrustworthy`, `advisory`). When evidence is insufficient for a content verdict, Bridge returns `untrustworthy` paired with cautions like `insufficient_empirical_evidence`; that combination is the canonical "abstention" shape. Use this when you have a real workflow with real metrics and need a verdict you can defend.

This FAQ describes the formal packet evaluation. For the instant preflight, see [`pricing-and-access.md`](pricing-and-access.md). For verdict interpretation, see [`../starter-prompts/interpret-the-verdict.md`](../starter-prompts/interpret-the-verdict.md).

---

## The longer version

Most evaluation tools tell you what your model *said*. Bridge is built to tell you whether the *architecture you wrapped around the model* is reaching outside the evidence you actually have for it.

Concretely:

- You create an account at [bridge.bdc-hive.com/signup](https://bridge.bdc-hive.com/signup) and submit a packet through the authenticated flow. Optional context intake is available at [`/request-access`](https://bridge.bdc-hive.com/request-access) for cases that benefit from a separate intake step. The packet describes the workflow: roles, who they trust, what artefacts they produce, and what evidence backs each claim.
- Bridge runs a deterministic evaluation. The evaluation is bounded — it does not invent evidence and it does not interview your code at runtime. It reads what you gave it and decides whether the packet supports the claim you are making.
- You get one of four outcomes:
  - `trustworthy` — packet supports the claim within its bounded evidence.
  - `guarded` — packet supports the claim with caveats; specific cautions are returned.
  - `untrustworthy` — packet contradicts itself or the claim is not supported.
  - **Abstention** — Bridge refuses to issue a verdict because the evidence is insufficient. This is a first-class outcome, not a tool failure.

---

## Why abstention is the design choice, not a bug

Most production AI systems fail not because the model was wrong, but because *something acted confidently outside the evidence boundary*. An agent answered a question it should have refused. A workflow shipped a recommendation that was not backed by a check it claimed to run.

Bridge encodes one rule into production code: **no claim, no deploy** — refuse to recommend when the evidence is insufficient. If you submit an empty packet, you get `untrustworthy + insufficient_empirical_evidence + no_eligible_variant` cautions — Bridge's canonical "abstention" shape, not a guess. If you ship without that abstention rule, the cost shows up later, often in production, often quietly.

The design is opinionated. If your tooling philosophy is "always return something," Bridge is not your friend. If your philosophy is "honest answers, including 'I don't know,'" it might be.

---

## What it is *not*

- **Not a certifying body.** Bridge does not issue certificates, seals, or compliance attestations. A `trustworthy` verdict from Bridge is not a regulatory or legal artefact.
- **Not a guarantee.** A `trustworthy` verdict is bounded to the evidence in your packet. If the packet was incomplete, the verdict is incomplete with it.
- **Not a replacement for human judgment.** The verdict is one input. The deploy decision is yours.
- **Not a runtime monitor.** Bridge evaluates the packet you submit, not your live system traffic.

See [`what-bridge-cant-do.md`](what-bridge-cant-do.md) for the full non-claim list.

---

## Who it is for

Bridge is most useful for:

- **Solo founders and small AI teams** shipping production agents who want a structured external check before deploy.
- **AI engineers** who already have an internal review process and want a second-pass that does not share their assumptions.
- **Researchers and consultants** who need to document the boundary between what their architecture supports and what it does not.

Bridge is not built for:

- One-off prompt evaluations (use the model provider's playground).
- Compliance audits (use a certifying body).
- Live security monitoring (use SIEM-class tooling).

---

## Pricing

Currently free. Primary submission path is the authenticated flow after account creation at [bridge.bdc-hive.com/signup](https://bridge.bdc-hive.com/signup); `/request-access` is available as an optional context-intake step. See [`pricing-and-access.md`](pricing-and-access.md) for the current state.

---

## Next steps

- Look at [`examples/01-minimal-packet/`](../examples/01-minimal-packet/) to see what a packet looks like.
- Use [`starter-prompts/prep-your-packet.md`](../starter-prompts/prep-your-packet.md) to convert your own project.
- Read [`research-line.md`](research-line.md) if you want context on what Bridge is built on.
