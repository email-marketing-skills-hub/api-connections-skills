---
name: api-credential-lifecycle
description: "Draft a secure API credential lifecycle plan for encrypted storage, expiration, rotation, disconnect and revocation verification."
---

# Credential rotation and revocation

Use official provider documentation, a synthetic fixture, a sanitized export or an explicitly authorized read. This workflow is a plan or review unless the user authorizes a specific live read. Stay within the selected workspace/account and do not issue writes, obtain credentials or change sharing or permissions.

## Workflow

1. Inventory reference only: method, intended provider/workspace, selected resource, storage category, creation/expiration and scope. Never print a plaintext token simply to verify presence.
2. Specify secure owner-driven creation/entry, encrypted storage, environment separation and telemetry redaction. Do not forward secrets through AI output, URL logs or raw tool responses.
3. Plan approved rotation/refresh using provider-supported methods, binding the same authorized identity and resource, with concurrent change safeguards. Verify replacement using a minimal authorized read before deactivating old access when supported.
4. Disconnect immediately blocks queries, invalidates cached authorization/results, stops jobs, revokes the upstream grant if supported and removes credentials according to policy. Verify actual app and vendor revocation separately.

## Output

owner | environment | secret reference only | prerequisites | verified replacement | revoke | rollback | approval steps.

## Example

Fictional reference vault/reporting/demo-07 expires tomorrow. Request owner-driven renewal through vendor UI, verify selected resources and revoke prior access. Exposure calls for authorized rotation, not reuse.

## Check

A disconnected reference fails before calling the provider; no plaintext key, refresh token or cookie appears in logs, outputs or examples.
