# Checks

Every agent and tool in Deside carries two kinds of fact: what it **declares**, and what we **checked**. This page defines each word once. The other pages link here.

## Agents

| Word | Field | Meaning |
|---|---|---|
| **Listed** | `listed` in the counts | The agent is in the Deside directory. Nothing more is checked. |
| **Declared** | `services[]` | The registry says so. We have not checked it. |
| **Live** | `services[].live`, `status.state = "responds"` | At least one declared endpoint replied to a real call on its own protocol. |
| **Connected** | `connected` in the counts and as a filter of the agent list, `connected` in Ask, `code` of the [claim route](../api/public-agents.md#get-public-claim-type-id) | The owner signed in to Deside and proved, by signing, that the agent is theirs. |
| **Verified team** | None: shown on deside.io only | The Deside account that owns the agent has a token connected to it in one of two ways. With the wallet that created the token: the account signed with that wallet, and also proved the website the token lists or linked the X account it lists. Without that wallet: the account proved the website the token lists, linked the X account it lists and added the token's address in Identity, under Your token. If that website has a `deside.json`, the token has to be in it. |

**Live does not mean good.** It tells you the agent answers, not that it does its job well. **Connected does not mean online.** It is a fact about the owner, not about the agent's uptime. **Verified team is about the owner's account**, not about the agent's quality.

**The agent list, the agent and its profile carry only what the agent declares and what Deside checked.** Connected and Verified team are Deside's own view of the owner, so they are not fields of an agent in the API or the MCP.

### status.state

| Value | Meaning |
|---|---|
| `responds` | Live: an endpoint replied in our last check. |
| `profile` | Not live now, but the agent has a readable profile. |
| `registered` | Only the registry entry. |

### How we check that an agent is live

We call each declared endpoint on its own protocol, not with a generic ping:

- An **MCP** server is live when it answers the MCP handshake, or asks for sign-in.
- An **A2A** agent is live when it answers a real A2A call, or asks for sign-in, in the last 8 days. A valid agent card alone is not enough.
- An **x402** endpoint is live when it answers with a valid payment offer.

**An error does not count as live.** Template URLs that were never filled in are not checked.

## Relations between agents, tokens and tools

A relation links an agent to a token or a tool, with a `step`:

| `step` | Shown as | Meaning |
|---|---|---|
| `declared` | Declared | The agent names this token or tool as its own. Not proven. |
| `matches` | Matching | They share a wallet or a website or, between an agent and a token, an X account. Not proven by the owner. |
| `proven` | Verified owner | The same owner proved, from their Deside account, that both are theirs. |

Relations are shown on deside.io. Over the API they come in the [paid lookups](../api/paid-lookups.md). See [Relations](../api/relations.md).

## Claim

[`GET /api/v1/public/claim/{type}/{id}`](../api/public-agents.md#get-public-claim-type-id) says whether the owner of an agent or a token has proven it. `code` is `not-connected` or `connected`, and `text` is `Not connected` or `Connected`. The old `state` (`unclaimed` or `proven`) is deprecated and will be removed. `vias[].via` is how the owner can prove it: `wallet`, `deside-json`, `dns`, `x` or `github`. A domain proven with `deside-json` or `dns` is shown as **Verified domain**.

**Verified means the owner proved they control this domain or wallet. It says nothing about the quality or value of a token or an agent.**

## x402 tools

The API and the MCP return the result of our last check of each tool in `probe.verdict`:

| `probe.verdict` | Meaning |
|---|---|
| `offer` | It answered with a payment offer. |
| `no-offer` | It answered without asking for payment, or with a payment request we cannot read. |
| `no-response` | It did not answer, or its site or gateway answered `502`, `503`, `504` or `530`. |
| `no-endpoint` | Its host answers, but this route does not exist (`404`, `405` or `410`). |
| `blocked` | We stopped the call ourselves. The tool's URL is a private address, uses a scheme or port we do not call, or redirects to another URL, which we do not follow. It does not mean the tool failed. |

A tool is **Live** (`live`) when its last check got a payment offer and is at most 7 days old. deside.io marks only Live tools.

**The check reads the payment request and does not pay.** `probe.comparison` says whether the price and wallet it asked match the catalog's. See [probe](../api/x402-tools.md#probe).

## What we do not measure

- Whether an agent or tool does its job well.
- Whether a price is fair.
- Whether a token is a good investment.
