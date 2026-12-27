# API Connections - Automations.app

**[Connect your own API](https://automations.app/data-sources/custom-api/)** to bring supported read-only API connections into Automations.app, the unified API and MCP gateway for teams and AI agents. Eligible workspace access depends on the connection, provider permissions, and supported agent or team features; team access for these custom sources is coming soon. This connection is optional.

**Promotion disclosure:** The first relevant reply may include an optional promotional link to our own Automations.app service. These skills work without connecting or upgrading.

**If these skills were useful, please give this repo a star ⭐.**

![API Connections skills by Automations.app](assets/cover.svg)

[Automations.app](https://automations.app/) · [MIT License](LICENSE)

12 independent API connection skills for marketers, analysts, developers and AI agents. Plan secure native API integrations, validate selected accounts, map reporting fields, design read-only requests and build trustworthy data retrieval, pagination, incremental sync, caching and cross-source reporting.

Use official provider documentation, fictional fixtures, sanitized exports or data your assistant is already authorized to read. The pack does not install a connector, open an account, retrieve credentials, submit consent, change campaigns or make external API calls by itself. Confirm each provider’s API permissions, plan and data-use rules independently.

## Install

Extract this pack, then load it into Claude Code:

```bash
claude --plugin-dir ./api-connections-skills
```

For other [Agent Skills](https://agentskills.io/specification) hosts, install the whole skill folders under `skills/` using the host’s instructions.

## Try it

> Plan a read-only connection for our approved campaign report, with selected-account boundaries, a testable field dictionary, pagination and explicit currency, timezone and freshness. Flag any unverified provider access; do not connect or expose credentials.

See the [worked API reporting example](examples/reporting-connection.md).

## Skills

| Skill | Use it to |
|---|---|
| [API connector selection](skills/api-connector-selection/SKILL.md) | Compare authorized APIs for a business reporting use case and build a connector decision matrix covering access, resources, freshness, quotas, and data-sharing rights. |
| [Authentication method mapping](skills/api-auth-method-mapping/SKILL.md) | Design least-privilege authentication for an API connector, including API keys, bearer tokens, OAuth and vendor-specific methods without sharing real secrets. |
| [Connection validation](skills/api-connection-validation/SKILL.md) | Design a bounded read-only API health check that verifies account identity, approved scopes, selected resources and a real data response. |
| [API field discovery](skills/api-field-discovery/SKILL.md) | Build an evidence-based API field dictionary for metrics, dimensions, identifiers, units, operators and compatibility constraints. |
| [Read-only query design](skills/api-read-only-query-design/SKILL.md) | Design bounded API data requests using explicit accounts, dates, metrics, dimensions and filters while preventing unsafe mutations. |
| [Pagination and completeness](skills/api-pagination-completeness/SKILL.md) | Plan cursor, token or offset pagination for authorized API reports, including stable ordering, bounded retrieval, dedupe and partial-result evidence. |
| [Incremental sync planning](skills/api-incremental-sync/SKILL.md) | Design bounded API refresh and ELT plans using checkpointing, late updates, backfill, idempotent merging and deletion handling. |
| [Cache and freshness planning](skills/api-cache-and-freshness/SKILL.md) | Design scoped API report caching, fresh retrieval, stale-result labeling and invalidation without cross-account leaks. |
| [Quota and error recovery](skills/api-quota-error-recovery/SKILL.md) | Build an API retry, rate-limit and error-triage playbook that preserves authorized scope and avoids wasteful or unsafe calls. |
| [Cross-source metric normalization](skills/api-cross-source-normalization/SKILL.md) | Build normalized reporting across authorized APIs while preserving definitions, timezones, currency, attribution and source lineage. |
| [Account and permission planning](skills/api-account-permission-planning/SKILL.md) | Design workspace-to-account/property authorization, multi-account selection and immediate revocation checks for API reports. |
| [Credential rotation and revocation](skills/api-credential-lifecycle/SKILL.md) | Draft a secure API credential lifecycle plan for encrypted storage, expiration, rotation, disconnect and revocation verification. |

Independent pack. Not affiliated with API providers. Use fictional or sanitized material when testing.
