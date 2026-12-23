---
name: api-connector-selection
description: "Compare authorized APIs for a business reporting use case and build a connector decision matrix covering access, resources, freshness, quotas, and data-sharing rights."
---

# API connector selection

Use official provider documentation, a synthetic fixture, a sanitized export or an explicitly authorized read. This workflow is a plan or review unless the user authorizes a specific live read. Stay within the selected workspace/account and do not issue writes, obtain credentials or change sharing or permissions.

## Workflow

1. Define a measurable question (for example, weekly campaign spend for five selected accounts) and required metrics, dimensions, historical range and freshness.
2. Compare official endpoints, supported API versions, account/property selection, pagination, request quotas and documented reporting limitations. Distinguish supported, unsupported and unknown.
3. Verify provider access prerequisites, customer plan, data-use permissions and downstream display rights. A working key does not establish distribution rights.
4. Recommend the narrowest supported read-only choice. Identify missing evidence, an authorized test plan and a fallback if the provider blocks access.

## Output

provider | business question | supported fields | access/auth | permitted accounts | freshness/limits | policy status | test required. Give a recommendation with its blocking prerequisite.

## Example

Fictional: provider A exposes aggregate campaign reports with a limited token, while B requires an account-wide management grant. Prefer A if its customer-facing use is permitted; keep B pending security and policy review.

## Check

Distinguish documented, simulated, real tested and publicly enabled. No credential, account or external call was created.
