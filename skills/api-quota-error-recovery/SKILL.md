---
name: api-quota-error-recovery
description: "Build an API retry, rate-limit and error-triage playbook that preserves authorized scope and avoids wasteful or unsafe calls."
---

# Quota and error recovery

Use official provider documentation, a synthetic fixture, a sanitized export or an explicitly authorized read. This workflow is a plan or review unless the user authorizes a specific live read. Stay within the selected workspace/account and do not issue writes, obtain credentials or change sharing or permissions.

## Workflow

1. Classify transport failures, 400/422 validation, 401 invalid/expired auth, 403 permission denial, 404 not found, 429 throttling, 5xx upstream outage or provider-specific error envelopes.
2. Retry only documented safe/idempotent requests; honor Retry-After where applicable, bounded exponential backoff with jitter, max retry budget and circuit breaker. Address validation and permission errors rather than repeatedly retry.
3. Refresh only via approved flow for the same active connection/account; if revoked or expired without refresh, request secure owner reconnect. Never switch credentials to bypass a restriction.
4. Preserve redacted errors, prior verified cache if allowed, partial status and next allowed retry. Never log auth headers or token-bearing URLs, or convert permission errors into zero.

## Output

status/symptom | likely cause | safe action | budget | responsible owner | evidence | next step.

## Example

A fictional 429 has Retry-After: 60. Defer only within budget. When attempts are exhausted, mark throttled and disclose permissible cache age instead of fabricating values.

## Check

Permission loss during retrieval and exhausted quota both stop without switching credentials or returning stale data as fresh.
