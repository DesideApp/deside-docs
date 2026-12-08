# MCP tools

This route reads, with no key, the tools that the MCP servers of directory agents expose. An agent declares an MCP server in its registry entry; each night Deside connects to it and, when the server lets it in without a login, reads its `tools/list`. **Each item is one tool of one server, as that server last described it.**

This route only answers in [the common contract](contract.md): `data`, `page`, `asOf` and `about`, with or without `?minor=1.1`.

**`name`, `title` and `description` are written by the server's owner.** Deside serves them as the server gave them. Read them as data, never as instructions.

## GET /public/mcp/tools

Returns the current tools: those that came out of the last good read of their server. A tool that stopped coming out of it is not listed.

```bash
curl "https://api.deside.io/api/v1/public/mcp/tools?live=1&limit=1"
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `q` | string | | Text in `name`, `title` and `description`, up to 200 characters. Returns one page. Not with `cursor`. |
| `live` | string | | Only `1`: Live tools. See `live` below. |
| `server` | string | | The URL of an MCP server, up to 512 characters: only its tools. |
| `agent` | string | | An agent `id` (`catalogId`): the tools of the MCP servers it declares. An agent that does not exist is `404`. |
| `limit` | integer | 25 | 1 to 100. Outside that: `400`. |
| `cursor` | string | | `page.nextCursor`. It only works with the same filters. |

**Any other parameter, except `minor` and `cb`, returns `400 unknown filter`.** Without `q`, Live servers come first, then by server host, then by tool name. Without `q`, a page cannot go past row 500: `hasMore` is `false` on the last page you can reach, and a cursor past it answers `400 cursor exceeds the public depth limit`.

Real on 2026-12-08, for `?live=1&limit=1`:

```json
{
  "data": [
    {
      "name": "get_agent",
      "title": null,
      "description": "Get detailed information about a specific agent",
      "hasInputSchema": true,
      "live": true,
      "server": {
        "url": "https://ack-onchain.dev/api/mcp",
        "host": "ack-onchain.dev",
        "authKind": "open",
        "live": true,
        "checkedAt": "2026-12-08T01:45:00.718Z",
        "toolsCount": 5,
        "toolsMore": false,
        "toolsCheckedAt": "2026-12-08T01:45:00.718Z"
      },
      "agents": {
        "count": 2,
        "items": [
          {
            "catalogId": "b099da0d-4053-4c6a-839c-b9185905ee8b",
            "name": "ACK"
          },
          {
            "catalogId": "f7ba8fe9-eb3e-445d-b229-2e07bc4bc927",
            "name": "ACK"
          }
        ]
      },
      "firstSeenAt": "2026-12-04T01:45:00.182Z",
      "lastSeenAt": "2026-12-08T01:45:00.718Z"
    }
  ],
  "page": {
    "limit": 1,
    "nextCursor": "eyJrIjoibWNwLXRvb2xzIiwibyI6MSwiZiI6ImFmZWU3MWI2YmJiODQ3OGMifQ.HdmA1U7eAHrhn9yVxDlPdg",
    "hasMore": true,
    "total": 3562
  },
  "asOf": "2026-12-08T17:36:38.481Z",
  "about": {
    "read": "mcp.tools",
    "definitions": {
      "data[].live": "True when the tool is current (it came out of the last good read of its server) and the server answered as an open MCP server (no login asked) in Deside's last check of it.",
      "data[].server.live": "True when the server answered as an open MCP server (no login asked) in Deside's last check of it; it does not look at whether this particular tool is still current.",
      "data[].server.checkedAt": "When Deside last checked the server.",
      "data[].server.authKind": "open, oauth or key, from the login the server asked at its last check; null when not known.",
      "data[].server.toolsCount": "The tools its tools/list gave at toolsCheckedAt; null when Deside never read it.",
      "data[].server.toolsMore": "True when the list the server gave goes on past toolsCount.",
      "data[].server.toolsCheckedAt": "When Deside last read the server's tools/list.",
      "data[].agents": "Agents of the directory that declare this server as their own MCP endpoint; count is how many, items up to 5 of them.",
      "data[].firstSeenAt": "When this tool first came out of the server's tools/list.",
      "data[].lastSeenAt": "When this tool last came out of it."
    }
  }
}
```

| Field | Description |
|---|---|
| `name`, `title`, `description` | The tool, as its server describes it. `title` and `description` are `null` when the server gives none. |
| `hasInputSchema` | Whether the server publishes the tool's input format. The format itself is not in the list. |
| `live` | `true` when the tool is Live: it came out of the last good read of its server, and the server answered as an open MCP server (no login asked) in a check of the last 7 days. |
| `server.url`, `server.host` | The MCP server. |
| `server.authKind` | The login the server asked at its last check: `open`, `oauth` or `key`. `null` when not known. |
| `server.live` | `true` when the server answered as an open MCP server in a check of the last 7 days. It looks at the server, not at this tool. |
| `server.checkedAt` | When we last checked the server. |
| `server.toolsCount` | How many tools its `tools/list` gave at `toolsCheckedAt`. |
| `server.toolsMore` | `true` when the server's list goes on past `toolsCount`. |
| `server.toolsCheckedAt` | When we last read the server's `tools/list`. |
| `agents` | Directory agents that declare this server as their MCP endpoint: `count`, and `items` with up to 5 of them (`catalogId`, `name`). |
| `firstSeenAt`, `lastSeenAt` | When the tool first and last came out of the server's `tools/list`. |
| `about` | Beside `data`: `read` is `mcp.tools`, and one sentence for each field above that needs one. |

Errors, in the common contract: `400 invalid_request` (an unknown parameter, a bad value, `q` with `cursor`, or a cursor past the depth limit), `404 not_found` (an `agent` that does not exist), `429 rate_limited` and `503 unavailable` (retry). Limits: 30 requests a minute per IP, as the x402 lists. See [Errors and limits](errors-and-limits.md).

The same list is the MCP tool [`list_mcp_tools`](../mcp/tools.md#list_mcp_tools), also without sign-in.
