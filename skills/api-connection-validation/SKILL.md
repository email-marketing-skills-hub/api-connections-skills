---
name: api-connection-validation
description: "Design a bounded read-only API health check that verifies account identity, approved scopes, selected resources and a real data response."
---

# Connection validation

Use official provider documentation, a synthetic fixture, a sanitized export or an explicitly authorized read. This workflow is a plan or review unless the user authorizes a specific live read. Stay within the selected workspace/account and do not issue writes, obtain credentials or change sharing or permissions.

## Workflow

1. Pin workspace, owner, connector and selected resource identifiers. Confirm environment and approved provider identity before any test.
2. Plan minimal documented identity/membership retrieval and a small report for the chosen resource. Record HTTP result, redacted request identifier, timestamp, schema version and selected scope, without raw secrets or personal data.
3. Validate structure, resource ID, window, units, pagination flags and expected empty-result semantics. Transport success alone is not enough.
4. Test invalid/expired authorization, sibling account, wrong workspace, rate limit and disconnection during retrieval. Failure must not overwrite a verified cache.

## Output

status | redacted evidence | expected versus observed | blocker | next action; label simulated, actual authorized QA and public readiness separately.

## Example

Fictional: one selected campaign account returns a valid schema and zero records for yesterday. Report “connected; no observations for selected period,” not a failure or a different account's results.

## Check

Mock responses alone cannot prove production readiness; unverified access remains blocked.
