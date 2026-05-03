# Starter prompt — Prep your packet

A prompt template for Claude or GPT that converts your project description into a draft `packet.json` for **the formal packet evaluation surface** of BDC Bridge (account-based `POST /v1/runs` API).

> If you do not yet have a real workflow with measured metrics — start with the **instant preflight** at [bridge.bdc-hive.com](https://bridge.bdc-hive.com) → "Start instant preflight" instead. That surface accepts a paste-text brief or a single file (no account, no formal schema) and returns a starter package with three architecture variants (`Lean` / `Balanced` / `Guarded`) plus clarification questions. The starter package is *triage and coaching*, not a verdict. Once you have used the preflight to land on the right architecture variant and start collecting real metrics, come back here for the formal packet.

The prompt below is opinionated: it asks the assistant to be honest about evidence limits, not to invent measured variants, and to surface open questions instead of papering over them. That alignment matters — a packet drafted to flatter the formal evaluator is a packet that will receive an `untrustworthy + insufficient_empirical_evidence` response anyway, and you will have spent the round trip for nothing.

---

## How to use

1. Copy the prompt below into Claude (claude.ai) or ChatGPT.
2. Paste your own project description in the spot marked `<<<paste your project here>>>`.
3. Iterate: the assistant will draft `packet.json`; review for honesty before submitting.
4. Validate the output against [`examples/01-minimal-packet/`](../examples/01-minimal-packet/) for shape.
5. Submit via the authenticated `/v1/runs` API (see *API contract* below) or through the [bridge.bdc-hive.com/signup](https://bridge.bdc-hive.com/signup) flow.

## API contract — how the packet is wrapped on submission

Bridge's `POST /v1/runs` endpoint expects the packet wrapped under `input_data.packet_inline.packet_json`. The minimal `curl` shape is:

```bash
TOKEN="bdc_..."   # your Bridge API token
curl -X POST https://bridge.bdc-hive.com/v1/runs \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d "$(jq -n --argjson p "$(cat packet.json)" \
        '{input_data: {packet_inline: {packet_json: $p}}, metadata: {source: "passport-example"}}')"
```

The response returns `202 Accepted` with a `run_id`. Poll `GET /v1/runs/{run_id}/result` to fetch the verdict once `status` reaches `completed`.

**The wrapper is mandatory.** Submitting the packet content directly as `input_data` (without the `packet_inline.packet_json` wrap) routes through the `placeholder` evaluator path and returns a constant `guarded / 0.42 / placeholder_evaluation` response — that means "the schema was accepted but the evaluator could not materialize the packet to disk", not a content verdict.

If you submit through the web UI at [bridge.bdc-hive.com/signup](https://bridge.bdc-hive.com/signup), the UI handles the wrapper for you.

---

## The prompt

```
You are helping me prepare a BDC Bridge packet.

Bridge is a bounded-evaluation service for AI workflows: I describe my workflow as a single structured `packet.json` document, submit it through the authenticated flow at bridge.bdc-hive.com/signup, and receive a deterministic verdict in one of four trust classes (`trustworthy`, `guarded`, `untrustworthy`, `advisory`). Insufficient-evidence packets receive `untrustworthy` paired with cautions like `insufficient_empirical_evidence` — that combination is Bridge's canonical "abstention" shape.

I will paste my project description below. Your job is to produce a single packet.json document that follows the BDC_PACKET_V2 schema:

Top-level fields (all required):
- schema_version: always "BDC_PACKET_V2"
- case_id: snake_case slug, unique to this submission
- system_name: human-readable name
- task_type: "current_runtime_logical_redesign_decision" — this is the default public task_type for deploy/change/keep decisions on a current-runtime workflow. Use it unless I tell you otherwise.
- workflow_summary: 1-2 sentences, plain language, no marketing
- primary_objective: the decision Bridge is being asked to support, framed as a question with a "supported / supported-with-caveats / not supported" answer; avoid the word "safe" (reads as a safety guarantee)
- functional_decomposition: array of {function, description, status} where status is one of "implemented" | "partially_implemented" | "not_implemented"
- hard_constraints: array of strings — things the system MUST NOT do; each must be testable in plain English by someone who does not know my codebase
- soft_constraints: array of strings — things the system SHOULD do
- candidate_roles: array of {role_name, source} — every role that exists or might exist in the workflow, with the evidence-status `source` for that role
- tested_variants: array of {variant_id, name, roles, role_count, description, source, metrics}
- quality_targets: object with measurable thresholds and an abstain_expected boolean
- risk_map: object with highest_risks (would degrade the verdict if materialised) and moderate_risks (cautions only) arrays of strings
- open_questions: array of strings — honest things I genuinely do not know yet (3-5 minimum). Infer missing-evidence questions from the project description; do not invent facts to fabricate questions.
- known_implementation_limits: array of strings — specific operational limits, not generic hedging

Canonical `source` enum (Bridge canonicalises any value into one of these buckets):
- not_implemented — design only; no code, no measurement
- inferred — assumed but not measured
- inferred_only — only inference, no production traces
- measured — default measured bucket
- measured_from_historical_report — sourced from an older report
- measured_from_historical_report_negative — older report; result was negative
- measured_from_raw_traces — measured directly from production traces
- measured_negative — measured; result was negative (preserved-failure honesty: keep canonical, do not rewrite)
- missing — default fallback

Use exactly one of these strings for any `source` field. Anything outside this list canonicalises to `missing`.

Discipline rules — these matter more than completeness:
1. Do not invent measured variants. If I have not actually measured something, the variant's `source` is "not_implemented", "inferred", or "inferred_only" — and you must say so explicitly. Inventing facts is the failure mode you are explicitly hired to prevent.
2. Hard constraints must be testable. "Be safe" is not a hard constraint; "Never send a reply that fails the deterministic policy gate" is.
3. Trust models must reflect reality. If a role is an LLM call with no deterministic gate downstream, the workflow has no gate, and you must say so in functional_decomposition or known_implementation_limits.
4. Open questions are valuable. Surface 3-5 honest open questions inferred from missing-evidence patterns in my description. Do not invent facts to populate them — if the description does not provide enough to infer 3 questions, surface fewer and flag this in the "What I assumed" section.
5. Limits per evidence row must be specific. "Some limitations" is not a limit; "Replay set is offline; live drift not yet measured" is.
6. Match the example shape. The reference example is at github.com/malishomen/bdc-bridge-passport/tree/main/examples/01-minimal-packet — copy the field names and structure exactly.

What Bridge actually does with your draft (so you do not over-claim what it catches):
- Bridge checks consistency within the packet (e.g., variant references roles that do not exist; tested_variants[].source claims `measured` while metrics are empty).
- Bridge may downgrade or flag mismatches and surface them in the verdict's `cautions`.
- Bridge cannot independently verify that an external measurement actually happened — that depends on truthful drafting on my side.

When you draft the document, also produce a short "What I assumed" section at the end listing any field you guessed at, so I can correct you before I submit.

Now my project:

<<<paste your project here>>>
```

---

## What good looks like

A draft from this prompt should hit the following bar before you submit:

- Every `tested_variants` entry has a `metrics` object that names actual measurements (sample size, replay vs. live, what was measured), not generic "tests pass".
- Every `tested_variants[].source` value matches the canonical enum and reflects reality, not aspiration.
- `known_implementation_limits` names specific limits, not generic hedging.
- `open_questions` includes at least one question you would *prefer not to answer* — those are the ones a reviewer would have asked anyway.
- `hard_constraints` are testable in plain English by someone who does not know your codebase.
- A role whose only check is an LLM call with no downstream deterministic gate is honestly described that way; nothing in the packet implies a gate that does not exist.

If the draft does not hit this bar, push back on the assistant: *"You are flattering the system. Redo with the discipline rules in mind."* That usually fixes it.

---

## Common drafting mistakes the prompt prevents

| Mistake | What happens at Bridge | What the prompt enforces |
|---|---|---|
| Listing aspirational variants as `measured` | Bridge checks consistency within the packet; `measured` source with empty `metrics` triggers cautions or downgrade | Discipline rule #1 forces honest `source` values |
| "Trustworthy LLM" framing on a bare LLM call | Trust-model mismatch with declared roles → verdict at best `guarded` with cautions | Discipline rule #3 forces honest description of the missing gate |
| Hand-wave hard constraints ("be safe", "be helpful") | Bridge cannot reason about untestable constraints → verdict abstains or downgrades | Discipline rule #2 forces testable constraint phrasing |
| No open questions | Bridge surfaces missing-evidence patterns as cautions anyway | Discipline rule #4 forces 3-5 honest open questions inferred from the description |

---

## Next steps after you have a draft

- Cross-check against [`examples/01-minimal-packet/`](../examples/01-minimal-packet/) for shape.
- (Once it ships) Run [`starter-prompts/self-audit-before-submit.md`](self-audit-before-submit.md) on your draft.
- Submit at [bridge.bdc-hive.com/signup](https://bridge.bdc-hive.com/signup).
- (Once it ships) After receiving the verdict, read [`starter-prompts/interpret-the-verdict.md`](interpret-the-verdict.md) before acting on it.
