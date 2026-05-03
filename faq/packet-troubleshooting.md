# Packet troubleshooting

Common errors, what they mean, and how to fix them. Organised by failure mode rather than by HTTP code, because most of the failures are at the packet-content layer rather than the network layer.

If your error is not listed here, open a [Discussion](https://github.com/malishomen/bdc-bridge-passport/discussions) with the request ID (or, if no run was created, the response body) and the relevant section of your packet.

---

## Submission errors (POST `/v1/runs`)

### `401 Unauthorized` or response body indicates auth failure

Your `Authorization: Bearer <token>` header is missing or rejected. Things to check:

- The header is `Authorization: Bearer <token>`, not `Authorization: <token>` or `X-API-Key: <token>`.
- The token has not been rotated since you copied it.
- Your account at [bridge.bdc-hive.com/signup](https://bridge.bdc-hive.com/signup) is active.

If the token is correct and the account is active and you still get 401, open a [Discussion](https://github.com/malishomen/bdc-bridge-passport/discussions) — do not paste the token in the issue.

### `409 Conflict` with `DUPLICATE_IDEMPOTENCY_KEY`

You sent a `POST /v1/runs` with an `Idempotency-Key` that has already been used for a *different* packet. Bridge uses the idempotency key to deduplicate identical resubmissions; reusing the key for different content is rejected to keep the deduplication semantics clean.

**Fix:** generate a new `Idempotency-Key` for each distinct packet you submit. If you are intentionally re-submitting an identical packet (e.g., to re-fetch the result), reuse the key — Bridge will return the original run.

### `403 Forbidden` from a Cloudflare-style error page (HTML body)

This is the edge layer rejecting the request before it reaches Bridge. Common causes:

- Your User-Agent looks like a non-browser client that the edge layer is filtering. Set a more realistic User-Agent header on your client.
- Your IP is being rate-limited by the edge layer.
- Region-level edge policy.

This is a transport-layer issue, not a packet-content issue. Bridge logs do not show these requests because they never reached the application layer.

### Response is `500` or `502` from Bridge itself

Open a [Discussion](https://github.com/malishomen/bdc-bridge-passport/discussions) with the request ID, the timestamp, and the request body. This is a service-side issue and the operator wants to see it.

---

## Result errors (GET `/v1/runs/{id}/result`)

### `404 Not Found`

The `run_id` does not exist or does not belong to the tenant on the bearer token. Most common causes:

- Typo in the run_id.
- You are using a different bearer token from the one that created the run.
- The run has been pruned (run records have a finite retention; check service docs at [bridge.bdc-hive.com/how-it-works](https://bridge.bdc-hive.com/how-it-works) for current retention).

### `200 OK` but `status` is still `queued` or `running`

The evaluator has not finished. This is expected for the first ~1-3 seconds after submission. Poll `GET /v1/runs/{id}` (status endpoint) until it returns `status: completed`, then call `GET /v1/runs/{id}/result`.

If the status stays `queued` or `running` for more than ~30 seconds on a small packet, that is unusual — open a Discussion.

---

## Verdict-content surprises

### "I expected `trustworthy` but got `guarded` (and I am on a full evaluator tier)"

Read the `cautions` carefully. The most common reasons for a healthy packet to receive `guarded` instead of `trustworthy`:

- A `quality_targets` threshold was not quite met.
- The role taxonomy declared in `candidate_roles` does not align with the variant's actual roles.
- An open question or known implementation limit names a gap that affects the verdict's bounded scope.

`guarded` is the **healthy default** for many real packets. Treating it as a failure is one of the most common reading mistakes — see [`../starter-prompts/interpret-the-verdict.md`](../starter-prompts/interpret-the-verdict.md).

### "I expected `guarded` but got `untrustworthy` with `insufficient_empirical_evidence` cautions (full evaluator tier)"

This is Bridge's canonical "abstention" shape — the evaluator could not find enough evidence to commit to a content verdict. Run [`../starter-prompts/self-audit-before-submit.md`](../starter-prompts/self-audit-before-submit.md) on your packet. The most common cause: a `tested_variants[].source = "measured"` claim with empty or missing `metrics` — the evaluator sees the inconsistency and surfaces `no_eligible_variant`.

See [`why-bridge-might-refuse.md`](why-bridge-might-refuse.md) for the full insufficient-evidence framework.

### "I always get `guarded / 0.42 / placeholder_evaluation` regardless of packet content"

You are on `tier0` placeholder. This is the new-account default and is not a verdict on your packet. See [`pricing-and-access.md`](pricing-and-access.md) for the elevation path.

### "The verdict makes no sense for my workflow"

Two things to check:

1. **Are the field values literally what you intended?** Run a JSON parser on your `packet.json` and read it back; it is surprisingly common for a packet to ship with a typo (e.g., `"measure"` instead of `"measured"` — which canonicalises to `missing`).
2. **Is the workflow the schema is designed for?** Bridge's calibration covers a measured surface of architectural patterns. Workflows outside that surface — multi-modal, agentic-recursive, embodied — receive verdicts that are bounded out (typically `untrustworthy` with envelope-mismatch cautions). The verdict not making sense may be a signal that the workflow is outside the calibrated envelope.

---

## Packet-construction errors (caught by self-audit, before submission)

These are not Bridge errors; they are packet-content issues that show up in `cautions` if you submit them. Run [`../starter-prompts/self-audit-before-submit.md`](../starter-prompts/self-audit-before-submit.md) on your draft packet to catch them locally.

| Symptom | Likely cause | Fix |
|---|---|---|
| Variant claims `source: measured` but `metrics` is empty | Drafted aspirationally | Downgrade `source` to `inferred` or populate `metrics` |
| Variant references role not in `candidate_roles` | Forgot to declare role | Add to `candidate_roles` with appropriate `source` |
| Hard constraint phrased like "be safe" | Untestable | Rewrite as testable rule, e.g., "Never send a reply that fails the deterministic policy gate" |
| `tested_variants[].role_count` mismatches `tested_variants[].roles` length | Manual editing drift | Recompute `role_count` from the array length |
| `quality_targets` thresholds at unreachable values (e.g., 0.99) | Aspirational target | Set the target at what the evidence reasonably engages with |
| `known_implementation_limits` is empty | Drafted as marketing | Add at least one specific limit, even a small one |

The self-audit is faster than waiting for the verdict to surface these in `cautions`.

---

## Schema validation

Bridge does not validate the schema at the gateway — `input_data` is accepted as a free-form object, and the evaluator handles unknown or malformed structure by falling through canonicalisation. If your packet shape diverges from `BDC_PACKET_V2`, the evaluator may:

- Read it as best it can and produce a verdict with cautions about missing fields.
- Bound out fields it cannot canonicalise (e.g., a custom `source` value that does not match the enum becomes `missing`).
- Abstain if the canonicalisation leaves nothing useful.

Match the field names and shape exactly. The reference is [`../examples/01-minimal-packet/packet.json`](../examples/01-minimal-packet/packet.json) (minimal) and [`../examples/03-with-evidence-bundle/packet.json`](../examples/03-with-evidence-bundle/packet.json) (full).
