---
name: api-incremental-sync
description: "Design bounded API refresh and ELT plans using checkpointing, late updates, backfill, idempotent merging and deletion handling."
---

# Incremental sync planning

Use official provider documentation, a synthetic fixture, a sanitized export or an explicitly authorized read. This workflow is a plan or review unless the user authorizes a specific live read. Stay within the selected workspace/account and do not issue writes, obtain credentials or change sharing or permissions.

## Workflow

1. Define initial bounded date window and stable resource key. Determine whether the provider supports update timestamps, event cursors or only date-window reports.
2. Define checkpoint as last fully completed authorized page/window. Add overlap for late records when provider semantics permit; requery settled periods only when justified.
3. Use merge keys scoped to provider, connection/account and stable record ID or report grain. Distinguish revisions, tombstones and absent rows; absence is not deletion.
4. Specify retention, minimum fields, credential isolation, quotas, recovery and stop-on-revocation. Failed/partial runs must not advance checkpoint; compare counts and totals at identical grain and scope.

## Output

initial load | increment strategy | merge key | checkpoint | overlap | retention | recovery | reconciliation checks.

## Example

Fictional daily rows keyed by provider/account/day/campaign ID. Refresh seven overlapping days to catch late conversions; upsert revisions and commit watermark only after complete response.

## Check

Replaying the same synthetic batch twice must not duplicate rows. Stop future requests and suppress delivery after account removal/consent loss.
