<!--
  robinhood-toolkit · notes for AI coding agents
  Author: nirholas · https://github.com/nirholas/robinhood-toolkit
  License: All Rights Reserved (c) 2026 nirholas
-->

# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

robinhood-toolkit is a monorepo for building on Robinhood Chain (an Arbitrum Orbit L2, chain ID 4663, testnet 46630) and the Robinhood Crypto Trading API. It holds a viem chain SDK, a read-only chain MCP server, an Ed25519-signed Crypto API client with a policy-guarded MCP server, runnable examples and 64 build prompts.

- Documentation site: https://nirholas.github.io/robinhood-toolkit/ (GitHub Pages, served from `docs/`)
- Source: https://github.com/nirholas/robinhood-toolkit
- License: All Rights Reserved (see `LICENSE`)
- Node.js: `^22.20.0 || >=24.5.0`

## Repository layout

- `packages/`: eleven workspace packages. `robinhood-chain` (chain SDK), `robinhood-chain-mcp` (read-only MCP server, 8 tools), `rh-crypto` (Ed25519-signed Crypto API client), `rh-crypto-mcp` (Crypto API MCP server with a policy guard), `rh-mcp` (client-side tooling and policy for a Robinhood Trading MCP connection), `risk`, `bridge`, `network`, `wallet`, `agent` (paper-mode strategy loop), `toolkit-token` (Foundry ERC-20).
- `examples/`: nine example directories that read the live chain. Examples 01 to 06 never touch a key.
- `prompts/`: 64 build prompts in nine tracks (`00-foundations` to `80-safety`).
- `docs/`: the GitHub Pages site (`index.html`, `sitemap.xml`, `llms.txt`, `og.png`) and Markdown guides.
- `site/`: the Vite documentation and tutorial site, deployable to several hosts.
- `rh-first-deploy/` (Foundry), `rh-hardhat/` (Hardhat 3), `rh-charts/`, `dex/`, `registry/`, `apps/connect/`, `clients/`, `config/agent-policy.json`, `deploy/`, `reports/`, `scripts/`, `plugins/robinhood-toolkit/` (Claude Code plugin skills).

## Setup

```bash
npm install
```

## Commands

| Task | Command |
|---|---|
| All checks | `npm test` (runs `npm run check:headers && npm run test:packages`) |
| Attribution headers | `npm run check:headers` |
| Workspace tests | `npm run test:packages` |
| One package | `cd packages/<name> && npm test` |
| Docs site contrast check | `cd site && npm test` |
| Hardhat project | `cd rh-hardhat && npm test` |

Run the commands above before you consider a change finished. If a command fails on code you did not touch, say so in your report instead of silently skipping it.

## Rules specific to this repository

- **Every source file carries the authorship header.** `npm run check:headers` fails otherwise.
- **Every code sample must run as written, and no invented addresses, endpoints or API shapes.** If you cannot verify a fact, label it `UNVERIFIED` and say how to check it. See `CONTRIBUTING.md`.
- **Read-only by default.** `robinhood-chain-mcp` has no signing code path and a test asserts it. Do not add a key, seed or send-amount parameter to it.
- **Writes are gated.** `rh-crypto-mcp` places orders only through `PolicyGuard` and a literal `confirmed: true`. The `agent` loop defaults to paper mode and needs `AGENT_MODE=live` plus `AGENT_LIVE_CONFIRM`. Never weaken either gate.
- **Never read decimals from a guess or trust a ticker.** USDG uses 6 decimals, and more than one contract answers to `USDG`. Resolve tokens by address.
- **No secrets in the tree.** `.env` files are gitignored. Robinhood Crypto credentials are `RH_API_KEY` and `RH_PRIVATE_KEY`, read from the environment only.

## Conventions

- This is an npm workspaces monorepo (`workspaces` in `package.json`); run scripts from the root unless a package README says otherwise.
- Read `CONTRIBUTING.md` before opening a pull request.
- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind. Finish what you start or leave it out.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/robinhood-toolkit/issues
- Questions and ideas: https://github.com/nirholas/robinhood-toolkit/discussions
- Security issues: follow `SECURITY.md`, never a public issue.
