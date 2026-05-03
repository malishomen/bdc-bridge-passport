# Changelog

All notable changes to `bdc-bridge-passport` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

Initial passport scope — to be tagged as `v0.1.0` once all referenced files are present and the README's five-minute start works end-to-end.

### Planned for v0.1.0

The minimum self-contained content required to:

- explain what BDC Bridge does and what it deliberately does not do;
- onboard a new user from "I have an AI workflow" to "I have a Bridge verdict";
- accept voluntary deployment-outcome reports under explicit per-case consent;
- support every link the README points at (no broken cross-references on day one).

#### Discipline contract (in staging)

- `README.md`
- `LICENSE` (MIT)
- `CONTRIBUTING.md` — full contract for outcome reports, documentation corrections, and synthetic examples; consent levels (0 / 1 / 2) explicitly defined.
- `faq/what-is-bridge.md`
- `faq/research-line.md`
- `.github/ISSUE_TEMPLATE/deployment-outcome-share.yml`

#### Practical content (pending draft)

- `examples/01-minimal-packet/` — smallest valid packet + walkthrough.
- `examples/02-multi-role-packet/` — two-role pattern with dependencies.
- `examples/03-with-evidence-bundle/` — full manifest + evidence pieces.
- `examples/04-honest-abstain/` — case where abstention is the correct verdict.
- `starter-prompts/prep-your-packet.md` — Claude / GPT template for converting a project into a packet.
- `starter-prompts/self-audit-before-submit.md` — pre-submission checklist.
- `starter-prompts/interpret-the-verdict.md` — how to read each verdict and decide what to do next.
- `starter-prompts/post-deploy-report.md` — outcome-reporting template.
- `faq/how-it-works.md` — short evaluator-flow walkthrough.
- `faq/what-bridge-cant-do.md` — non-claim list mirrored on the public claim atlas.
- `faq/why-bridge-might-refuse.md` — abstention-as-feature explanation.
- `faq/packet-troubleshooting.md` — common errors and fixes.
- `faq/pricing-and-access.md` — current state of submission gating and cost.
- `.github/ISSUE_TEMPLATE/question.yml` — generic question template.
- `.github/ISSUE_TEMPLATE/packet-help.yml` — packet construction help template.
- `.github/DISCUSSION_TEMPLATE/deployment-outcomes.yml` — ongoing outcome thread.

### Pre-release gates (must all hold before tagging `v0.1.0`)

- **Cross-reference integrity.** No public release will be tagged while any README, FAQ, CONTRIBUTING, or starter-prompt cross-reference points at a missing file.
- **L0 pipeline smoke test (PASSED 2026-05-03).** **This is a pipeline smoke, not a verdict smoke.** All four example packets (`01-minimal-packet`, `02-multi-role-packet`, `03-with-evidence-bundle`, `04-honest-abstain`) were submitted through the live authenticated flow at `bridge.bdc-hive.com/v1/runs`. Pipeline confirmed: `POST` returns `202 Accepted` with a `run_id`; `GET /v1/runs/{id}` returns `completed`; `GET /v1/runs/{id}/result` returns a schema-conformant `RunResultResponse` payload. **Verdict-side claims (the "expected verdict" band each example README predicts) are *not* proven by L0** — new accounts currently route through a `tier0` placeholder evaluator that returns `guarded / confidence 0.42 / cautions=[placeholder_evaluation]` regardless of packet content. The example READMEs' expected verdicts apply only on the full evaluator tier (see `faq/pricing-and-access.md` for the elevation path). Future verdict-smoke (L1) on a full-evaluator tier is a separate pre-tag gate; L0 establishes only that the schema is accepted and the pipeline is reachable end-to-end.
- **Final red-flag sweep.** Last sweep before tag must show zero hits across: internal R-codes / T-codes / EXP-IDs, mechanism taxonomy, owner-operated testbed names, family/storyai mentions, funding-source mentions, and internal infrastructure references.
- **Voice sweep.** No `we` / `us` / `our` in body content (file names and explicitly attributed quoted speech excluded).

### Notes

- The repository sits in the **product contour** of the BDC project. The broader research contour lives at [bdc-hive.com](https://bdc-hive.com); this repo links to it only as a controlled supporting reference.
- Spine numbers (gate counts, mechanism counts, calibration values) are sourced from the upstream BDC research line and updated only when the upstream live state changes.
