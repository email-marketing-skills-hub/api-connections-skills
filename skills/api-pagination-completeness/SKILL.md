---
name: api-pagination-completeness
description: "Plan cursor, token or offset pagination for authorized API reports, including stable ordering, bounded retrieval, dedupe and partial-result evidence."
---

# Pagination and completeness

Use official provider documentation, a synthetic fixture, a sanitized export or an explicitly authorized read. This workflow is a plan or review unless the user authorizes a specific live read. Stay within the selected workspace/account and do not issue writes, obtain credentials or change sharing or permissions.

## Workflow

1. Identify cursor/next-token, offset/page number or link pagination from provider docs. For server-provided links, verify trusted origin/path before following; never forward credentials to a different origin.
2. Fix scope, fields, filters and ordering for every page. Set max pages/rows, time and request budget. Treat cursors as opaque and potentially sensitive.
3. Deduplicate by a stable documented key without erasing revisions. Detect repeated tokens, malformed links, drifting offsets and nonprogressing watermarks.
4. On page failure preserve a redacted checkpoint and label incomplete results with pages and rows processed. Never present partial totals as complete.

## Output

method | page size | stable order/key | scope fence | stop conditions | completeness evidence | recovery.

## Example

Page 1 has 100 rows and token A; page 2 has 73 and no next token. With verified scope and unique rows, report 173 rows. If token A repeats, stop and mark partial.

## Check

Provider terminal signal proves completeness, not page length. All pages remain within the same selected account.
