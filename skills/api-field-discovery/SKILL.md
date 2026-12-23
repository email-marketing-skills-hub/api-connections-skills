---
name: api-field-discovery
description: "Build an evidence-based API field dictionary for metrics, dimensions, identifiers, units, operators and compatibility constraints."
---

# API field discovery

Use official provider documentation, a synthetic fixture, a sanitized export or an explicitly authorized read. This workflow is a plan or review unless the user authorizes a specific live read. Stay within the selected workspace/account and do not issue writes, obtain credentials or change sharing or permissions.

## Workflow

1. Identify provider, API version, resource/report type and authorized scope. Separate dimensions, metrics and identifiers.
2. Record exact API token, human label, type, units, aggregation, nullability, timezone/currency, sensitivity and freshness. Record incompatible combinations and deprecated fields.
3. Classify permitted downstream fields; exclude sensitive, unapproved or undocumented dimensions.
4. Build a small sample request and typed expected response with fictional values. List unknown fields explicitly; do not substitute similar metrics.

## Output

API name | label | role/type | unit | aggregation | query compatibility | source/version | restriction.

## Example

spend_minor is integer minor units; currency is ISO code; clicks and impressions are counts under nonoverlapping windows; compute CTR from summed numerator/denominator, not averaged rows.

## Check

Every field has evidence and units; unknown or absent values do not become zero unless the provider explicitly defines that behavior.
