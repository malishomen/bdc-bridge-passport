# Starter prompt — Post-deploy report

A template for the deployment-outcome report you optionally share back via [`CONTRIBUTING.md`](../CONTRIBUTING.md). Use the prompt below to convert a rough description of what actually happened in production into a structured report at your chosen consent level.

The contract for outcome sharing — including the Level 0 / Level 1 / Level 2 consent ladder and the COI handling rules — is in [`CONTRIBUTING.md`](../CONTRIBUTING.md). Read that first; the prompt below is just a drafting aid.

---

## When to use this

After all of the following are true:

- You submitted a packet through [bridge.bdc-hive.com/signup](https://bridge.bdc-hive.com/signup) and received a verdict (or a tier0 placeholder response).
- You then made a real deployment decision (deployed / refused / deferred / partial).
- Some time has passed and you can describe what actually happened.

If you are still inside the deployment window or have not yet observed the outcome, do not draft this report yet. Premature reports are not accepted into the calibration record.

---

## How to use the prompt

1. Copy the prompt below into Claude (claude.ai) or ChatGPT.
2. Paste your rough notes about the verdict, decision, and outcome in the spot marked `<<<paste your notes here>>>`.
3. **Decide your consent level first** (the prompt asks the assistant to draft for that specific level):
   - **Level 0 (private)** — the structured draft will be ready to **email** to [`danil@bdc-hive.com`](mailto:danil@bdc-hive.com). Do not paste it anywhere public.
   - **Level 1 (anonymised summary)** — the structured draft will be ready to paste into the [Deployment outcome share](https://github.com/malishomen/bdc-bridge-passport/issues/new?template=deployment-outcome-share.yml) issue template (public).
   - **Level 2 (attributed case)** — same as Level 1, with attribution text included.
4. The assistant will produce one of the three drafts based on your declared consent level.

---

## The prompt

```
You are helping me draft a BDC Bridge deployment-outcome report.

I will declare a consent level and paste rough notes about my Bridge submission, deployment decision, and actual outcome below. Your job is to produce a structured report appropriate for the declared consent level.

Consent level — read first, drives the output route:

- Level 0 (PRIVATE): the report will be sent via email to danil@bdc-hive.com. Output is plain text suitable for an email body.
- Level 1 (ANONYMISED SUMMARY, public): the report will be pasted into the public Deployment outcome share issue template at github.com/malishomen/bdc-bridge-passport. Output is keyed to that form's fields.
- Level 2 (ATTRIBUTED CASE, public): same as Level 1 plus an attribution text block.

If I do not declare a consent level explicitly in my notes, default to Level 0 and produce the email-ready format.

Output structure (same fields for all three levels — the wrapping format differs):

1. Bridge request ID — exactly as returned (format: run_<uuid>). Skip if I do not provide one.
2. Verdict received — one of: trustworthy / guarded / untrustworthy / advisory / placeholder (tier0). If the response was untrustworthy paired with cautions like insufficient_empirical_evidence / no_eligible_variant, that is Bridge's canonical "abstention" shape; report it as untrustworthy and note the cautions in the outcome notes. If placeholder/tier0, note that this report is about the deployment decision made anyway, not about a content verdict.
3. Deployment decision — one of: deployed (full) / deployed (partial / staged rollout) / deferred / refused / other. If "other", explain in one sentence.
4. What actually happened — plain English, 3-6 sentences. Cover:
   - what worked
   - what did not
   - whether the actual outcome supported or contradicted the verdict
   - any surprises
   - any deployment-context factors (vs. evidence-bundle conditions in the original packet)
5. Outcome alignment — one of: matched / contradicted / ambiguous. If ambiguous, explain in one sentence why.
6. Redaction or context notes — anything I want flagged, redacted, or noted for the operator.
7. (Level 2 only) Attribution text — the exact attribution string I want published.

Discipline rules — these matter more than completeness:

1. Do not soften the outcome to fit a narrative. If the deployment failed because the verdict was wrong, say so explicitly. Outcomes that contradict the verdict are the most valuable data points.
2. Do not retroactively change the deployment decision to match the actual result. If I deployed and it failed, the decision is "deployed", not "deployed cautiously" or "partial rollout".
3. CRITICAL — if there is any financial or operational relationship between me and BDC Bridge or its operator, force the consent level to Level 0 (email route) regardless of what I declared. Do not produce a Level 1 or Level 2 draft for a COI case. Output a one-line note explaining why the level was downgraded so I can review.
4. CRITICAL — for Level 1 or Level 2, the public-surface fields must contain NO identifying information about real customers, employees, or proprietary architecture. Generic placeholders only ("a saas vendor", "a customer-support workflow"). If the honest outcome cannot be told without identifying information, downgrade to Level 0 and note why.
5. If I cannot tell whether the outcome supports or contradicts the verdict, write "ambiguous" rather than guessing. Ambiguous outcomes are useful research signal too.
6. Do not invent facts to round out missing fields. If I did not give you a request ID, say "request ID not provided" rather than fabricating one. If I did not describe the outcome in detail, say "outcome detail limited" rather than embellishing.
7. Stay under ~400 words total for the structured fields. For Level 0 emails the body can include a brief opening sentence, but the structured fields stay tight.

When you produce the draft, also produce a short "What I assumed or extrapolated" section at the end listing anything you guessed at, so I can correct you before sending. Then output a one-line note: "ROUTE: email" (Level 0) or "ROUTE: public issue form" (Level 1/2).

My consent level: <<<state Level 0 / Level 1 / Level 2 here, or leave blank for Level 0 default>>>

Now my notes:

<<<paste your notes here>>>
```

---

## What good looks like

A draft from this prompt should:

- Name the actual outcome, including outcomes that contradict the verdict.
- Use the canonical alignment word (`matched` / `contradicted` / `ambiguous`).
- Default to Level 0 unless the notes explicitly indicate a higher consent.
- Include enough deployment-context information that the operator can decide whether the outcome is informative for the calibration loop.
- Stay short — long outcome reports are a sign of narrative-fitting, not signal.

---

## Common drafting mistakes the prompt prevents

| Mistake | Why it matters | What the prompt enforces |
|---|---|---|
| Reframing a contradiction as "ambiguous" to soften it | The most valuable outcomes for the calibration loop are the contradictions; softening them silently reduces the signal | Discipline rule #1 forces explicit alignment naming |
| Retroactive decision shifting (e.g., deployed → "cautiously deployed") | Mismatch between recorded decision and actual decision degrades the trust of the calibration data | Discipline rule #2 forces honest decision recording |
| Defaulting to Level 1 / Level 2 when there is a COI | Conflict-of-interest cases at higher consent levels distort the public independent-calibration tally | Discipline rule #3 forces Level 0 default for COI |
| Inventing details to fill structure | Fabricated details corrupt the calibration record more than missing details | Discipline rule #5 forces explicit "not provided" / "limited" |

---

## After the draft

1. Read your draft critically — apply the same honesty bar you would expect from a third-party reporter.
2. Verify the route line at the bottom of the draft: `ROUTE: email` (Level 0) or `ROUTE: public issue form` (Level 1/2). If the assistant downgraded the level due to a COI or identifying-information concern, decide whether to accept the downgrade or to revise the notes and re-run the prompt.
3. **Send the draft per its route:**
   - **Level 0 (email):** send the draft as a plain-text email to [`danil@bdc-hive.com`](mailto:danil@bdc-hive.com). **Do not paste it anywhere public.**
   - **Level 1 / Level 2 (public issue):** paste the draft fields into the [Deployment outcome share](https://github.com/malishomen/bdc-bridge-passport/issues/new?template=deployment-outcome-share.yml) issue template. The form's required fields map 1-to-1 onto the structured items in the draft.
4. The operator will follow up if anything in the report needs clarification before publication (Level 1 / Level 2) or before logging into the private record (Level 0).

You can change consent level (between Level 1 and Level 2) or withdraw the report at any time after submission. Level 0 → public-tier change requires creating a fresh report and explicitly opting in to the public level; private content does not become public retroactively. There is no penalty for changing your mind.
