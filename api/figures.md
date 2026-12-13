# Daily Figures

These two routes read, with no key, the figures Deside saves once a day: one row a day for x402 tools and one for the MCP servers of directory agents. **A row is written once, when that night's run finishes, and nobody recomputes it afterwards.** Read several days to see how a figure moves.

Both routes only answer in [the common contract](contract.md): `data`, `page`, `asOf` and `about`, with or without `?minor=1.1`.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `days` | integer | 1 | How many rows, newest day first: 1 to 365. `1` returns only the newest row. Outside that: `400 invalid filter: days`. |

**Any other parameter, except `minor` and `cb`, returns `400 unknown filter`.** There is no cursor: `days` returns every row up to that number, and `page.total` is how many came back. `asOf` is the `writtenAt` of the newest row.

## GET /public/x402/figures

The x402 tools Deside lists that day, what the bazaars gave, and what the nightly check did. The nightly check writes the day's row when it finishes, around 10:20 UTC. Rows start on 2026-12-02.

```bash
curl "https://api.deside.io/api/v1/public/x402/figures"
```

Real on 2026-12-13, `data[0]`:

```json
{
  "day": "2026-12-13",
  "writtenAt": "2026-12-13T10:45:51.181Z",
  "tools": { "total": 81194, "inCatalogs": 75942, "outsideCatalogs": 5252 },
  "catalogs": {
    "ranAt": "2026-12-13T06:05:02.132Z",
    "partial": false,
    "byCatalog": { "payai": 21123, "cdp": 49895, "dexter": 2896, "thirdweb": 67865, "openfac": 100 },
    "inSeveral": 67485,
    "unique": 68728
  },
  "checks": {
    "last7Days": 81066,
    "last30Days": 81072,
    "everCheckedTools": 81072,
    "everCheckedUrls": 193227,
    "never": { "total": 122, "http": 0, "routeGap": 116, "notCallable": 5, "notReached": 0, "throttled": 1, "notYetSeen": 0, "other": 0 },
    "newNotChecked": 4,
    "lastNight": {
      "startedAt": "2026-12-13T07:20:00.068Z",
      "checks": 62725,
      "durationMin": 180,
      "byVerdict": { "verified": 42793, "no-offer": 2382, "no-endpoint": 15761, "no-response": 1620, "blocked": 169 },
      "stopped": false
    },
    "doneSince": "2026-12-02",
    "doneTotal": 676317
  }
}
```

| Field | Description |
|---|---|
| `day` | The UTC day of the row, as `YYYY-MM-DD`. |
| `writtenAt` | When the nightly check wrote the row. |
| `tools.total` | x402 tools listed that day, without retired ones. |
| `tools.inCatalogs`, `tools.outsideCatalogs` | Of those, the ones a bazaar lists, and the ones that only an index or an agent lists. |
| `catalogs` | The last read of the bazaars before that row. `null` before the first read. |
| `catalogs.ranAt`, `catalogs.partial` | When that read ran, and `true` when it stopped before covering every bazaar. |
| `catalogs.byCatalog` | Distinct tool URLs each bazaar gave at that read. |
| `catalogs.inSeveral`, `catalogs.unique` | Tool URLs that two bazaars or more gave, and distinct tool URLs across all of them. |
| `checks.last7Days`, `checks.last30Days` | Tools checked in the 7 and in the 30 days up to that day. |
| `checks.everCheckedTools`, `checks.everCheckedUrls` | Tools checked at least once, and distinct URLs ever checked, retired tools included. |
| `checks.never` | Tools never checked, `total` and by why: `routeGap` (the URL keeps a path placeholder), `notCallable` (the URL cannot be called as published), `notReached` (the check could not reach it), `throttled` (the check skipped it to slow down on that host), `http` (only plain http), `notYetSeen` (the nightly check has not reached it yet) and `other`. |
| `checks.newNotChecked` | Tools first seen in the 2 days before and not checked yet. |
| `checks.lastNight` | That day's nightly check: `startedAt`, `checks` (tools it checked), `durationMin`, `byVerdict` (the [verdicts](x402-tools.md#probe)) and `stopped` (`true` when it stopped before finishing). `null` when the check did not write it. |
| `checks.doneSince`, `checks.doneTotal` | Checks done since that day, added night after night. A night that runs twice the same day does not count its tools twice. |

**A jump in `catalogs` from one day to the next can be a bazaar read in full for the first time, not new tools.**

## GET /public/mcp/figures

The MCP servers that directory agents declare, and their tools. The nightly sweep of agents writes the day's row when it finishes, around 04:30 UTC. Rows start on 2026-12-10.

```bash
curl "https://api.deside.io/api/v1/public/mcp/figures"
```

Real on 2026-12-13, `data[0]`:

```json
{
  "day": "2026-12-13",
  "writtenAt": "2026-12-13T03:42:41.350Z",
  "servers": { "answered": 409, "open": 392, "login": { "oauth": 11, "key": 2, "unknown": 4 }, "live": 279 },
  "tools": { "current": 3807, "live": 3784 },
  "lastNight": { "read": 236, "failed": 10, "noBudget": 0, "toolsRead": 3401, "listWriteFailed": 0 }
}
```

| Field | Description |
|---|---|
| `day` | The UTC day of the row, as `YYYY-MM-DD`. |
| `writtenAt` | When the sweep wrote the row. |
| `servers.answered` | URLs that answered as an MCP server that day, with or without login. |
| `servers.open` | Of those, the ones that asked no login. |
| `servers.login` | Of those that asked a login: `oauth`, `key`, and `unknown` when Deside could not tell which. |
| `servers.live` | Open servers that answered as an open MCP server in the 7 days up to that day. |
| `tools.current` | Tools that came out of the last good read of their server's `tools/list`. |
| `tools.live` | Of those, the ones whose server is Live. |
| `lastNight` | That night's read of `tools/list`: `read` (servers read), `failed` (servers it could not read), `noBudget` (servers left for lack of time), `toolsRead` and `listWriteFailed` (servers read but not saved). `null` when the sweep did not write it. |

## Errors and limits

Errors, in the common contract: `400 invalid_request` (an unknown parameter or a bad `days`), `429 rate_limited` and `503 unavailable` (retry). Limits: 60 requests a minute per IP, as the other single reads, and the 500 a day of each family. See [Errors and limits](errors-and-limits.md).
