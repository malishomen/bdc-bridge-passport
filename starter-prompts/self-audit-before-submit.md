# Starter prompt — Self-audit before submit

A pre-submission checklist that catches the failure modes Bridge would surface as `cautions` anyway. Run this on your draft `packet.json` before the round trip; you will save a verdict cycle and receive a more useful verdict when you do submit.

---

## How to use

Two ways:

1. **As a manual checklist.** Read your packet.json with the questions below open in a side panel. Mark each item; do not submit until all twelve are answered.
2. **As a prompt.** Copy the prompt block below into Claude (claude.ai) or ChatGPT, paste your draft packet, and let the assistant run the audit. Push back if the assistant lets a soft answer slide.

Both modes are valid; the checklist is the same.

---

## The audit

### A. Schema and structural integrity (4 items)

1. **`schema_version` is `"BDC_PACKET_V2"` exactly.** Anything else (`"1.0.0"`, version omitted, custom names) means the packet is not on the canonical schema.
2. **`case_id` is unique to this submission.** Reusing a `case_id` from a previous submission is the most common cause of unintended deduplication.
3. **Every variant in `tested_variants` has a `roles` array whose names appear in `candidate_roles[*].role_name`.** Variants that reference roles not declared at the top level are an internal-inconsistency pattern Bridge will flag.
4. **`tested_variants[*].role_count` equals the length of `tested_variants[*].roles`.** A mismatch is a structural bug — fix locally before submission rather than letting Bridge surface it.

### B. Evidence honesty (5 items)

5. **Every `tested_variants[*].source` is one of the canonical enum values** (`not_implemented`, `inferred`, `inferred_only`, `measured`, `measured_from_historical_report`, `measured_from_historical_report_negative`, `measured_from_raw_traces`, `measured_negative`, `missing`). Custom values canonicalise to `missing`.
6. **No variant has `source: measured*` while its `metrics` object is empty.** If you cannot name the measurement, the evidence-status is not `measured`.
7. **No variant claims `measured_from_raw_traces` when the data is actually a held-out test set.** That bucket is reserved for production-traces evidence.
8. **At least one entry in `known_implementation_limits` names a *specific* limit.** "Some limitations apply" is not a limit; "rule table is hand-authored" or "replay set is offline" is.
9. **`open_questions` includes at least one question you would *prefer not to answer*.** If the questions are all flattering ("how can the system scale further?"), they are not the missing-evidence patterns Bridge would have asked about.

### C. Architecture truth (3 items)

10. **No role with `source: measured*` is actually an LLM call without a downstream deterministic gate.** If the only check on a role's output is the same model that produced it, the role's evidence-status is at most `inferred`, not `measured`.
11. **Every entry in `hard_constraints` is testable in plain English by someone who does not know your codebase.** "Be safe" is not testable; "Never send a reply that fails the deterministic policy gate" is.
12. **`risk_map.highest_risks` are specific enough to write a test for.** Generic risks ("model errors", "edge cases") are not actionable; specific risks ("indemnity_and_liability_per_class_precision_below_target") are.

---

## The prompt (audit-as-prompt mode)

```
You are auditing a draft BDC Bridge packet against a 12-item discipline checklist before submission.

I will paste my draft packet.json below. Your job is to walk the checklist below, item by item, and return:

- For each item: PASS / FAIL / UNCLEAR
- For every FAIL: the specific line or field that fails, and a one-sentence fix suggestion
- For every UNCLEAR: the question I need to answer to resolve it
- A final summary: number of PASSes, FAILs, UNCLEARs

You are not allowed to be polite about FAILs. If a `source: measured` variant has empty metrics, that is a FAIL — call it.

The 12-item checklist:

A. Schema and structural integrity
1. schema_version is "BDC_PACKET_V2" exactly
2. case_id is unique to this submission (or noted as intentionally reused for re-submission)
3. Every tested_variants[*].roles entry appears in candidate_roles[*].role_name
4. tested_variants[*].role_count equals length of tested_variants[*].roles

B. Evidence honesty
5. Every tested_variants[*].source is one of the canonical enum values: not_implemented, inferred, inferred_only, measured, measured_from_historical_report, measured_from_historical_report_negative, measured_from_raw_traces, measured_negative, missing
6. No variant has source: measured* with empty metrics
7. No variant claims measured_from_raw_traces when data is actually a held-out test set
8. At least one known_implementation_limits entry names a specific limit (not generic hedging)
9. open_questions includes at least one question the submitter would prefer not to answer

C. Architecture truth
10. No role with source: measured* is an LLM call without downstream deterministic gate
11. Every hard_constraint is testable in plain English without knowing the codebase
12. risk_map.highest_risks are specific enough to write a test for

Be strict. Bridge will be strict. The point of this audit is to catch what Bridge would surface as cautions anyway.

Now my draft:

<<<paste your draft packet.json here>>>
```

---

## Common audit outcomes

### Mostly PASS, 1-2 UNCLEAR

The packet is in shape. Resolve the UNCLEAR items by either fixing the field or by deciding it is intentionally as drafted, then submit.

### 1-3 FAIL on B-section (evidence honesty)

The packet is over-claiming evidence that does not exist. This is the most common failure mode and is exactly what Bridge will catch and surface as a verdict downgrade. **Do not submit until B-section is clean.** Fix by either downgrading the `source` value to match the actual evidence, or by populating the `metrics` block with the missing measurement.

### Multiple FAILs on C-section (architecture truth)

The packet describes an architecture that is more opinionated than the actual code. Bridge will downgrade the verdict and the `cautions` will name the gap. Submitting will not change the diagnosis; it will just confirm it.

The fix is upstream: either upgrade the architecture (add the deterministic gate, write the testable hard constraints), or update the packet to honestly describe what is there.

### Mostly UNCLEAR

The packet has not been thought through end-to-end. Submit anyway only if you are explicitly seeking design-stage cautions (use [`examples/04-honest-abstain/`](../examples/04-honest-abstain/) as a template); otherwise, run [`prep-your-packet.md`](prep-your-packet.md) first to fill the gaps.

---

## After the audit

- All PASS → submit at [bridge.bdc-hive.com/signup](https://bridge.bdc-hive.com/signup).
- Some FAILs → fix locally, re-audit, then submit.
- After the verdict comes back → use [`interpret-the-verdict.md`](interpret-the-verdict.md) to read it and decide what to do next.
