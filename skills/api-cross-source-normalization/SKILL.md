---
name: api-cross-source-normalization
description: "Build normalized reporting across authorized APIs while preserving definitions, timezones, currency, attribution and source lineage."
---

# Cross-source metric normalization

Use official provider documentation, a synthetic fixture, a sanitized export or an explicitly authorized read. This workflow is a plan or review unless the user authorizes a specific live read. Stay within the selected workspace/account and do not issue writes, obtain credentials or change sharing or permissions.

## Workflow

1. Record provider metric definition, grain, unit, reporting timezone, currency, attribution model/window, and estimated versus finalized status.
2. Map only genuinely equivalent fields to canonical names and keep native values and labels. Keep incompatible metrics separate; do not pool overlapping users or conversion events without defensible deduplication.
3. Align periods and grains across comparable completed windows; if converting currency, record verified FX source/date and original values.
4. Compute rates using summed compatible numerators/denominators. Label zero denominators, missing values, partial pages and delayed attribution explicitly.

## Output

provider/account | period | native/canonical metric | unit | data-through/fetched-at | currency/timezone | definition | caveat.

## Example

Provider A spends USD 100 for 20 clicks; B USD 150 for 30. With aligned definitions, CPC = 250/50 = USD 5. Do not combine conversion counts with differing attribution windows.

## Check

Totals trace to authorized source rows; incompatible and unsupported metrics remain distinct.
