<!-- built by nirholas x.com/nichxbt -->
<!--
  robinhood-toolkit · security policy
  Author: nirholas · https://github.com/nirholas/robinhood-toolkit
  License: All Rights Reserved (c) 2026 nirholas
-->

# Security policy

## Reporting a vulnerability

Open a [security advisory](https://github.com/nirholas/robinhood-toolkit/security/advisories/new)
rather than a public issue. This matters more than usual here: code in this
repository handles private keys, signs transactions, and places orders, so a
public issue is a working exploit disclosure against anyone already running it.

Expect a first response within 72 hours.

## Scope

In scope:

- Anything in `packages/` that touches keys, signing, or order placement
- Guardrail or policy logic that could be made to fail open
- Documented code samples that would leak a key or send funds somewhere
  unintended if copied as written
- Address-resolution logic that could be induced to accept a non-canonical token

Out of scope:

- Vulnerabilities in Robinhood's own products, APIs, or chain. Report those to
  Robinhood.
- Third-party protocols the tutorials interact with (Uniswap, Morpho, Chainlink).
  Report to those projects.
- The centralized sequencer and permissioned fraud proofs on Robinhood Chain.
  That is a documented and deliberate trust assumption of the chain itself, not
  a defect in this toolkit. See the README.

## Design boundaries this project holds

These are architectural commitments, not aspirations. A change that breaks one
is a security regression regardless of what it enables.

**MCP servers in this repo are read-only.** No signing code path exists in them.
An agent connected to one cannot move funds, because there is nothing to call.

**The site playground never accepts a private key.** Interactive snippets are
restricted to read-only RPC methods, enforced by a build-time guard that fails
the build if a runnable block contains write-shaped tokens. Anything that would
send a transaction is copy-to-clipboard for the reader's own terminal.

**Policy engines fail closed.** Any error during evaluation denies the action.
There is no bypass flag.

**Local signers refuse mainnet.** The example signer structurally cannot sign
for chain 4663 with a plaintext key. Real value requires a KMS or hardware
signer.

## If you are running this code with real funds

Nothing here has been audited. It is teaching material that happens to work.
Read [prompts/80-safety](prompts/80-safety/) before anything of yours places an
order unattended, cap what a hot wallet can hold, and assume your strategy has a
bug you have not found yet.
<!-- built by nirholas x.com/nichxbt -->

<!-- pq-crypto:start -->
## Cryptography and post-quantum readiness

Reviewed 2026-12-10 against NIST FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA), NIST IR 8547 and NSA CNSA 2.0.

| Area | What this repository uses | Quantum status |
|---|---|---|
| Transport (Node.js) | TLS comes from the OpenSSL bundled with Node. `engines.node` is `^22.20.0 \|\| >=24.5.0`. | Node 22.20+ and 24.5+ bundle OpenSSL 3.5, which offers the hybrid X25519MLKEM768 key exchange (X25519 plus ML-KEM-768, FIPS 203) by default. Node 18 and 20 are end of life and bundle OpenSSL 3.0, which cannot negotiate it. |
| EVM keys | The Robinhood Chain MCP server is read-only and imports no signing primitive. The swap and lending examples take a `privateKey` argument from the caller (`viem` `privateKeyToAccount`) and read no key file. The fork rehearsal uses the public Anvil development key. No key is committed. | secp256k1 ECDSA is quantum-vulnerable, on the same IR 8547 dates as ECDSA. Only an Ethereum protocol change (for example account abstraction with a post-quantum verifier) can move account keys. Nothing to migrate here. |
| Application signatures | Requests to the Robinhood Crypto Trading API are signed with Ed25519 (`packages/rh-crypto/sign.mjs`, `node:crypto`): a detached signature over the API key, timestamp, path, method and body. `packages/rh-crypto/keygen.mjs` draws the keypair from a CSPRNG and prints it to the terminal only. `Math.random` appears only as retry jitter. | Ed25519 is quantum-vulnerable, but Robinhood defines the scheme and is the only verifier, so this repository cannot add an ML-DSA co-signature or migrate it. Revisit if the API publishes a post-quantum option. |

Dates that apply: NIST IR 8547 (final, October 2026) deprecates quantum-vulnerable signatures and key establishment (RSA, ECDSA, EdDSA, ECDH) after 2030 and disallows them after 2035, and disallows 112-bit symmetric ciphers in 2030. CNSA 2.0 requires quantum-resistant algorithms in new US National Security System acquisitions from 2027-01-01. AES-256 and SHA-256 or stronger keep their security margin against quantum search.

Report a weakness in this section the same way as any other vulnerability. To re-run the scan: `node scripts/pq-scan.mjs <path-to-this-repo>` from [nirholas/three.ws](https://github.com/nirholas/three.ws).
<!-- pq-crypto:end -->
