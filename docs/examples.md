<!-- built by nirholas x.com/nichxbt -->
<!--
  robinhood-toolkit · Runnable examples
  Author: nirholas · https://github.com/nirholas/robinhood-toolkit
  License: All Rights Reserved (c) 2026 nirholas
-->
# robinhood-toolkit examples

Copy-paste snippets for robinhood-toolkit. The programs under [`examples/`](https://github.com/nirholas/robinhood-toolkit/tree/main/examples) are read-only runnable packages.

## Clone and install

```sh
git clone https://github.com/nirholas/robinhood-toolkit
cd robinhood-toolkit
npm install
```

## Confirm the chain ID with Foundry

```sh
cast chain-id --rpc-url https://rpc.mainnet.chain.robinhood.com
# 4663
```

## Confirm the chain ID with curl

```sh
curl -s https://rpc.mainnet.chain.robinhood.com \
  -H 'content-type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"eth_chainId","params":[]}'
# {"jsonrpc":"2.0","id":1,"result":"0x1237"}
```

## Connect the read-only chain MCP server to Claude Code

```sh
claude mcp add robinhood-chain -- npx -y robinhood-chain-mcp
```


Every snippet above is taken from the [repository documentation](https://github.com/nirholas/robinhood-toolkit#readme).
