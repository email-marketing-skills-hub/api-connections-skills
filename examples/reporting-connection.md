# Worked example: scoped campaign reporting connection

Fictional provider, mock contract and sample results. No live connection.

**Question:** show weekly campaign spend and clicks for a selected account.

| Item | Decision |
|---|---|
| Workspace | Fictional Client A |
| Provider | Demo Ads API |
| Selected account | acct-demo-a; sibling acct-demo-b not authorized |
| Credential | vault/demo-reporting/a reference only |
| Fields | campaign ID, spend in USD, clicks, date |
| Period | April 1 to 7, 2027 UTC |
| Freshness | Finalized through April 7; fetched April 8 at 08:00 UTC |

## Planned request

Use fictional read-only POST /reports with account_id acct-demo-a, date_start 2027-04-01, date_end_exclusive 2027-04-08, metrics [spend, clicks], group_by [campaign_id]. Use actual documented method and secure authentication. No token included.

## Mock result

| Campaign ID | Spend USD | Clicks |
|---|---:|---:|
| cmp-a1 | 120 | 30 |
| cmp-a2 | 180 | 45 |
| Total | 300 | 75 |

Compatible fictional rows yield CPC = USD 300 / 75 = USD 4. Complete only if the provider pagination terminal signal is observed. Provide scope, units, period, timezone and freshness. If page 2 fails, mark incomplete and do not fabricate totals.

## Negative tests

- Sibling-account request denies before calling provider.
- Revoked session, changed selection or disconnected grant stops subsequent API calls and suppresses output.
- A rate limit reports throttling, not zero; label cache age if allowed.
- Expired credentials are renewed only through an authorized secure flow.

No data fetched, no connection created, no campaign changed.
