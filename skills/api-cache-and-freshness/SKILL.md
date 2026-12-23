---
name: api-cache-and-freshness
description: "Design scoped API report caching, fresh retrieval, stale-result labeling and invalidation without cross-account leaks."
---

# Cache and freshness planning

Use official provider documentation, a synthetic fixture, a sanitized export or an explicitly authorized read. This workflow is a plan or review unless the user authorizes a specific live read. Stay within the selected workspace/account and do not issue writes, obtain credentials or change sharing or permissions.

## Workflow

1. Define query identity using provider/version, workspace, connection/account, resource, authorization generation, fields, normalized filters, date window, timezone and currency. Never use secrets in keys or share results across unrelated scopes.
2. Separate provider data-through from retrieval time, expected update cycle, finalization, TTL and stale-while-error policy. Cache only allowed data with explicit retention.
3. Handle requested fresh retrieval when supported while respecting quota and access; deduplicate identical concurrent reads only within identical authorization boundaries.
4. Invalidate on disconnect, permission/selection change, retention expiration or schema incompatibility. Recheck rights before returning cached/new results. Revoked access suppresses delivery even if an earlier request completed.

## Output

source/account | data-through date | fetched-at | age | cache/fresh status | completeness | caveat.

## Example

Yesterday's finalized mock data fetched 08:00 UTC is cached for 1 hour. At 08:40 mark “fetched 08:00 UTC”; when authorized, a fresh request obtains current provider response.

## Check

Test the same query under two accounts and after revocation; cached results must not escape current rights or retention.
