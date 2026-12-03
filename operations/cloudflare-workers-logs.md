# Cloudflare Workers logs

Checked: 2026-12-03 against `cf` 1.0.0-rc.3 (`--help` only for the commands that save a query).

Use this runbook to debug production Worker failures that already happened, or to compare Worker request volume across past time windows.
For live debugging, `wrangler tail` is simpler.

## Prerequisites

```bash
cf auth whoami
```

Confirm the token is valid and has Workers Observability scopes. Never print tokens or read project environment files to obtain credentials.

## Find fields

List telemetry fields around the incident window:

```bash
cf o11y telemetry keys \
  --from <from-ms> \
  --to <to-ms> \
  --limit 200
```

Use `cf o11y`. `cf observability` has only `tail` and `usage-limit`, so
`cf observability telemetry ...` fails with "Unknown commands".

Common fields include:

- `$workers.scriptName`
- `$workers.event.request.method`
- `$workers.event.request.path`
- `$workers.event.request.url`
- `$workers.event.response.status`
- `$metadata.service`
- `$metadata.message`
- `$metadata.error`
- `$metadata.requestId`
- `$metadata.trigger`

## Errors that the app catches

Errors that the app catches and saves do not show in Workers logs. An example is a Cloudflare Workflow step error stored on a task row. Read them from the app's own task or activity record.

## Time windows

Use UTC. Compare complete windows of the same length. Convert RFC 3339 timestamps to milliseconds for Workers Observability:

```bash
node -e "console.log(Date.parse('2026-07-15T05:00:00Z'))"
```

After each query, check that `run.timeframe.from` and `run.timeframe.to` are the values that you sent. At the retention limit, Cloudflare can cut the window and return no error.
Also look at `sampleInterval`. A value more than `1` means that the result is sampled.

## One-off query workflow

Use an inline query for a single check. It saves nothing, so it needs no cleanup:

```bash
cf o11y telemetry query --body '{
  "queryId": "tmp-worker-debug",
  "view": "events",
  "limit": 100,
  "dry": true,
  "timeframe": { "from": <from-ms>, "to": <to-ms> },
  "parameters": {
    "filterCombination": "and",
    "filters": [
      {
        "key": "$workers.scriptName",
        "operation": "eq",
        "type": "string",
        "value": "<worker-name>"
      }
    ]
  }
}'
```

Read `events.events[]`. Each event has `timestamp`, `$workers.event.request`, `$workers.event.response.status` and `$metadata`. The response can omit `sampleInterval`. In that case, the response does not show whether Cloudflare sampled the result.

Keep the Worker filter even when the route looks unique. Then a broad account query cannot get logs from another Worker with a similar path.

`events` is best to scan errors. The `invocations` view groups request logs by request ID. Use it when a request has many console or error entries.

The saved-query workflow (`cf o11y queries create`, then `--query-id`) returned HTTP 400 with no reason on an older `cf`.
It was not tested again, because it writes to the account. Use the inline query.

## Compare request volume

Use the inline query with `"view": "calculations"` for the same window length on different dates.
Not tested: the `calculations` view in an inline `--body`.

The total count is in `calculations[0].aggregates[0].value`. Change only the timeframe between two runs.

For broad activity checks, filter by Worker and request method first:

```json
[
  { "key": "$workers.scriptName", "operation": "eq", "type": "string", "value": "<worker-name>" },
  { "key": "$workers.event.request.method", "operation": "eq", "type": "string", "value": "POST" }
]
```

A broad POST count shows activity, but it is not a count for one feature. Add the exact route filter before you give the requests to a feature.

## Broader traffic incidents

Workers Observability, zone analytics, and product analytics answer different questions:

- Workers Observability shows Worker routes, statuses, invocations, and console errors.
- Cloudflare zone analytics shows all edge requests, pageviews, threats, and status/path groups.
- Product analytics shows visitors, referral sources, and application events.

Use at least two layers before concluding that traffic recovered.

### Zone analytics with GraphQL

Do not use `cf analytics dashboard get`. Cloudflare returns error `1015`, because that API is retired. Query the GraphQL API instead.

- This script is for macOS only. It reads the `cf` OAuth token from the `cf` config file, because `cf` has no GraphQL command for zone analytics.
- The token can be expired. Run `cf auth whoami` first.
- Never print the token or the config file. The script prints only the API response.

```bash
node - <<'NODE'
(async () => {
const fs = require('fs');
const raw = fs.readFileSync(
  `${process.env.HOME}/Library/Preferences/cloudflare/config/default.json`,
  'utf8'
);
const { oauth_token } = JSON.parse(raw);
const zone = '<zone-id>';
const query = `
  query {
    viewer {
      zones(filter: { zoneTag: "${zone}" }) {
        httpRequests1hGroups(
          limit: 1000
          filter: {
            datetime_geq: "<from-rfc3339>"
            datetime_lt: "<to-rfc3339>"
          }
        ) {
          dimensions { datetime }
          sum { requests pageViews threats }
        }
      }
    }
  }
`;
const res = await fetch('https://api.cloudflare.com/client/v4/graphql', {
  method: 'POST',
  headers: {
    authorization: `Bearer ${oauth_token}`,
    'content-type': 'application/json'
  },
  body: JSON.stringify({ query })
});
console.log(await res.text());
})();
NODE
```

Change only the two UTC timestamps when comparing equivalent windows. Zone totals include bots, static assets, and third-party traffic, so expect them to differ from human pageviews in product analytics.

### Audit configuration changes

Check deployments and Cloudflare configuration changes around the incident:

```bash
cf accounts logs audit list \
  --since <from-rfc3339> \
  --before <to-rfc3339> \
  --zone-id <zone-id> \
  --direction asc \
  --limit 1000
```

Compare the first bad interval with deployment, DNS, ruleset, cache purge, and tag-manager changes. A nearby change is correlation only; confirm it against request and error timing.
