<!--
  robinhood-toolkit · project readme
  Author: nirholas · https://github.com/nirholas/robinhood-toolkit
  License: All Rights Reserved (c) 2026 nirholas
-->

# robinhood-toolkit

robinhood-toolkit is a monorepo for building on Robinhood Chain and the Robinhood Crypto Trading API. It holds a viem-based chain SDK, a read-only MCP server for Robinhood Chain, an Ed25519-signed Robinhood Crypto client with a policy-guarded MCP server, runnable examples, and 64 build prompts you can hand to a coding agent.

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#packages">Packages</a> ·
  <a href="prompts/">Build prompts</a> ·
  <a href="examples/">Examples</a> ·
  <a href="#network-parameters">Networks</a> ·
  <a href="#faq">FAQ</a>
</p>

<!-- three.ws:badges -->
[![GitHub stars](https://img.shields.io/github/stars/nirholas/robinhood-toolkit?style=flat&logo=github)](https://github.com/nirholas/robinhood-toolkit/stargazers) [![Last commit](https://img.shields.io/github/last-commit/nirholas/robinhood-toolkit?style=flat)](https://github.com/nirholas/robinhood-toolkit/commits) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat)](https://github.com/nirholas/robinhood-toolkit/pulls) [![AI agent friendly](https://img.shields.io/badge/AI%20agents-AGENTS.md%20%2B%20llms.txt-6d5dfc?style=flat)](https://github.com/nirholas/robinhood-toolkit/blob/HEAD/AGENTS.md)
<!-- /three.ws:badges -->

Robinhood opened up to developers on two fronts: **Robinhood Chain**, an
Arbitrum Orbit L2 that went to public mainnet on 2026-07-01 with permissionless
contract deploys, and the **Robinhood Crypto REST API** for programmatic
trading.

This repository is the practical layer on top of both: network constants you can
trust, code that runs as written, and a prompt library you can hand to a coding
agent to build any piece of it.

## Why this exists

The official documentation tells you what the endpoints are. It does not tell
you how to wire a datafeed into a candlestick chart, how to structure a strategy
loop that will not liquidate you at 4am on a 24/7 venue, or how to get the same
codebase onto five different hosts. That gap is what this fills.

Network parameters were confirmed by direct RPC calls rather than copied from
documentation. Anything that could not be verified is labeled `UNVERIFIED`
inline with instructions for checking it yourself.

## Network parameters

| | Mainnet | Testnet |
|---|---|---|
| Chain ID | `4663` | `46630` |
| RPC | `https://rpc.mainnet.chain.robinhood.com` | `https://rpc.testnet.chain.robinhood.com` |
| Explorer | [robinhoodchain.blockscout.com](https://robinhoodchain.blockscout.com) | [explorer.testnet.chain.robinhood.com](https://explorer.testnet.chain.robinhood.com) |
| Sequencer feed | `wss://feed.mainnet.chain.robinhood.com` | `wss://feed.testnet.chain.robinhood.com` |
| Gas token | ETH | ETH |
| Faucet | n/a | [faucet.testnet.chain.robinhood.com](https://faucet.testnet.chain.robinhood.com) |

Stack: Arbitrum Orbit (Nitro), settles to Ethereum, Ethereum blobs for data
availability. Observed ~101ms block times and ~0.055 gwei gas. Solidity and
Vyper deploy unmodified; deployment is permissionless.

Core contracts: WETH `0x0Bd7D308f8E1639FAb988df18A8011f41EAcAD73` ·
USDG `0x5fc5360D0400a0Fd4f2af552ADD042D716F1d168`

## Quick start

Requires Node.js `^22.20.0 || >=24.5.0` (the `engines` range in `package.json`).

```sh
git clone https://github.com/nirholas/robinhood-toolkit
cd robinhood-toolkit
npm install
```

Run the first example. It is read-only: no wallet, no key, no funds.

```sh
cd examples/01-hello-chain && node index.mjs
```

Confirm you can reach the chain:

```sh
cast chain-id --rpc-url https://rpc.mainnet.chain.robinhood.com
# 4663
```

Or without Foundry:

```sh
curl -s https://rpc.mainnet.chain.robinhood.com \
  -H 'content-type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"eth_chainId","params":[]}'
# {"jsonrpc":"2.0","id":1,"result":"0x1237"}
```

Then pick a track from [`prompts/`](prompts/).

## Packages

All packages live in [`packages/`](packages/) and are linked together by npm workspaces.

| Package | Install | What it is |
|---|---|---|
| [`robinhood-chain`](packages/robinhood-chain/) | `npm i robinhood-chain viem` | The chain SDK: viem chain definitions with Multicall3 declared, verified token constants, formatting that never guesses decimals, on-chain address verification against ticker collisions, and adaptive `eth_getLogs` scanning |
| [`robinhood-chain-mcp`](packages/robinhood-chain-mcp/) | `npx robinhood-chain-mcp` | Read-only MCP server with 8 tools. Gives Claude Code, Claude Desktop, Cursor, or any MCP host the ability to read Robinhood Chain: network status, balances, token metadata, transactions, DEX pairs, and an anti-scam token address verifier. Holds no keys and cannot sign or send |
| [`rh-crypto`](packages/rh-crypto/) | `npm i rh-crypto` | Zero-dependency Ed25519-signed HTTP client for the Robinhood Crypto Trading API, with byte-exact request signing and keypair generation |
| [`rh-crypto-mcp`](packages/rh-crypto-mcp/) | run from a clone | MCP server that exposes the Robinhood Crypto Trading API as 8 tools behind a server-side policy guard. `place_crypto_order` requires an explicit `confirmed: true` |
| [`@nirholas/rh-mcp`](packages/rh-mcp/) | `npm i @nirholas/rh-mcp` | Client-side tooling for a Robinhood Trading MCP connection: enumerate and diff the live tool surface, and enforce policy guardrails on agent-initiated writes |
| [`robinhood-risk`](packages/risk/) | `npm i robinhood-risk` | Trust-assumption model, accessible risk disclosure UI, a persisted pre-transaction acknowledgment gate, and a sequencer liveness monitor |
| [`bridge`](packages/bridge/) | run from a clone | Per-chain bridged-token registry with an on-chain verifier, symbol resolution that refuses to guess, and a withdrawal cost model that carries the challenge period as a required field |
| [`@robinhood-toolkit/network`](packages/network/) | run from a clone | Typed chain definitions, a failover RPC client factory, the sequencer feed reader, and EIP-3085 wallet payloads |
| [`@robinhood-toolkit/wallet`](packages/wallet/) | run from a clone | Keystore-backed development signer with a hard network guard and a funding gate. Testnet by default |
| [`@robinhood-toolkit/agent`](packages/agent/) | run from a clone | Autonomous strategy loop skeleton with a kill switch and a backtesting harness. Paper mode is the default |
| [`toolkit-token`](packages/toolkit-token/) | Foundry project | A capped, mintable ERC-20 with EIP-2612 permit, deployed and verified on Robinhood Chain |

Connect the chain MCP server to an agent in one command:

```sh
claude mcp add robinhood-chain -- npx -y robinhood-chain-mcp
```

Reach for `robinhood-chain` before hand-rolling constants. It encodes the traps
that cost the most time here: USDG has **6** decimals rather than 18, two live
tokens on mainnet both answer to the symbol `USDG`, viem's `multicall()` throws
outright without a `contracts.multicall3` entry, and `eth_getLogs` enforces two
independent caps of which one misreports itself as a parameter error.

## Build prompts

64 self-contained build tasks across nine tracks. Each states its goal,
prerequisites, verified reference facts, steps, deliverable, and verification
procedure. Hand one to a coding agent or work it yourself.

| Track | Files | Covers |
|---|---|---|
| [00-foundations](prompts/00-foundations/) | 6 | Network setup, wallets, bridging, trust assumptions |
| [10-chain](prompts/10-chain/) | 10 | Contract deploys, Stock Tokens, Uniswap, Morpho, Chainlink, indexing |
| [20-crypto-api](prompts/20-crypto-api/) | 8 | REST API auth, market data, orders, streams |
| [30-agentic-mcp](prompts/30-agentic-mcp/) | 7 | Connecting agents, enumerating tools, adapters |
| [40-charting](prompts/40-charting/) | 8 | DexScreener data, TradingView charts, custom datafeeds |
| [50-autonomous](prompts/50-autonomous/) | 8 | Strategy loops, backtesting, paper mode, execution |
| [60-site](prompts/60-site/) | 6 | The documentation site |
| [70-deploy](prompts/70-deploy/) | 6 | Cloudflare, Vercel, Railway, Cloud Run, GitHub Pages |
| [80-safety](prompts/80-safety/) | 5 | Keys, guardrails, simulation, audit logs, incidents |

## Deploy

The site in [`site/`](site/) is a single codebase that deploys to Cloudflare
Pages, Vercel, Railway, Google Cloud Run, and GitHub Pages. See
[prompts/70-deploy](prompts/70-deploy/) for the config each target needs and the
one gotcha that breaks a naive port between them.

## Things worth knowing before you build

**The chain is centralized today.** Robinhood operates both the sequencer and
the proposer, and [L2BEAT](https://l2beat.com/scaling/projects/robinhood) rates
its risk profile accordingly because fewer than five external actors can submit
fraud challenges. That is a normal place for a young L2 to be, and it is also a
real trust assumption. Size positions with it in mind.

**Canonical bridge withdrawals take about 7 days.** That is the standard
optimistic challenge period, not a bug. Partner routes (LayerZero, Chainlink
CCIP, Relay, Across, LiFi) exit faster for a fee.

**Bridged token addresses differ from their Ethereum counterparts.** Resolve
addresses on the chain you are actually on.

**Stock Token addresses come from a live registry.** Robinhood warns explicitly
that a token matching a ticker at a different address is not canonical. Query
the registry at runtime; never hardcode. See
[prompts/10-chain/05](prompts/10-chain/05-query-stock-token-registry.md).

**On-chain balances are not Robinhood Crypto account balances.** Self-custody
wallet services run through Robinhood Non-Custodial, Ltd., a separate legal
entity from Robinhood Crypto, LLC. Same company, deliberately integrated
product, distinct custody.

**Nobody is supervising your agent.** Robinhood states it does not control,
supervise, monitor, recommend, or audit connected agents. Read
[prompts/80-safety](prompts/80-safety/) before anything of yours places an order
unattended.

## FAQ

### What is robinhood-toolkit?

A monorepo of eleven packages, nine example directories under
[`examples/`](examples/), and 64 build prompts under [`prompts/`](prompts/) for
developers building on Robinhood Chain (an Arbitrum Orbit L2) and the Robinhood
Crypto Trading API. See [Packages](#packages) for what each one does.

### What are the Robinhood Chain network parameters?

Mainnet chain ID `4663` with RPC `https://rpc.mainnet.chain.robinhood.com`, and
testnet chain ID `46630` with RPC `https://rpc.testnet.chain.robinhood.com`. Gas
is paid in ETH. The full table, including explorers, sequencer feeds and the
testnet faucet, is in [Network parameters](#network-parameters).

### How do I let an AI agent read Robinhood Chain?

Run `claude mcp add robinhood-chain -- npx -y robinhood-chain-mcp` (or add the
same `npx -y robinhood-chain-mcp` command to any MCP host). The server exposes 8
read-only tools: `get_chain_info`, `get_balance`, `get_token_balance`,
`get_token_info`, `verify_token_address`, `get_transaction`, `search_pairs` and
`read_contract`. It never holds a key, never signs and never sends a
transaction, and `read_contract` refuses any function that is not `view` or
`pure`.

### Can an agent place Robinhood Crypto orders through this repo?

Yes, through [`rh-crypto-mcp`](packages/rh-crypto-mcp/), which you run from a
clone (it is not on npm). It needs `RH_API_KEY` and `RH_PRIVATE_KEY` (a base64
Ed25519 seed from `npm run keygen` in `packages/rh-crypto`). Every write passes a
server-side policy guard that enforces the limits in your policy file
(`allowed_symbols`, `max_order_notional_usd`, `max_orders_per_day`,
`max_position_concentration`, `require_simulation_before_write`), and
`place_crypto_order` only runs with a literal `confirmed: true`.
`review_crypto_order` simulates an order and never places anything. A policy
file is shown in [`config/agent-policy.json`](config/agent-policy.json).

### How are Robinhood Crypto API requests signed?

With Ed25519 from Node's built-in `node:crypto`, which is why
[`rh-crypto`](packages/rh-crypto/) has no dependencies. The signed message is
`apiKey + timestamp + path + method + body`, sent with the `x-api-key`,
`x-signature` and `x-timestamp` headers. Timestamps are Unix seconds and are
valid for 30 seconds. The API is US-only and needs a Robinhood Crypto account.

### Why does verifying a token address matter on Robinhood Chain?

A ticker identifies nothing. More than one contract answers to `USDG` on
mainnet ([example 02](examples/02-token-safety/) finds four), and only one uses
the real 6 decimals. The SDK's address verification and the MCP
server's `verify_token_address` tool check the address on chain instead of
trusting the symbol.

### How long do withdrawals from Robinhood Chain take?

About 7 days on the canonical bridge, which is the standard optimistic
challenge period. Partner routes exit faster for a fee. The
[`bridge`](packages/bridge/) package carries the challenge period as a required
field so a withdrawal UI cannot omit it.

### Do the examples or the autonomous agent move funds?

Examples 01 to 06 in [`examples/`](examples/) are read-only and never touch a key.
Later examples, such as the Morpho lending one, include write paths, so read
them before you run them.
The [`agent`](packages/agent/) loop runs in paper mode by default: it sends no
order until `AGENT_MODE=live` is set, `AGENT_LIVE_CONFIRM` is set explicitly and
a real broker and policy are wired in. A `KILL` file or `AGENT_KILL=1` halts it
on the next tick.

### What license is this under?

All Rights Reserved, as stated in [LICENSE](LICENSE). GitHub does not detect an
open-source license for the repository.

## Contributing

Issues and PRs welcome. Two rules: every code sample must run as written, and
no invented addresses, endpoints, or API shapes. If you cannot verify it, label
it `UNVERIFIED` and say how the reader can check.

Source files carry an authorship header. See [ATTRIBUTION.md](ATTRIBUTION.md).

## Disclaimer

Not affiliated with, endorsed by, or sponsored by Robinhood Markets, Inc. or any
of its subsidiaries. "Robinhood" is used nominatively to identify the platforms
this toolkit targets.

Nothing here is financial advice. Trading crypto carries risk of total loss.
Autonomous trading software can lose money faster than you can react to it. You
are responsible for anything your code does with your funds.

## License

All Rights Reserved © 2026 [nirholas](https://github.com/nirholas). See [LICENSE](LICENSE).

## Documentation

Full documentation site: **https://nirholas.github.io/robinhood-toolkit/**

- [Getting started](docs/getting-started.md) covers install and first run.
- [Examples](docs/examples.md) has copy-paste snippets.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/robinhood-toolkit&type=Date)](https://www.star-history.com/#nirholas/robinhood-toolkit&Date)

<!-- three.ws:growth -->
## Support the project

If robinhood-toolkit saves you time, **[star it on GitHub](https://github.com/nirholas/robinhood-toolkit)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=robinhood-toolkit%3A%20Build%20on%20Robinhood%20Chain%20and%20Robinhood%20Crypto%3A%20verified%20network%20constants%2C%20a%20chain%20SDK%2C%20a%20read-only&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Frobinhood-toolkit) · [Share on Bluesky](https://bsky.app/intent/compose?text=robinhood-toolkit%3A%20Build%20on%20Robinhood%20Chain%20and%20Robinhood%20Crypto%3A%20verified%20network%20constants%2C%20a%20chain%20SDK%2C%20a%20read-only%20https%3A%2F%2Fgithub.com%2Fnirholas%2Frobinhood-toolkit) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Frobinhood-toolkit) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Frobinhood-toolkit&t=robinhood-toolkit%3A%20Build%20on%20Robinhood%20Chain%20and%20Robinhood%20Crypto%3A%20verified%20network%20constants%2C%20a%20chain%20SDK%2C%20a%20read-only) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Frobinhood-toolkit&title=robinhood-toolkit%3A%20Build%20on%20Robinhood%20Chain%20and%20Robinhood%20Crypto%3A%20verified%20network%20constants%2C%20a%20chain%20SDK%2C%20a%20read-only)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/robinhood-toolkit` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/robinhood-toolkit/issues) or [start a discussion](https://github.com/nirholas/robinhood-toolkit/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/robinhood-toolkit)](https://github.com/nirholas/robinhood-toolkit/graphs/contributors)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
