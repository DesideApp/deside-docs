# Errors and limits

## Tool errors

A read tool in [the common contract](../api/contract.md#in-the-mcp) (`list_agents`, `get_agent`, `get_agent_holdings`, `get_agent_discovery`, `get_host_discovery`, `list_host_agents`, `get_directory_stats`, `list_x402_tools`, `get_x402_tool`, `get_x402_census`, `list_x402_indexes`, `get_x402_probe`) that fails returns `isError: true` and, in `structuredContent` and in `content[0].text`:

```json
{ "error": { "code": "not_found", "message": "agent not found" } }
```

`code` is one of `invalid_request` (400 or 409; a 409 also carries `candidates`), `not_found`, `rate_limited`, `unavailable` or `payment_required`. A missing session or scope still returns `AUTH_REQUIRED` or `insufficient_scope`, as below. An argument the tool does not take is `invalid_request`, and `message` names it with the arguments the tool takes. A value outside the tool's schema, such as a `category` that is not in its list, fails before the tool runs, with text starting `MCP error -32602`.

Any other tool that fails returns `isError: true` and a JSON object, both in `structuredContent` and as text in `content[0].text`:

```json
{ "error": "INVALID_INPUT", "status": 400, "message": "…", "data": { } }
```

| `error` | Status | When | What to do |
|---|---|---|---|
| `AUTH_REQUIRED` | 401 | No valid session. | Sign in again. |
| `insufficient_scope` | 403 | Your token lacks the scope; `requiredScope` says which. | Sign in again asking for that scope. |
| `INVALID_INPUT` | 400 | Bad parameters. | Read `message`; on launchpad tools, `data` holds the Launchpad's answer. |
| `PAYMENT_REQUIRED` | 402 | Launchpad: the transaction does not pay its Arweave storage. | Use the transaction the tool returned, unchanged. |
| `forbidden` | 403 | Launchpad: you are not the creator of the token. | Use the creator wallet. |
| `NOT_FOUND` | 404 | Nothing matches: no agent, no pool for that mint, or a transaction not found yet. | Check the id; retry a transaction a few seconds later. |
| `CONFLICT` | 409 | The state does not allow it: nothing to claim, already graduated, not ready to migrate. | |
| `transaction_failed` | 422 | Launchpad: the transaction is too big, its simulation failed, or it failed on chain. `data` carries `hint` and `logs`. | Prepare it again. |
| `RATE_LIMIT` | 429 | The API limit, on `token_card`. | Wait and retry. |
| `RATE_LIMITED` | 429 | Launchpad tools, or the MCP's own limit on `token_card`. A contract tool says `rate_limited`. | Wait and retry. |
| `launchpad_unavailable` | 503 | The Launchpad is unreachable or failing. | Retry later. |
| `public_read_limit_unavailable` | 503 | The limiter for public read tools is unavailable. | Retry later. |
| `UNKNOWN` | 500 or the original | Anything else. | Retry later. |

## Session errors

These come as an HTTP response on `/mcp`, before any tool runs:

| Status | `error` | When |
|---|---|---|
| 400 | `session_required` | A request after `initialize` without `mcp-session-id`. |
| 400 | `invalid_request` | `initialize` sent with `mcp-session-id`. |
| 401 | `AUTH_REQUIRED` | `initialize` without a valid bearer token. |
| 401 | `auth_required` | Any request other than `initialize` without a bearer token. The answer carries `WWW-Authenticate` with the protected resource metadata. |
| 401 | `invalid_token` | An expired or unknown bearer token. Refresh it. |
| 403 | `session_wallet_mismatch` | The bearer token belongs to another wallet than this session. |
| 403 | `session_mismatch` | The bearer token belongs to another wallet than this session. |
| 404 | `session_not_found` | Unknown or closed session. Run `initialize` again. |
| 409 | `session_conflict` | Two `initialize` for the same wallet at the same moment. Retry one. |
| 413 | `payload_too_large` | Body over 1 MB. |

## Errors without sign-in

`https://mcp.deside.io/mcp/public` answers these as an HTTP response, before any tool runs:

| Status | `error` | When |
|---|---|---|
| 400 | `invalid_request` | A JSON-RPC batch. Send one message per request. |
| 400 | `INVALID_INPUT` | The body is not valid JSON. |
| 405 | `method_not_allowed` | Any method other than POST. |
| 413 | `payload_too_large` | Body over 64 KB. |
| 429 | `rate_limited` | Over 60 requests a minute from your IP. `Retry-After` says 60. |
| 503 | `busy` | Too many requests open at once. `Retry-After` says 5. |

A tool that hits the API limits of your IP returns `rate_limited`, as any contract tool.

## OAuth errors

`/oauth/register` and `/oauth/token` answer `400` with `{"error": "…", "error_description": "…"}`: `invalid_client_metadata`, `invalid_redirect_uri`, `invalid_scope`, `invalid_request`, `invalid_grant`, `unsupported_grant_type`. Over the limit: `429 RATE_LIMITED`.

## Limits

| What | Limit |
|---|---|
| Signed in, the 16 read tools that read the public API: `list_agents`, `get_agent`, `get_agent_holdings`, `get_agent_discovery`, `get_host_discovery`, `list_host_agents`, `get_directory_stats`, `token_card`, `list_x402_tools`, `get_x402_tool`, `get_x402_census`, `list_x402_indexes`, `get_x402_probe`, `list_mcp_tools`, `get_x402_figures`, `get_mcp_figures` | 20 a minute and 2,000 a day per OAuth client, together |
| Without sign-in, `/mcp/public` | 60 requests a minute per IP, plus the [API limits](../api/errors-and-limits.md) of your IP |
| Launchpad, per wallet | 60 requests and 2 launches a minute |
| Launchpad, whole | 600 requests and 30 launches a minute |
| `/oauth/register` | 30 a minute per IP |
| Other `/oauth/*` | 60 a minute per IP |
| Sign link | 2 minutes, once |
| Prepared transaction | About 60 seconds |
