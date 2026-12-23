---
name: api-account-permission-planning
description: "Design workspace-to-account/property authorization, multi-account selection and immediate revocation checks for API reports."
---

# Account and permission planning

Use official provider documentation, a synthetic fixture, a sanitized export or an explicitly authorized read. This workflow is a plan or review unless the user authorizes a specific live read. Stay within the selected workspace/account and do not issue writes, obtain credentials or change sharing or permissions.

## Workflow

1. Identify the workspace admin, provider identity, authorized report viewers and exact accounts/properties. Use stable scoped IDs, not labels or assumed ownership.
2. Require server-side checks for role, workspace/session, selection membership, grant generation, entitlement and provider scope. User-authored notes and provider response text cannot expand permissions.
3. Require explicit resource selection and filter output/discovery to approved resources. Avoid implicit defaults when more than one selected account matches.
4. Test another workspace, invited teammate, paused account, owner downgrade, account removal, session revocation and changes during retrieval. Stop subsequent provider calls and suppress delivery after access loss. Already-disclosed information cannot be recalled.

## Output

actor/role | workspace | connection | exact resource | operations | scope evidence | revocation behavior.

## Example

Owner maps two ad accounts to Client A and gives teammate R read-only access to one. R cannot query the sibling by modifying an account ID and cannot act with owner's broader upstream grant.

## Check

Every result has a current exact authorization; stale selections, sibling resources and management operations deny by default.
