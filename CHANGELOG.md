# Changelog

All notable changes to `bdc-bridge-passport` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(no pending changes — `v0.1.1` ready to tag)

## [0.1.1] — 2026-05-03 (later)

### Two-surface architecture documented (browser-preflight verification)

A live browser walkthrough of `bridge.bdc-hive.com` after the `v0.1.0` tag uncovered that the public landing page promotes a **two-surface architecture** the v0.1.0 README under-documented:

- **Instant preflight** at `/request-access` — no-account triage flow that returns a *starter package* (Evidence basis, Specificity, Action confidence, three starter architecture variants `Lean` / `Balanced` / `Guarded`, clarification questions). Documented in v0.1.0 only as "optional context intake" — that framing was wrong; this is the *primary public CTA* on the landing page.
- **Formal packet evaluation** at `/v1/runs` — account-required structured-verdict flow with `RunResultResponse` (trust class, confidence, cautions). Most of the existing repo content (examples, FAQ, starter prompts) is written for this surface.

### Files updated

- `README.md` — "Five-minute start" replaced with "Two paths into Bridge" section explicitly describing both surfaces; added vocabulary note about `Guarded` appearing in both surfaces with different meanings (architecture starter variant vs. trust class).
- `faq/pricing-and-access.md` — "How access works" rewritten to document both surfaces side-by-side, including the privacy notice from the instant-preflight page; added a "Which surface fits you" decision table.
- `faq/what-is-bridge.md` — short answer rewritten to mention both surfaces; clarified that the FAQ describes the formal packet evaluation specifically.
- `faq/how-it-works.md` — opening paragraph clarified that this page describes the formal packet evaluation; pointer to `pricing-and-access.md` for the instant preflight.
- `starter-prompts/prep-your-packet.md` — opening clarified that the prompt is for the formal packet flow; explicit pointer to instant preflight for users without measured metrics yet.

### Verification

- Internal-link integrity preserved (all cross-references still resolve).
- Red-flag sweep clean (no R-codes, T-codes, EXP-IDs, mechanism taxonomy, owner-operated testbed names, family/storyai mentions, funding-source mentions, internal infrastructure references).
- Voice sweep clean (no `we` / `us` / `our` in body content).
- Browser walkthrough covered: `/`, `/signup`, `/how-it-works`, `/request-access`, `/request-confirmed`, `/request-auto-start` — all routes returned expected pages.
- Live preflight submitted with `examples/01-minimal-packet/packet.json` content as brief — returned `req-d3a2e32601cd` with structured starter package (Evidence basis = "Brief only", Specificity = Low, three architecture variants Lean / Balanced / Guarded with one recommended).

### What did not change

- No schema change.
- No API contract change.
- No example `packet.json` content change.
- No CONTRIBUTING.md consent ladder change.
- No issue/discussion template change.

This is a documentation-accuracy patch — fixing user-facing claims to match observed product UX.

## [0.1.0] — 2026-05-03

Initial passport release. The minimum self-contained content required to:

- explain what BDC Bridge does and what it deliberately does not do;
- onboard a new user from "I have an AI workflow" to "I have a Bridge verdict";
- accept voluntary deployment-outcome reports under explicit per-case consent;
- support every link the README points at (no broken cross-references on day one).

### Added

- `README.md` — entry point with hero, five-minute start, non-claim list, and outcome-share CTA.
- `LICENSE` — MIT.
- `CONTRIBUTING.md` — full contract for outcome reports, documentation corrections, and synthetic examples; consent levels (0 / 1 / 2) explicitly defined.
- `faq/what-is-bridge.md` — plain-English value proposition.
- `faq/how-it-works.md` — five-paragraph evaluator-flow walkthrough.
- `faq/what-bridge-cant-do.md` — non-claim list mirrored on the public claim atlas.
- `faq/why-bridge-might-refuse.md` — explanation of how Bridge expresses "abstention" via `untrustworthy + insufficient_empirical_evidence` cautions.
- `faq/packet-troubleshooting.md` — common errors and fixes.
- `faq/pricing-and-access.md` — current state of submission gating and cost.
- `faq/research-line.md` — controlled overview of the broader BDC research line.
- `examples/01-minimal-packet/` — smallest valid `BDC_PACKET_V2` packet + walkthrough.
- `examples/02-multi-role-packet/` — two-role pattern with dependencies.
- `examples/03-with-evidence-bundle/` — full manifest + evidence pieces.
- `examples/04-honest-abstain/` — design-stage packet (all variants `not_implemented`).
- `starter-prompts/prep-your-packet.md` — Claude / GPT template for converting a project into a packet, with `POST /v1/runs` API contract and curl example.
- `starter-prompts/self-audit-before-submit.md` — pre-submission checklist.
- `starter-prompts/interpret-the-verdict.md` — how to read each verdict and decide what to do next.
- `starter-prompts/post-deploy-report.md` — outcome-reporting template.
- `.github/ISSUE_TEMPLATE/deployment-outcome-share.yml` — public-only outcome share form (Level 1 / Level 2).
- `.github/ISSUE_TEMPLATE/question.yml` — generic question template.
- `.github/ISSUE_TEMPLATE/packet-help.yml` — packet construction help template.
- `.github/DISCUSSION_TEMPLATE/deployment-outcomes.yml` — ongoing outcome thread.

### Pre-release gates verified before tag

- **Cross-reference integrity** — all internal links resolve.
- **L0 pipeline smoke** — `POST /v1/runs` accepts the `BDC_PACKET_V2` schema; full pipeline reachable.
- **L1 verdict smoke** — submitting via the `input_data.packet_inline.packet_json` wrapper reaches the full `bdc_designer_v2` evaluator path. Verdict baseline captured: every synthetic example returns `untrustworthy / 0.12 / low / cautions=[insufficient_empirical_evidence, no_eligible_variant, broad_search_required, low_confidence_recommendation]`. Correct, honest evaluator behaviour for synthetic placeholder metrics.
- **Trust-class enum verified** — Bridge has four trust classes (`trustworthy` / `guarded` / `untrustworthy` / `advisory`). No separate `abstention` class.
- **Red-flag sweep** clean.
- **Voice sweep** clean.
- **Privacy boundary** — Level 0 outcome reports route via email only; GitHub Issues/Discussions are Level 1/2 only.

### Notes

- The repository sits in the **product contour** of the BDC project. The broader research contour lives at [bdc-hive.com](https://bdc-hive.com); this repo links to it only as a controlled supporting reference.
- Spine numbers (gate counts, mechanism counts, calibration values) are sourced from the upstream BDC research line and updated only when the upstream live state changes.
