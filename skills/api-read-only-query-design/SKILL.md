---
name: api-read-only-query-design
description: "Design bounded API data requests using explicit accounts, dates, metrics, dimensions and filters while preventing unsafe mutations."
---

# Read-only query design

Use official provider documentation, a synthetic fixture, a sanitized export or an explicitly authorized read. This workflow is a plan or review unless the user authorizes a specific live read. Stay within the selected workspace/account and do not issue writes, obtain credentials or change sharing or permissions.

## Workflow

1. Resolve exact provider, connector, account/property, report type, window, timezone, field list and intended grouping. Ask if several resources match.
2. Choose the documented method and endpoint. POST can be a documented read-only report query; GET is not automatically safe. Reject arbitrary endpoints, unbounded ranges and unexpected arguments.
3. Validate compatibility, filter operators, pagination and request budget. Build parameters from validated selections rather than arbitrary raw SQL or user-supplied secrets.
4. Return request and expected typed schema with source/account, period, timezone, currency, freshness and limitations. If an exact live read was authorized, show whether it returned complete results.

## Output

Placeholder-only request plan, expected response contract, input and result checks. No campaign, budget, permission or account mutation.

## Example

Fictional POST /reports with account_id acct_demo, date_start 2027-04-01, date_end_exclusive 2027-04-08, metrics spend and clicks, group_by day. Expect seven finalized days; label partial current-day data separately.

## Check

Confirm resource, period and units match; a successful HTTP result alone proves neither authorization nor correctness.
