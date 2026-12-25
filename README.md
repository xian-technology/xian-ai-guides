# xian-ai-guides

[![CI](https://github.com/xian-technology/xian-ai-guides/actions/workflows/validate.yml/badge.svg)](https://github.com/xian-technology/xian-ai-guides/actions/workflows/validate.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

`xian-ai-guides` gives an LLM the context it needs to write correct Xian smart contracts,
tests and GraphQL queries. Upload a file to Claude, ChatGPT, LM Studio or a similar tool,
then ask for what you need.

The repo holds two files and no code. Coding agents that load skills are better served by
[`xian-ai-skills`](https://github.com/xian-technology/xian-ai-skills). To let an assistant
act on a chain, use [`xian-mcp-server`](https://github.com/xian-technology/xian-mcp-server).

## Overview

| File | Upload it to |
| --- | --- |
| [`contracting-guide.md`](contracting-guide.md) | write, refactor or review contracts, and write their tests |
| [`bds_graphql_schema.json`](bds_graphql_schema.json) | write queries for indexed chain data |

```mermaid
flowchart LR
  User["Your prompt"] --> LLM["LLM session"]
  Guides["Guide files"] --> LLM
  LLM --> Contract["Contract code"]
  LLM --> Tests["Matching tests"]
  LLM --> Query["GraphQL query"]
  Runtime["Current Xian behavior"] --> Guides
```

## Quick Start

Upload the file and mention it in your prompt.

```text
Using the contracting guide provided, create a staking contract
for the Xian blockchain that supports per-pool reward deposits and
emergency withdrawals.
```

```text
Using the BDS GraphQL schema provided, write a query that returns
the most recent 50 transfers for token contract `currency`,
including the block height, timestamp, sender, recipient, and amount.
```

Check generated contracts with [`xian-linter`](https://github.com/xian-technology/xian-linter)
and test them before you deploy.

## What the Files Cover

### Contracting Guide

Language rules, state types, decorators, the standard library, common patterns and
pitfalls. It describes the `xian_vm_v2` runtime with execution revision `xvm-execution-23`
and gas schedule `xvm-gas-8`.

### GraphQL Schema

The complete schema of the read-only GraphQL API that a node with BDS (the indexed data
service) offers. It covers blocks, transactions, addresses, events, state and its history,
state patches and rewards. Its tables and columns match BDS schema 11.

- Global object IDs use `id`; numeric database IDs use `rowId`.
- JSONB fields return native JSON values. Numbers in columns such as event `data` and state
  values are tagged: a decimal is `{"__fixed__": "1.5"}`, and an integer outside the safe
  JavaScript range is `{"__big_int__": "1152921504606846976"}`.
- For trading, `dexMarket(tokenA:, tokenB:)` returns pool fills, reserves, 24-hour totals
  and paginated candles in one query.

The API comes from the PostGraphile v5 Amber preset in
[`xian-stack`](https://github.com/xian-technology/xian-stack). To run such a node, follow
the [installation guide](https://docs.xian.technology/node/installation) or the
[node skill](https://github.com/xian-technology/xian-ai-skills/blob/main/xian-node-skill/SKILL.md),
with an approved genesis and a matching node image.

## Principles

- **Context, not code.** Application logic lives in other repos.
- **In step with the runtime.** A change in `xian-contracting`, `xian-abci` or the indexed
  data that affects contracts or queries is also made here.
- **One topic per file.** An LLM gets only the context it needs.
- **Markdown and JSON only.** Every LLM can read them.

## Key Directories

All files are in the root:

- `contracting-guide.md` — contract reference
- `bds_graphql_schema.json` — GraphQL schema

## Validation

CI parses the JSON and checks that the guides are readable UTF-8. When you change a file,
compare the guide with `xian-contracting` and the schema with the GraphQL API of a current
BDS node.

## Related Docs

- [AGENTS.md](AGENTS.md) — guidance for AI agents and contributors
- [`xian-contracting`](https://github.com/xian-technology/xian-contracting) — the runtime the guide describes
- [`xian-py`](https://github.com/xian-technology/xian-py) — Python SDK with helpers for indexed queries
- [`xian-ai-skills`](https://github.com/xian-technology/xian-ai-skills) — skills for coding agents
- [`xian-mcp-server`](https://github.com/xian-technology/xian-mcp-server) — tools for AI assistants

## License

MIT, see [LICENSE](LICENSE).
