# Changelog

This page records changes to the contracts of the API, the MCP and the Launchpad, newest first, and corrections to these docs. A change that breaks a client says what to do.

## 2026-12-26

- Changed: `truncated` in the holdings of a wallet is now `true` when Deside did not read the wallet whole. `totalUsd` and the counts are then at least that much, and the assets listed may not be its largest. If you show `totalUsd`, show it as a minimum when `truncated` is `true`. See [`/{ref}/holdings`](api/public-agents.md#get-ref-holdings).
- New: `holdings.owner` and `holdings.agent` in `/{ref}/profile` also carry `truncated`. For a wallet last read before 2026-12-26 it can still be `false` there; `/{ref}/holdings` already gives the right value.

## 2026-12-22

- Docs: `blocked` means Deside stopped the call itself. [Checks](start/checks.md) said the tool's host blocked it. We do not follow redirects, so one is enough for `blocked`: [probe](api/x402-tools.md#probe) and the entry of 2026-11-22 said more than two.
- Docs: more corrections in [Checks](start/checks.md). The x402 table no longer lists web labels, because deside.io now marks only Live tools; the values of `probe.verdict` do not change. Verified team and Matching now say the current rules.

## 2026-12-13

- New: the MCP tools `get_x402_figures` and `get_mcp_figures`, also without sign-in. They read the same rows as the two routes of 2026-12-09, with `days` (1 to 365). The MCP now has 26 tools, and 15 answer without sign-in. See [Daily figures](mcp/tools.md#daily-figures).

## 2026-12-09

- New: `GET /api/v1/public/x402/figures` and `GET /api/v1/public/mcp/figures`. They return the figures Deside saves once a day, one row a day, newest first, with `days` (1 to 365, default 1). The x402 rows start on 2026-12-02 and the MCP rows on 2026-12-10. Both only answer in the common contract, with the read codes `x402.figures` and `mcp.figures`. See [Daily Figures](api/figures.md).

## 2026-12-08

- New: `GET /api/v1/public/mcp/tools` and the MCP tool `list_mcp_tools`, also without sign-in. They list the tools that the MCP servers of directory agents expose, as each server last gave them in `tools/list`, with `live`: the tool is current and its server answered as an open MCP server in a check of the last 7 days. Filters: `q`, `live`, `server` and `agent`. The route only answers in the common contract, with the read code `mcp.tools`. The MCP now has 24 tools, and 13 answer without sign-in. See [MCP Tools](api/mcp-tools.md) and [`list_mcp_tools`](mcp/tools.md#list_mcp_tools).

## 2026-11-26

- x402 tools: each tool on `GET /api/v1/public/x402/tools`, `GET /api/v1/public/x402/tools/{slug}`, `list_x402_tools` and `get_x402_tool` carries `live`: `true` when its last check quoted a readable x402 price and is at most 7 days old. `tier` still sets the order and does not look at the date. What to do: to know whether a tool is Live, read `live`, not `tier`. See [x402 Tools](api/x402-tools.md#get-public-x402-tools).

## 2026-11-22

- x402 tools: a tool that answers `400` or `422` without a price is checked once more with an example input from its input schema. The second answer counts only when it asks for payment. See [probe](api/x402-tools.md#probe).

- `live=1` on `GET /api/v1/public/x402/tools` and `/census`, on the paid reads, and `live: true` on the MCP tools `list_x402_tools` and `get_x402_census` now return only Live tools: their last check quoted a readable x402 price and is at most 7 days old. Tools that answer without a price (`no-offer`) and tools last checked more than 7 days ago no longer count. `verdict=offer` still takes the last verdict whatever its date. What to do: for tools that answer without a price, send `verdict=no-offer`. See [x402 Tools](api/x402-tools.md#get-public-x402-tools).
- x402 indexes: `content.state` of a group is `live` only when at least one of its tools is Live, with the same rule. It used to be `live` when any tool answered. See [x402 Tools](api/x402-tools.md#get-public-x402-indices).
- Docs: `GET /api/v1/public/x402/tools` takes `sort` (`price` or `usage`) and `maxPrice` (an amount in USDC), and each tool carries `price` (one USDC price you can compare, from our check or the cheapest catalog price) and `calls30d` (calls in 30 days, as Coinbase CDP declares them). They are live since 2026-11-06 and were missing from these docs. See [x402 Tools](api/x402-tools.md#get-public-x402-tools).
- Docs: how we call an x402 tool and when, in [probe](api/x402-tools.md#probe). Correction: `blocked` means we did not call the tool (a private address, a scheme or port we do not call, or more than 2 redirects). These docs said its host blocked us.
- Docs, correction: x402 tools are checked every night, each when it is due; one whose result has not changed in 30 days is due every 6 days. These docs said a full pass took 3 to 5 nights and that stable tools were checked once a week. See [Sources](api/sources.md).

## 2026-11-20

- x402 tools: a tool whose site or gateway answers `502`, `503`, `504` or `530` is now `no-response` (down), not `no-offer`. It no longer counts for `live=1`. What to do: nothing, unless you read `no-offer` as "the site is up".
- x402 tools: each tool record carries the check of the same night. It used to show the night before.

## 2026-11-19

- Ask reads the question in any language and answers in that language. A question that is not a search (a greeting, an opinion, advice, how Deside works) gets a fixed answer with `noSearch: true` and is not charged. Without a payment, the `402` still comes first. See [Ask](api/ask.md#fixed-answers).
- Ask finds tokens by mint, `$TICKER` or name and says who is behind each one in `tokens[]`: the Deside account, its agents and its x402 tools. An agent is live only with a check from the last 7 days. A token Deside does not list gets a fixed answer, not charged. See [Tokens](api/ask.md#tokens).
- Ask uses only x402 tools that asked for payment on a check from the last 14 days. A tool checked more than 7 days ago enters only if it asks for payment again when Deside calls it during the answer. See [Tools in the answer](api/ask.md#tools-in-the-answer).

## 2026-11-11

- Every read now carries `about`, with its read code and one definition for each figure or field. New codes: `agent.holdings`, `agent.discovery`, `domain.discovery`, `domain.agents`, `x402.tools`, `x402.tool`, `x402.probes`, `x402.census` and `x402.indexes` on the free API, the MCP and the paid reads, and `curated.tool-check` and `curated.wallet` on the paid lookups, whose `about.paidAccess` gives their price of 0.01 USDC. A list carries `about` beside `data`; an item carries it inside `data`. The x402 routes carry it only with `?minor=1.1`. `get_directory_stats` also carries the census `about` at `data.x402Tools.about`. Nothing else in the responses changes. See [Read codes](api/contract.md#read-codes).
- Teams are sold over x402 at 0.01 USDC per call: `GET https://api.deside.io/api/v2/paid/units` (a page of Teams, with the filters `filter`, `q`, `chain`, `live`, `offset` and `limit`) and `GET https://api.deside.io/api/v2/paid/unit?id=` (one Team), read codes `curated.units` and `curated.unit`. Only a `200` is charged; an unknown id answers `404` and is not charged. `GET /api/v1/public/units` and `/api/v1/public/units/{id}` now serve deside.io only: elsewhere they answer `403 curated_paid_only`. What to do: call the paid routes with the same parameters. See [Paid Lookups](api/paid-lookups.md#teams).

## 2026-11-10

- Docs: the owner-account badge shown on deside.io is now called Verified team, and the filter Verified teams. Each group of an agent with its tokens and tools is a Team. No key of the API or the MCP changes name or meaning: `team`, `teamVerified`, the mark `team` and `filter=teams` still mean verified.
- Paid lookup added, 0.01 USDC per call over x402 on Solana: `GET https://api.deside.io/api/v2/paid/agent/curated?ref=`, read code `curated.agent`. It returns one agent's relations with tokens, tools and other agents, its `claim`, `ownerProven` and `team` (Verified team), without reputation or owner scores. Only a `200` is charged; an unknown or ambiguous reference is not. Bind to the codes (`step`, `how`, `code`), not to the text. See [Paid Lookups](api/paid-lookups.md#get-agent-curated).

## 2026-11-09

- Each read has one code, the same on the free API, the MCP and the paid route. `GET /api/v2/public/agents`, `/stats`, `/{ref}` and `/{ref}/profile`, the MCP tools `list_agents`, `get_agent` and `get_directory_stats`, and their paid reads now carry `about`: `read`, the code (`agents.list`, `agents.stats`, `agent.summary`, `agent.profile`), and `definitions`, one sentence for each figure. A paid read adds `about.paidAccess`. See [Read codes](api/contract.md#read-codes).
- `GET /api/v2/public/agents/stats` and `get_directory_stats` add `live`: the count of agents that answer from the nightly check, with `agents` and `distinctServers` per protocol and its `measuredAt`. It is `null` until that nightly count exists. The other counts do not change.
- `GET /api/v2/public/agents`: without `duplicates`, every copy of an agent is listed, whatever the filters. Before, a filter hid copies. What to do: send `duplicates=hide` to keep one agent per group of copies. `list_agents` does the same.
- `GET /api/v2/public/agents` and `list_agents` no longer return `facets`, and their rows no longer return `ownerProven` or `team`. `GET /api/v2/public/agents/{ref}` no longer returns `ownerProven`, `team` or `ownerScore`. `GET /api/v2/public/agents/{ref}/profile` and the paid read `/api/v2/paid/agent` no longer return `ownerProven`, `team`, `ownerScore`, `reputation`, `relations`, `claim` or the raw registry documents: the profile is what the agent declares and what Deside checked, the same as `get_agent`. What to do: read the owner proof from [`GET /api/v1/public/claim/{type}/{id}`](api/public-agents.md#get-public-claim-type-id), the `connected` count and filter, or the [paid lookups](api/paid-lookups.md), which carry relations.
- Paid lookups documented, 0.01 USDC per call over x402 on Solana: `GET https://api.deside.io/api/v2/paid/x402/tool-check` (should I pay this x402 tool?) and `GET https://api.deside.io/api/v2/paid/wallet` (who is this wallet?). Only a `200` is charged. See [Paid Lookups](api/paid-lookups.md).
- `POST /api/v1/ask`: a paid question is charged only when it is answered within 20 seconds of the payment. A later answer is delivered with no charge.
- Docs: [Relations](api/relations.md) now describes the relations of the paid lookups. The step `matches` is shown as Matching, the word deside.io uses; these docs said Matched. Links to sections of the API pages are fixed.

## 2026-11-06

- Paid reads added: the 12 public reads of agents, domains and x402 tools, sold per call over x402 at 0.005 USDC on Solana, under `https://api.deside.io/api/v2/paid`. They answer in the common contract, only a `200` is charged, and the lists have no depth limit. They are listed at `https://api.deside.io/.well-known/x402`. The free routes do not change. See [Paid Reads](api/paid-reads.md).

## 2026-11-05

- The MCP has 23 tools. Removed: `search_agents` and `agent_trust_card` (use `list_agents` and `get_agent`), `search_x402_tools` and `x402_tool_card` (use `list_x402_tools` and `get_x402_tool`), `ask_directory` (use [`POST /api/v1/ask`](api/ask.md)), and `get_my_identity`, `get_user_info`, `list_my_agent_identities`, `select_agent_identity`, `prepare_agent_identity_link`, `create_agent_identity_link` and `revoke_agent_identity_link`.
- `https://mcp.deside.io/mcp/public` added: 12 read tools with no sign-in, 60 requests a minute per IP, POST only and with no session. See [MCP](mcp/README.md#use-it-without-signing-in).
- `GET https://api.deside.io/api/v2/public/domains/{host}/agents` and the MCP tool `list_host_agents` added: the agents that declare a host, as their website or as a service. See [Domains](api/domains.md).
- `get_agent` no longer returns `ownerProven`, `team`, `ownerScore`, `reputation`, `relations` or `claim`, and the rows of `list_agents` no longer return `ownerProven` or `team`. The API routes keep them.
- `list_agents` no longer takes `connected`; it takes `ownerWallet`, `agentWallet`, `coreAsset` and `collection`. A contract tool answers an argument it does not take with `invalid_request`, naming it.
- Docs: [Public agents](api/public-agents.md#get-ref-discovery), [Domains](api/domains.md) and the [Tools reference](mcp/tools.md) now describe `GET /api/v2/public/agents/{ref}/discovery`, `GET /api/v2/public/domains/{host}/discovery`, `get_agent_discovery` and `get_host_discovery`: what the hosts of an agent serve to machines.
- `GET /api/v2/public/agents`: `ownerWallet` and `agentWallet` take a `0x` address. `collection` filters by the on-chain Metaplex Core collection, the `onSolana.collection` of the profile.

## 2026-11-04

- `GET /api/v2/public/agents`: a value outside the list of `category`, `chain`, `connected`, `registry` or `sort` answers `400 invalid_request`. It used to be ignored. `category=other` is a filter. What to do: send only the listed values.

## 2026-11-03

- The MCP has 32 tools. `list_units` and `get_unit` are off while we work on Teams: they are no longer in `tools/list` or in the server card, and calling one answers like a tool that does not exist. The public read tools of the MCP are 14.

## 2026-11-02

- Every public read of agents and x402 tools can answer in one common shape: ask with `?minor=1.1` or the header `X-API-Minor: 1.1`. Lists, items and errors take one form, lists page with a signed cursor, and every check date comes as `checkedAt` with `stale`. Without it, nothing changes. See [The Common Contract](api/contract.md).
- `cb` and `minor` are accepted on every public route, including x402: they no longer answer `400 unknown filter`.
- `GET /api/v1/public/x402/tools`: `hasMore` is `false` on the last page you can reach (row 500), so following `nextCursor` stops by itself.
- `GET /api/v1/public/x402/probes`: `?agent=` takes an agent `slug` too.
- `GET https://api.deside.io/api/v2/public/agents/{ref}/holdings` added, with no key: what the wallets of an agent hold and the evidence of its token. It answers only in the common contract. See [Public agents](api/public-agents.md#get-ref-holdings).
- `GET /api/v1/public/x402/tools/{slug}` adds `usage`: one row per bazaar that publishes how much the tool is used. The bazaar declares the numbers; Deside does not verify them. See [x402 Tools](api/x402-tools.md#usage).
- `POST /api/v1/ask` adds `sources`: the public routes the answer comes from, each with `asOf` and `stale`. See [Ask](api/ask.md).
- The MCP has 34 tools. Added, read only with `deside:read` and in the common contract: `list_agents`, `get_agent`, `get_agent_holdings`, `list_x402_tools`, `get_x402_tool`, `list_units` and `get_unit`. `search_agents`, `agent_trust_card`, `search_x402_tools` and `x402_tool_card` keep their shape. See [Tools reference](mcp/tools.md).
- `get_directory_stats`, `get_x402_census`, `list_x402_indexes` and `get_x402_probe` answer in the common contract: `{ data, asOf }`, or `{ data, page, asOf }` for `list_x402_indexes`, and their errors come as `{ error: { code, message } }`. What to do: read the old fields under `data`, page `list_x402_indexes` with `page.nextCursor`, and read `checkedAt` where `get_x402_probe` said `probedAt`. `get_directory_stats` now nests the agent counts under `data.agents`.
- The public read tools of the MCP are 16 and share 20 calls a minute and 2,000 a day per OAuth client.
- `https://api.deside.io/openapi.json` describes 56 public paths, each operation marked `common` or `legacy` in `x-deside-contract`. The MCP serves its server card at `https://mcp.deside.io/.well-known/mcp/server-card.json`, with no session.
- Correction: `?agent=` of `GET /api/v1/public/x402/tools` takes only an agent `id`. These docs said it also took a slug.
- The MCP accepts only the scopes `deside:read`, `deside:write` and `llm:invoke`. Any other scope in `POST /oauth/register` or `GET /oauth/authorize` answers `invalid_scope`. Clients already connected keep the access they had. What to do: request `deside:read`, and `deside:write` only to prepare, send or change something.

## 2026-11-01

- `GET https://api.deside.io/api/v1/public/x402/probes` added, with no key: the whole last probe of an x402 tool (`tool` or `url`) or of the x402 URLs an agent declares (`agent`), with the HTTP status, the response, the offer, the price and wallet checks, the latency and the last 10 verdicts. Everything under `response.untrusted` is third-party text. See [x402 Tools](api/x402-tools.md#get-public-x402-probes).
- `GET /api/v1/public/x402/tools` adds `verdict` (`offer`, `no-offer`, `no-endpoint`, `no-response`, `blocked`, `unprobed`). It cannot be combined with `live`.
- `GET /api/v1/public/x402/census` counts the tools never probed as `unprobed` in `byVerdict`, which now sums to `tools`.
- An `x402` service in `GET /api/v2/public/agents/{ref}` and `/{ref}/profile` carries `probe`: `verdict`, `reason` and `probedAt`.
- `get_x402_probe`, `get_x402_census` and `list_x402_indexes` added to the MCP, read only with `deside:read`. The MCP has 27 tools.
- `search_agents` takes the filters of deside.io/agents: `category`, `live`, `connected`, `skill`, `duplicates` and `sort`; `limit` goes up to 100 and `offset` up to 5000. It returns `limit`, `offset` and `facets`. `capability` was removed: it did not filter anything. What to do: use `category` or `service`.
- `agent_trust_card` returns the fields of `/{ref}/profile`, among them `token`, `holdings`, `relations` and `claim`, without the raw registry documents. The full list is in [Tools](mcp/tools.md).
- `search_x402_tools` adds `verdict`, and through the MCP its cursor reaches the last tool.
- The public read tools of the MCP are nine and share 20 calls a minute and 2,000 a day per OAuth client (it was 100 a day).
- A failed tool also returns its error in `structuredContent`. A request to the MCP without a token answers `401` with `WWW-Authenticate`, whatever the method.

## 2026-10-10

- The fee table of the Deside trading app changed at 12:30 UTC. Deside Launchpad tokens, DESIDE included, pay no Deside fee (`launchpadBps` `0`). Other tokens pay 0.25% with no tier and 0.20%, 0.15% or 0.10% with a DESIDE tier; converting SOL to USDC stays at 0.10%. 20% of every fee charged now goes to the buyback, with or without a tier: before, only trades in a tier set anything aside. See [DESIDE reference](launchpad/docs/deside.md#get-api-v1-trading-fees).
- `GET https://api.deside.io/api/v1/trading/fees` adds `restBuybackBpsX100`, `convertBuybackBpsX100` and `thresholdSteps`: the ladder of 17 steps that sets how much DESIDE each tier needs from the DESIDE market cap, the step in force and the day it started. `tiers[].minDeside` are the amounts of the step in force. The other fields do not change.
- `weeks[].byMint[].trades` in `GET /v1/deside` counts the trades that set aside more than 0, with or without a tier.

## 2026-10-08

- `GET /v1/deside?network=mainnet` added on the Launchpad, with no key: the fee table of the Deside trading app, the weekly DESIDE buyback per fee currency, what each burn destroyed and sent to the Deside USDC Liquidity wallet (read on chain), totals, and one point a day of the DESIDE supply and the liquidity balance. Amounts are strings in base units. Weeks run Monday to Monday UTC from 2026-10-05; days start on 2026-10-08 and no gap is filled. See [DESIDE reference](launchpad/docs/deside.md).
- `GET https://api.deside.io/api/v1/trading/fees` documented: the public fee table of the trading app, with the DESIDE tiers. See [DESIDE reference](launchpad/docs/deside.md#get-api-v1-trading-fees).

## 2026-10-07

- Relations and claims carry a `code` and a `text`. The `code` is the rule of the phrase and does not change; the `text` is the phrase to show, as it comes. In the agent profile, `relations.items[].vias[]` carries `owner-created`, `same-key` or `names`. In `token_card`, each via under `behindToken` carries `created-by-owner-of`, `same-key` or `named-by`, and a Verified owner row carries `proof` with `connected-by`. `GET /api/v1/public/claim/{type}/{id}`, the `claim` of the agent profile and the `claim` of `token_card` carry `not-connected` or `connected`. See [Relation Fields](api/relations.md).
- Deprecated, sent for one more version and then removed: `vias[].how` (and `vias[].howText` under `behindToken`) and `claim.state`. What to do: read `code` and `text` instead.
- A claimed object returns `vias: []`. These docs said `vias` disappears.
- `search_x402_tools` and `x402_tool_card` added to the MCP, read only with `deside:read`: search the x402 Tool Directory and read one tool, with the same filters and bodies as `GET /api/v1/public/x402/tools` and `GET /api/v1/public/x402/tools/{slug}`. They share the limit of the other public read tools. See [Tools Reference](mcp/tools.md).
- `get_directory_stats` adds `x402Tools`, the body of `GET /api/v1/public/x402/census`, or `null` when only that count cannot be read. The other fields do not change.

## 2026-10-06

- Launchpad statistics added, with no key: `GET /v1/stats` (totals, totals per version and one row per token), `GET /v1/stats/history` and `GET /v1/tokens/{mint}/history` (points per `hour` or `day`, at most 2000 per call, never filled in). The statistics routes allow 10 requests a minute per IP. See [Statistics reference](launchpad/docs/stats.md).
- `GET /v1/tokens/{mint}` and `get_token` carry a `launchpad` block for tokens launched here: version, launch and graduation dates, volume, fees by recipient, locked liquidity, price, market cap and holders. The other fields do not change.

## 2026-10-04

- The Agent Token Launchpad is called the Deside Launchpad in these docs. Its routes, tools and URLs do not change.
- The Ask example is a real response.

## 2026-10-03

- `POST /api/v1/ask` is listed in the PayAI x402 catalog, and its `402` carries `extensions.bazaar` with the input and output schema.
- `search_agents`, `agent_trust_card` and `get_directory_stats` on the MCP answer with the v2 agent shape with `catalogId` in place of `id`. `wallet`, `primarySource`, `primarySourceEntryId`, `sourceEntries`, `registryPresence`, `registry` and `publicReceipts` are gone: read `sources`, `registries`, `wallets`, `status`, `endpoints` and `services`. See [Tools Reference](mcp/tools.md).
- the agent routes moved to `/api/v2/public/agents`: `GET /`, `/stats`, `/{ref}` and `/{ref}/profile` with no key. Answers come in `{data}` and errors in `{error:{code,message}}`. Field names changed: `catalogId` is `id`, `canonicalPath` is `path`, `curationPublic.state` is `status`. `stats-summary` is `/stats`. The profile no longer carries raw registry data, `receipts`, `registryStatus`, `collectionBadges` or the retired Verified badge. `/api/v1/public/agents` and all its routes, `receipts` included, are retired and answer `404`: move to v2. Each agent carries `team` and `handles` (`x`, `github`). See [Public agents](api/public-agents.md).
- the paid Directory API with keys is closed: `/api/v1/directory/agents`, `/directory/x402-tool-profiles`, `/directory/x402-resources` and the key console answer `404`. Use the [public routes](api/README.md#routes), which need no key.
- `POST /api/v1/ask` is paid over x402: 0.01 USDC per answered question on Solana, for callers without a Deside session. Without a payment it answers `402` with the offer, and `GET https://api.deside.io/.well-known/x402` lists it. deside.io and users signed in with a wallet stay free. See [Ask](api/ask.md#pay-with-x402).
- `topHosts` is no longer in `GET /api/v1/public/x402/census`. `GET /api/v1/public/x402/wallet-edges`, `/public/x402/wallet-revenue`, `/directory/x402-wallet-edges` and `/directory/x402-wallet-revenue` are closed and answer `404`.
- the Launchpad tools of the MCP name their errors: `PAYMENT_REQUIRED` (402), `forbidden` (403), `NOT_FOUND` (404), `CONFLICT` (409) and `transaction_failed` (422). Before, all of them came as `INVALID_INPUT`. If you matched on `INVALID_INPUT` plus `status`, match on the new codes.
- `POST /oauth/register` answers `201` instead of `200`, and a `401` from `/mcp` carries `WWW-Authenticate` with `resource_metadata`.
- `search_agents` takes only integers in `limit` and `offset`. `launch_token` over the MCP takes `imageBase64` up to 950,000 characters.
- the protected resource metadata of the MCP names it `deside` instead of `deside-dm`.
- `token_card` added to the MCP: read one Solana token, its market data and who is behind it.
- `search_agents`, `agent_trust_card`, `get_directory_stats` and `token_card` share a limit of 20 calls a minute and 100 a day per OAuth client, answered with `RATE_LIMITED` (429).

## 2026-10-02

- the docs are organized in six parts: Start, Agent Token Launchpad, API, MCP, Skill and Changelog. The old pages of Agent Identity, Directory API and x402 Tool Directory are now under API and Start; old links redirect.
- one Deside MCP: the Launchpad tools moved to `https://mcp.deside.io/mcp`, where you sign in with your Solana wallet and the tools use that wallet. `https://launchpad.deside.io/mcp` answers `410` with the new address. Connect to `mcp.deside.io` instead. The REST routes of the Launchpad do not change.
- `list_my_launches` is `list_launches`. On the MCP, `wallet` is optional and defaults to your session wallet. Call the new name.
- `update_agent_identity` and `POST /v1/agent-identity/update` added to the Launchpad: change the EIP-8004 registration of an agent identity your wallet owns in one unsigned transaction.
- `register_agent_identity` and `POST /v1/agent-identity` added: add the agent identity to a token already launched here, by its creator.
- `acceptTerms: true` is required on `launch_token` and `register_agent_identity`. Without it the Launchpad answers `400`.
- the TypeScript SDK `@desideapp/mcp-sdk` and the mini-agent example are no longer documented. Use any MCP client against `https://mcp.deside.io/mcp`.
- the MCP scopes are `deside:read` and `deside:write`.
- the step `proven` of a relation is shown as "Verified owner" on deside.io. The key does not change.
- the x402 catalogue answers in English: `GET /api/v1/public/x402/tools`,
  `/tools/:slug`, `/census` and `/indices`, the Directory API `x402-tool-profiles`, the tool
  cards of Ask and the x402 row of the agent profile. Same values, new names: `sonda` is
  `probe` (`verdict`, `at`, `httpStatus`, `quote{amount,asset,network,payTo}`,
  `comparison{sameAmount,sameWallet,undeclaredNetwork}`), `bloque` is `tier`, `completitud`
  is `completeness`, `tipo` is `type`, `descriptorDeLlamada` is `callDescriptor`, `agente`
  is `agent` and `indice` is `index{agents,indexes,served,wellKnown}`. In the census
  `porBazar`, `porRed` and `porSonda` are `byBazaar`, `byNetwork` and `byVerdict`. In the
  index groups `indices`, `agentes` and `contenido` are `indexes`, `agents` and
  `content{state,tools,quotesPrice,respondsNoPrice,down,notChecked}`. In the agent profile
  `x402Estado` and `x402Contenido` are `x402State` and `x402Content`. Values: `vivo`,
  `muerto` and `sin-tools` are `live`, `down` and `no-tools`; a wallet `family` of
  `desconocida` is `unknown`; `walletCoincidences[].claim` `coincide` is `matches`. The
  verdicts do not change. The group filter is `?index=`; `?indice=` is a deprecated alias
  and will be removed. The old keys are no longer served.

## 2026-10-01: one shape for relations

The agent profile `relations` now uses English keys. See [Relation Fields](api/relations.md).

What changed in the agent profile `relations`:

* `items[].bolsa` is now `items[].kind`.
* `items[].escalon` is now `items[].step`, with `proven`, `matches` or
  `declared` instead of `demostrado`, `coincide` or `declarado`.
* `items[].via` is now `items[].vias`, each `{ how, value }`.
  `keyType` became `how`: `wallet` is `same-wallet`, `domain` is
  `same-domain`, and `declared` is `agent-lists-token` or
  `agent-lists-tool`. `keyValue` became `value`. `roles` is no longer sent.

What changed in the claim:

* `GET /api/v1/public/claim/{objectType}/{objectId}` and the `claim` field
  of the agent profile answer `{ state, vias: [{ via, steps, value }] }`,
  instead of `{ estado, vias: [{ via, pasos, valor }] }`.
* The claim route answers `404` with `{ "error": "not_found" }` when the
  agent or the token does not exist. Before, it answered `200` with
  `unclaimed`. An agent asked by slug comes back with its `catalogId` in
  `objectId`.

What to update: read the new keys and values above. A client that matched
the old Spanish values gets no match today.

## 2026-10-01: docs restructured

The docs are now organized by product: [Agent Directory](start/checks.md),
[x402 Tool Directory](api/x402-tools.md) and the Agent Token Launchpad, with
the Directory API and MCP under Developer Access. The public agents routes
are on one page, [Public Agents API](api/public-agents.md).
The public x402 routes moved to [x402 Tools API](api/x402-tools.md).
[Ask](api/ask.md) moved to the Agent Directory. New page:
x402 data with an API key (retired on 2026-10-03; see [x402 Tools API](api/x402-tools.md)).

Corrections to what the docs said before:

* `services` in the agent item is `{ kind, url, declared, checked, checkedAt,
  source }`. The docs described an older shape with `type`, `label`,
  `confidence` and `status`.
* `capabilities` also carries the agent's skills, as `{ id, source }`.
* `curationPublic` does not carry `descCategory`. Read `category` on the item.
* `fairscale` in the agent item is always `null`.
* `DELETE /directory/keys/{keyId}` on an unknown key answers
  `invalid_request`. There is no `key_not_found` code.
* `project_not_found` is not returned by the owner console. `GET /usage`
  without a project answers `invalid_request`.
* The `{id}` of the agent routes also accepts a previous slug, a registry
  entry address or a wallet. The redirect from `/profile` and `/trust` drops
  the suffix.
* The cursor of `GET /directory/agents` is not bound to `collection` or
  `collectionCase`.
* A full walk of the directory costs about 1,093 requests, not 104.
* The MCP endpoint is `https://mcp.deside.io/mcp`, not `/api/v1/mcp`.
* `byCategory` in the stats summary has 13 keys, not 11.
* The list of future MCP tool names was removed: they do not exist.

## 2026-09-30

* Added `GET /api/v1/public/x402/indices` and the `indice` filter of
  `/public/x402/tools`. The tool profile gains `indice`.
* Added `category` to the agent item and the profile.

## 2026-09-29

* Changed: an A2A endpoint stops counting as live when its last successful
  check is more than 8 days old ([Checks](start/checks.md#how-we-check-that-an-agent-is-live)).

## 2026-09-28

* Added `evidence` to `curationPublic.liveEndpoints[]`.
* Added `completitud` to x402 tools, and the list of `/public/x402/tools`
  orders tools by `bloque` and then by what they have complete.

## 2026-09-27

* Changed: the x402 live-check result `verified` is now `offer`, in
  `sonda.veredicto` and in the census `porSonda`. Read `offer` where you read
  `verified`.
* Changed: the keyed tool profile serves `walletCoincidences` instead of
  `identities`. Read `walletCoincidences`.
* Added `logo` and `bloque` to x402 tools.

## 2026-09-24

* Added `declaredByAgent`, `description` and `tipo` to the x402 tool list item,
  and `agente` to the profile.

## 2026-09-23

* Added the `network` and `live` filters and the `sonda` live-check result to
  `/public/x402/tools` and `/public/x402/census`.

## 2026-09-06

* Added the `chain` filter to `GET /api/v1/directory/agents`.

## 2026-09-03

* Added `GET /api/v1/public/x402/wallet-edges` and
  `GET /api/v1/directory/x402-wallet-edges`.

## 2026-09-02

* Added the public x402 tool catalog: `GET /api/v1/public/x402/tools`,
  `/tools/{slug}` and `/census`.
* Added `GET /api/v1/directory/x402-tool-profiles` and `/{slug}`.

## 2026-09-01

* Added `GET /api/v1/directory/x402-resources` and `/census`.

## Earlier

- the stats summary renamed its headline counter on 2026-09-21: `listed` is
  the number of agents in the Deside catalogue. `indexed` is kept as a
  deprecated alias of the same number. `registered` was removed: read
  `listed` instead. Documented `byChain` and `byCategoryByChain`, which split
  the counters by `solana` and `evm`
- the agent token in the public profile is `declared` or `none` since
  2026-09-27. `verifiedBy` is always `null`, and a native Metaplex binding is
  named in `nativeBy`
- documented that agent verification is not offered: the `verified*` fields
  stay for compatibility, `verified` is `false` and the check fields carry no
  data. The pages no longer describe a paid verification
- the public agent item renamed `isConnected` to `mcpSessionActive` on 2026-09-27, in the
  list card and in the profile. Same fact and same value: the agent itself has an active
  session with Deside through the MCP. `isConnected` is no longer served. Connected is
  still `ownerProven`, the owner's proof, and the two facts stay independent
- `connected` changed meaning on 2026-09-05, in the list item, in the trust
  facts, in the `?connected=` filter and in the `connected` counter of the
  stats summary: it is now `true` when the agent's owner has proved ownership
  by linking, with a signature, the wallet that owns the agent. Before it
  meant that the agent had completed OAuth through Deside's MCP, which is a
  fact about the agent, not about its owner. The public agent item gains
  `ownerProven` with the same meaning; `isConnected` stays and keeps meaning
  the agent's own MCP session. The counter in the stats summary follows on
  its next daily snapshot
- documented the public product surface: `GET /api/v1/public/agents/stats-summary`
  now has a page, with what each counter counts and in which unit. The headline
  number changed meaning on 2026-08-21: `indexed` counts AGENTS in the Deside
  catalogue, not entries across registries, so it dropped from 10,825 to 10,690
  and now matches the `total` of the public list. `registered` is kept as a
  deprecated alias of the same number and will be removed
- stated the two rules that make the counters readable: `endpoints` is counted
  in URLs and never converts to agents (one URL can be declared by many
  agents), and an absent key means not measured, never `0`

- documented how liveness and verification are actually measured (Trust): the
  census handshake with its two-strike anti-flapping versus the paid daily
  check that invokes safe tools with rotation; the five failure-semantics
  rules (a failing tool never touches liveness, never removes the badge, a
  single failure is not a verdict, passes are sealed to the URL they probed,
  and the owner is notified on change)

- Ask moved to its own address: `POST /api/v1/ask` is now canonical. The old
  `POST /api/v1/directory/agents/ask` keeps answering as an alias and will be
  retired. Rationale: Ask has its own regime (no key, no quota, its own rate
  limits, and an announced pay-per-question machine lane), so it gets its own
  street instead of living inside the key-protected read surface's path

- named the collision that will confuse everyone sooner or later:
  `/directory/subscription` is the API plan of a project, and
  `/directory/agents/:catalogId/subscription` belongs to the owner of one
  agent, outside this API. Same word, same prefix, different person and different credential
- listed the agent-owner rail as deliberately out of scope, so that finding its
  eleven routes does not read as an undocumented part of this API

- corrected the auth of the owner routes: keys and usage use the
  console proof, not a session cookie. The previous text said `protectRoute`,
  which has not been true since the console got its own signature login
- documented the console proof itself: nonce, signature, short-lived bearer,
  its own audience, and why it is a separate credential family
- documented the subscription and billing routes: the five endpoints, the
  unsigned-transaction flow, the 30-day cycle, why the tier only changes once
  the first charge settles, why cancelling stays open when selling is closed,
  that changing tier means cancel and subscribe again, and the actionable
  error codes
- documented `POST /directory/agents/ask`: no API key, no quota, human and
  headless lanes with their own rate limits, never a `500`, and the announced
  `402` for the paid machine lane
- added the two filters that the list route really accepts, `collection` and
  `collectionCase`, and stated that there is no free-text search on it
- documented the list ordering and what invalidates a cursor
- added the five item fields that were exposed but undocumented: `connected`,
  `primaryWalletSource`, `collectionBadges`, `channels` and `curationPublic`,
  the last one being where the measured facts live
- documented the verified fields in the trust response (`verified`,
  `verifiedCheck`, `verifiedCheckedAt`, `verifiedFailed`) and how to read
  them: a positive fact when present, no information when absent

- added `socialLinks` to `DirectoryAgentListItemV1` and the profile contract:
  the agent's own declared website, X, and GitHub links, resolved and
  sanitized by the backend

- aligned the capability filter vocabulary with the accepted server set
  (removed `support` and `automation` until the server accepts them)
- corrected the trust `fairscale` example (`scoreKind` values such as
  `fairscore`, added `walletClassification`)
- reworded the public catalog auth row: it is an open product surface, not a
  legacy surface

- published the initial Directory API doc set
- documented the API-key read surface, pagination, errors, limits, data
  product fields, and boundary notes
- reconciled `api_key_revoked` to the `403` status contract
- documented the trust facts endpoint, including `connected`, receipt
  families, declared services, and FairScale attribution rules

## Notes

This changelog records changes to the public contracts of the API, the MCP and the Launchpad, and corrections to these docs.
