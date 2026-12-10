<!-- built by nirholas x.com/nichxbt -->
<!--
  robinhood-toolkit · Getting started guide
  Author: nirholas · https://github.com/nirholas/robinhood-toolkit
  License: All Rights Reserved (c) 2026 nirholas
-->
# Getting started with robinhood-toolkit

robinhood-toolkit is a monorepo for building on Robinhood Chain and the Robinhood Crypto Trading API: a viem chain SDK, a read-only MCP server, a signed Crypto API client, runnable examples and 64 build prompts.

## Install

Requires Node.js `^22.20.0 || >=24.5.0`.

```bash
git clone https://github.com/nirholas/robinhood-toolkit.git
cd robinhood-toolkit
npm install
```

## Run the first example

It reads Robinhood Chain mainnet and needs no wallet, key or funds:

```bash
cd examples/01-hello-chain && node index.mjs
```

## Run the checks

```bash
npm test
```

`npm test` runs `npm run check:headers && npm run test:packages`.

## Next steps

- [Examples](./examples.md) shows runnable snippets.
- The [README](https://github.com/nirholas/robinhood-toolkit#readme) is the complete reference.
- Found a problem? [Open an issue](https://github.com/nirholas/robinhood-toolkit/issues).
