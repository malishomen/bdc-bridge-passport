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

### Pre-release gates

- **Cross-reference integrity (PASSED).** All README, FAQ, CONTRIBUTING, and starter-prompt cross-references resolve to present files.
- **L0 pipeline smoke (PASSED 2026-05-03).** All four example packets accepted by `POST /v1/runs` with HTTP 202; `GET /v1/runs/{id}/result` returns schema-conformant `RunResultResponse`. Confirms schema + pipeline; not a verdict claim.
- **L1 verdict smoke (PASSED 2026-05-03 — corrected wrapper).** All four example packets, submitted via the **`input_data.packet_inline.packet_json` wrapper** (the actual public API contract), reach the full `bdc_designer_v2` evaluator path (`evaluation_mode: native_evaluation`). Verdict baseline captured: every synthetic example returns `untrustworthy / 0.12 / low / cautions=[insufficient_empirical_evidence, no_eligible_variant, broad_search_required, low_confidence_recommendation]`. **This is the correct, honest evaluator behaviour** — synthetic packets do not carry real production evidence, so the evaluator refuses to approve them via a `guarded` or `trustworthy` verdict and surfaces specific cautions naming the gap. The example README "expected verdict" sections have been rewritten to reflect this actual behaviour rather than aspirational predictions.
- **Trust-class enum verified.** Bridge has four trust classes — `trustworthy / guarded / untrustworthy / advisory`. There is **no separate `abstention` trust class.** What reads as abstention is `untrustworthy` paired with cautions like `insufficient_empirical_evidence`. All passport content has been corrected to reflect this canonical 4-class system.
- **Final red-flag sweep.** Zero hits across internal R-codes / T-codes / EXP-IDs, mechanism taxonomy, owner-operated testbed names, family/storyai mentions, funding-source mentions, internal infrastructure.
- **Voice sweep.** No `we` / `us` / `our` in body content (file names and explicitly attributed quoted speech excluded).
- **Privacy boundary.** Level 0 outcome reports route via email only; GitHub Issues/Discussions are Level 1/2 only.

### v0.1.0 ready-to-tag state

All gates above hold. The `v0.1.0` tag may be applied.

### Notes

- The repository sits in the **product contour** of the BDC project. The broader research contour lives at [bdc-hive.com](https://bdc-hive.com); this repo links to it only as a controlled supporting reference.
- Spine numbers (gate counts, mechanism counts, calibration values) are sourced from the upstream BDC research line and updated only when the upstream live state changes.
