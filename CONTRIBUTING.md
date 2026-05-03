# Contributing to BDC Bridge Passport

Thank you for taking the time to read this. The repository accepts three kinds of contribution, listed in order of how much I (as the operator of [BDC Bridge](https://bridge.bdc-hive.com)) actually need them:

1. **Deployment outcome reports** — the most valuable contribution by far.
2. **Documentation corrections** — typos, broken links, unclear explanations.
3. **New synthetic examples** — packets demonstrating patterns the existing examples do not cover.

This document is the contract for each kind of contribution. Read the section that applies to you before opening an issue or pull request.

---

## 1. Deployment outcome reports

This is the case-acquisition channel for the Bridge research line. Each documented outcome strengthens the calibration; each documented outcome that *contradicts* a Bridge verdict is **especially** valuable, because it marks the boundary the system honestly does not yet generalise across.

### When to share an outcome

You have something to share if all of the following are true:

- You submitted a packet through [bridge.bdc-hive.com](https://bridge.bdc-hive.com).
- You received a Bridge verdict in one of the four trust classes (`trustworthy`, `guarded`, `untrustworthy`, `advisory`) or the canonical insufficient-evidence shape (`untrustworthy` paired with cautions like `insufficient_empirical_evidence`).
- You then made an actual deployment decision (deployed, refused, deferred, partial-rollout, etc.).
- Some time has passed and you can describe what *actually* happened.

You do **not** need to wait for a "successful" outcome. Outcomes that diverged from Bridge's verdict are the ones that matter most.

### How to share — route depends on consent level

**The privacy boundary is load-bearing.** GitHub Issues and Discussions are public the moment they are submitted. Anything posted there is immediately readable by anyone on the internet and indexed by search engines. Level 0 (private) reports therefore **cannot** use those public surfaces.

Concrete routing table:

| Consent level | Allowed channel | Not allowed |
|---|---|---|
| **Level 0 (private)** | Email to [`danil@bdc-hive.com`](mailto:danil@bdc-hive.com) only | GitHub Issues / Discussions / any public surface |
| **Level 1 (anonymised summary)** | [`Deployment outcome share`](https://github.com/malishomen/bdc-bridge-passport/issues/new?template=deployment-outcome-share.yml) issue template, [`Deployment outcomes`](https://github.com/malishomen/bdc-bridge-passport/discussions) discussion template, or email | — |
| **Level 2 (attributed case)** | Same channels as Level 1 | — |

For Level 0, the email subject line `[outcome-private]` and a one-paragraph summary in the body is enough to start; the operator will follow up to capture the full structured report.

For Level 1 / Level 2, prefer the issue template for one-shot reports. Use the discussion template when the outcome is **still unfolding** and you want a longer-form thread for context, follow-up, or evolving observations.

### What gets published, and what does not

**The unified consent rule:** `Level 0` (private) is the operational default. `Level 1` and `Level 2` require explicit opt-in. There is no automatic upgrade path between levels.

You explicitly choose the level per-case through the appropriate route (email for Level 0, issue/discussion template for Level 1/2):

| Consent level | What gets published |
|---|---|
| **Level 0 — Private (operational default)** | The outcome is kept in the private operational record (operator's email + private working notes). No name, no domain, no excerpt, no public aggregate by itself. May inform internal calibration sanity checks. **Conflict-of-interest cases stay here** and are excluded from the public independent-calibration tally (see *Conflict-of-interest cases* below). **Route: email only — never use public GitHub surfaces.** |
| **Level 1 — Anonymised summary** | A short structured summary (verdict received, decision made, outcome category) is published in the public claim atlas at [bridge.bdc-hive.com/how-it-works](https://bridge.bdc-hive.com/how-it-works) without any identifying metadata. Requires explicit opt-in. **Route: public issue/discussion template, or email — both work.** |
| **Level 2 — Attributed case** | The case is published with attribution (your name / project / domain) as you specify. Requires explicit opt-in and an attribution-text statement. Use this only when you actively want public credit for being part of the research record. **Route: public issue/discussion template, or email — both work.** |

### Right to redact and withdraw

- You may change your consent level **between Level 1 and Level 2** at any time. For public-channel reports, open the original issue or discussion and request the change. For email-channel reports at those levels, reply to the original email thread.
- **Downgrade to Level 0 from Level 1 or Level 2** removes the public artefact going forward but cannot un-publish content that has already been seen on a public surface. If privacy after publication is critical, do not start at Level 1 or Level 2 — start at Level 0 (email).
- **Upgrade from Level 0 to Level 1 or Level 2** requires creating a fresh report explicitly opting in to the public level. Private content does not become public retroactively without an explicit new opt-in.
- You may withdraw the outcome report entirely at any time. The structured aggregate may still reflect that "an outcome was reported once and withdrawn" but no content remains.
- Withdrawal does not require justification.

### What honest looks like

- Report the *actual* outcome, including outcomes that contradict the verdict.
- Do not soften or expand the outcome to fit a narrative.
- If something went wrong because of the *deployment context* rather than because of Bridge's verdict, say so — that distinction is itself research signal.
- If you cannot tell whether the outcome supports or contradicts the verdict, say "ambiguous" and explain why. Ambiguous outcomes are useful too.

### What dishonest looks like

The following will not be accepted into the calibration record, at any consent level:

- Outcomes paired with marketing claims that the case is being shared to support.
- Outcomes that retroactively change the deployment decision to match the actual result.

If a case looks like it falls in this category, the operator will reach out before any artefact is published.

### Conflict-of-interest cases

A different category from "dishonest": some cases come from submitters who have a financial or operational relationship with BDC Bridge — the operator's own systems, paid pilots, contracted teams, or anyone whose independence is materially compromised.

These cases are **not rejected**. They may be reported, and they may be valuable as private operational signal. The honesty boundary is:

- **Allowed:** logging the outcome at `Level 0` (private). The case enters the operational record as owner-controlled signal and informs internal calibration sanity checks.
- **Allowed with disclosure:** if you choose `Level 1` or `Level 2`, the relationship must be disclosed in the *Redaction or context notes* field of the issue form, and any public artefact must label the case as conflict-of-interest signal, not independent third-party signal.
- **Not allowed:** publishing such a case without disclosure, or counting it toward the public independent-calibration tally. Owner-controlled signal and independent third-party signal are not interchangeable, and the public spine numbers stay clean of that conflation.

If you are not sure whether you have a relevant relationship, mark `Level 0` and explain in the context notes — the operator will follow up.

---

## 2. Documentation corrections

For typos, broken links, factually-wrong statements, or unclear explanations:

- **Small fixes:** open a pull request directly against `main`. Include a one-line description of what changed and why.
- **Substantive changes:** open an issue first to discuss; substantive changes can include rewriting an FAQ, adding a new FAQ, or changing the structure of `examples/`.

PRs that are pure typo fixes are usually merged within a few days. Substantive PRs that change framing, voice, or the public spine numbers will be discussed first.

---

## 3. New synthetic examples

Examples in this repo are **synthetic by design**. They are constructed to demonstrate a pattern, not extracted from real submissions.

If you want to contribute a new example:

- It must be self-contained (a directory under `examples/` with `packet.json` and a `README.md` walkthrough). Real Bridge packets are a single document; do not introduce a separate `manifest.json` or other side files unless the upstream `BDC_PACKET_V2` schema starts requiring them.
- It must demonstrate a *named* pattern (e.g., "minimal packet", "honest abstain", "evidence bundle"). One pattern per example.
- It must not contain identifying information from any real submission, even your own. If you want to share a real case, use the deployment-outcome channel above.
- The walkthrough must explain *why* each field is the way it is, not just *what* it contains.

Open an issue first to discuss the proposed pattern before opening a PR.

---

## What this repo will not accept

- Marketing content disguised as examples.
- Examples that imply Bridge certifies, guarantees, or formally accredits anything (see [`faq/what-bridge-cant-do.md`](faq/what-bridge-cant-do.md) for the non-claim list).
- Outcome reports that have not yet actually been deployed (premature reports).
- Pull requests that change spine numbers (gate counts, mechanism counts, calibration values) without supporting research-contour evidence — those values are sourced from the broader BDC research line and are updated upstream.
- Anything that requires removing or weakening the preserved-failure rule.

---

## Code of conduct

Be honest, be precise, be willing to be wrong on the record. Disagreement is welcome; soft-pedaling is not.

If you encounter behaviour from another contributor that violates basic norms (harassment, spam, etc.), email the operator at `danil@bdc-hive.com`.

---

## Operator contact

- Issues / PRs / Discussions: in this repo, default channel for everything that fits the public-by-default model.
- Email: `danil@bdc-hive.com` for cases that need the conflict-of-interest, NDA, or anything else that does not belong on a public surface.

Solo-mode operator: this is one person responding. Response time varies. If you have not heard back in a week, ping the issue with a polite reminder.
