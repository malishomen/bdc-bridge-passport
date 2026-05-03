# BDC Bridge Passport

**A starter kit for getting a bounded [BDC Bridge](https://bridge.bdc-hive.com) verdict on your AI workflow.**

> What you bring with you to cross BDC Bridge — packet examples, starter prompts, and the few hard rules that decide whether your AI workflow gets a `trustworthy`, `guarded`, or `untrustworthy` verdict.

**BDC Bridge** is a bounded-evaluation service for agentic AI workflows. You submit a packet describing your roles, tools, and evidence; Bridge runs a deterministic evaluation and returns a verdict in one of four trust classes (`trustworthy`, `guarded`, `untrustworthy`, `advisory`). When the evidence is insufficient for a content verdict, Bridge returns `untrustworthy` paired with cautions like `insufficient_empirical_evidence` — that combination is how Bridge expresses "I cannot evaluate this." See [`starter-prompts/interpret-the-verdict.md`](starter-prompts/interpret-the-verdict.md) for the full mapping.

This repository — *Passport* — is the smallest possible thing that gets you from "I have an AI workflow" to "I have a Bridge verdict and a documented reason for it."

---

## What this repo gives you

- **Examples** — synthetic packets demonstrating valid shapes (minimal, multi-role, evidence-bundle, design-stage). All four currently return `untrustworthy + insufficient_empirical_evidence` from the live evaluator because they carry placeholder metrics rather than real production evidence — a feature, not a bug. Walkthroughs explain *why* each example exists and what a real packet of that shape would do differently.
- **Starter prompts** — Claude / GPT prompt templates that convert your project into a Bridge packet without you reading the schema cold.
- **FAQ** — what Bridge measures, what it explicitly does *not* claim, and how to read the verdicts.
- **A path** — submit → verdict → optional deployment-outcome report. The last step is voluntary and feeds expanded calibration.

This repo is the *product passport*. The broader research line lives separately at [bdc-hive.com](https://bdc-hive.com); see [`faq/research-line.md`](faq/research-line.md) for a controlled overview.

---

## Five-minute start

1. Read [`faq/what-is-bridge.md`](faq/what-is-bridge.md) — three short paragraphs on what Bridge does and why.
2. Open [`examples/01-minimal-packet/`](examples/01-minimal-packet/) and look at `packet.json`. Six fields, ~20 lines.
3. Use [`starter-prompts/prep-your-packet.md`](starter-prompts/prep-your-packet.md) with Claude or GPT to convert your own project into the same shape.
4. Create an account at **[bridge.bdc-hive.com/signup](https://bridge.bdc-hive.com/signup)** and submit your packet. Optional context intake is available at [`/request-access`](https://bridge.bdc-hive.com/request-access). You will receive a request ID and, after evaluation, a verdict.
5. Read [`starter-prompts/interpret-the-verdict.md`](starter-prompts/interpret-the-verdict.md) before acting on the result.

If you get stuck: [open a Discussion](https://github.com/malishomen/bdc-bridge-passport/discussions) or check [`faq/packet-troubleshooting.md`](faq/packet-troubleshooting.md).

---

## What Bridge will and will not say

Bridge **will**:

- Return a deterministic verdict on the packet you submit.
- Cite which evidence supported the verdict and which did not.
- **Refuse** to issue a `trustworthy` verdict when the packet does not contain enough evidence to support one. Refusal is a first-class outcome, not an error.
- Document the verdict so you can reproduce it.

Bridge **will not**:

- Certify your system. There is no certificate, seal, or compliance stamp.
- Guarantee deployment safety. A `trustworthy` verdict is bounded to the evidence you submitted.
- Replace human judgment. The verdict is one input. The deploy decision is yours.
- Speak to legal, regulatory, or accreditation requirements.

If you are looking for a certifying body, Bridge is the wrong tool. If you are looking for a structured second opinion before you deploy, this is what it is built for.

---

## Honesty about the calibration

Bridge currently runs on a **baseline calibration** built from real but operator-controlled testbeds. That calibration is robust within those systems and bounded outside them. The repo's `faq/research-line.md` explains exactly which numbers are public, what is open, and how documented third-party deployments contribute to expanded calibration.

The short version: every real deployment outcome you choose to share strengthens the system for the next person who submits.

---

## Contribute a deployment outcome

If you submit a packet, get a verdict, and then make a deployment decision, you can voluntarily share the outcome. The route depends on your consent level — **the privacy boundary is load-bearing.**

- **Level 0 (private, default):** email [`danil@bdc-hive.com`](mailto:danil@bdc-hive.com) with subject `[outcome-private]`. **Do not** use GitHub Issues or Discussions for Level 0 content — those surfaces are public. This is the only channel for Level 0.
- **Level 1 (anonymised summary, public-safe):** open a [`deployment-outcome-share`](https://github.com/malishomen/bdc-bridge-passport/issues/new?template=deployment-outcome-share.yml) issue with the request ID, the verdict, your decision, and what actually happened — anonymised, no identifying metadata.
- **Level 2 (attributed case, public):** same channel as Level 1, plus an attribution text block you specify.
- **Ongoing-thread variant** (any public level): post in [Deployment Outcomes](https://github.com/malishomen/bdc-bridge-passport/discussions) for outcomes still unfolding.

The ask: be honest about the actual outcome, including outcomes that *contradict* Bridge's verdict. Those are the most valuable.

The promise: nothing identifying gets published without your explicit per-case consent. The default is Level 0 (private email); anything public requires an explicit opt-in. Conflict-of-interest cases (any financial or operational relationship with BDC Bridge) stay at Level 0 by rule.

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the full contract — route table, withdrawal rules, and what dishonest looks like.

---

## Repository structure

```
.
├── examples/             # synthetic packets — minimal, multi-role, evidence-bundle, honest-abstain
├── starter-prompts/      # Claude / GPT templates for prep, self-audit, interpretation, outcome reporting
├── faq/                  # 8 short FAQs covering value, mechanics, limits, abstention, pricing, research line
├── .github/              # issue + discussion templates for case sharing
├── CONTRIBUTING.md       # how to contribute outcomes, examples, and corrections
├── CHANGELOG.md          # versioned passport releases
└── LICENSE               # MIT
```

---

## Versioning

This repository is versioned. Examples, prompts, and FAQs may evolve as Bridge does; breaking changes to packet structure are noted in [`CHANGELOG.md`](CHANGELOG.md). Pin to a tagged release if you are scripting against the example formats.

Current status: **v0.1.0 ready to tag** — all pre-release gates passed. L0 pipeline smoke and L1 verdict smoke both confirmed against the live `bridge.bdc-hive.com` evaluator on 2026-05-03. The example READMEs document the *actual* evaluator response on each synthetic packet (an honest `untrustworthy + insufficient_empirical_evidence` shape, not aspirational predictions) and link to the API contract documentation in [`starter-prompts/prep-your-packet.md`](starter-prompts/prep-your-packet.md).

---

## Live service

- Public BDC overview: **[bdc-hive.com](https://bdc-hive.com)**
- Bridge product surface: **[bridge.bdc-hive.com](https://bridge.bdc-hive.com)**
- Bridge health endpoint: **[bridge.bdc-hive.com/v1/health](https://bridge.bdc-hive.com/v1/health)**
- How it works: **[bridge.bdc-hive.com/how-it-works](https://bridge.bdc-hive.com/how-it-works)**

---

## License

MIT. See [`LICENSE`](LICENSE).
