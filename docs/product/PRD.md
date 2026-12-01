# Product requirements document — v0.1

**Status:** Proposed · **Product:** Chain Kit Java · **Audience:** Java/Kotlin backend teams.

## Problem and opportunity
Low-level JSON-RPC details, ABI manipulation, wallet handling, transaction assembly and provider-specific errors make common EVM interactions verbose. Existing libraries solve many of these problems, but Chain Kit aims for a more coherent and strongly typed developer journey, not a claim of protocol superiority.

## Primary users
1. Java backend engineers integrating read-only blockchain information.
2. Spring Boot teams submitting audited contract transactions and monitoring receipts.
3. Developers building ERC-20 services with explicit, secure signing.
4. Java/Kotlin integrators operating permissioned EVM/Besu networks.

## Outcomes (measured, not assumed)
- New users can connect to a local EVM and retrieve chain ID, block and balance in <= 15 minutes using the guide.
- A transfer can be built without raw hex/RLP/JSON-RPC manipulation.
- Every public money field uses exact integral units or exact decimal conversion.
- Failed send operations distinguish rejection, possible broadcast and confirmed inclusion.
- Reference examples compile and work against supported test nodes.

## Functional requirements
| ID | Requirement | v0.1 acceptance criteria |
|---|---|---|
| FR-01 | Chain configuration | Explicit chain ID, endpoint, timeouts, optional authentication; mismatch fails closed |
| FR-02 | Read RPC | Chain ID, block height, native balance, transaction and receipt retrieval |
| FR-03 | Wallet and signer port | Local signer adapter; signing requires explicit signer selection |
| FR-04 | Typed values | Checksum/normalization rules, address validation, Wei, chain ID, hash |
| FR-05 | Build native transaction | EIP-1559 fields, gas estimation hooks and immutable request |
| FR-06 | Broadcast transaction | Raw signed transaction and typed outcome with hash |
| FR-07 | Confirm transactions | Timeout, configurable block confirmations, reorg awareness |
| FR-08 | ABI calls | Encode/decode static/dynamic ABI and typed view calls |
| FR-09 | ERC-20 | name, symbol, decimals, totalSupply, balanceOf, transfer, approve, allowance |
| FR-10 | Optional Spring module | Auto-configuration, qualified clients, observability, zero magic key management |
| FR-11 | Resilience | Safe idempotent read retries; transparent send retry policy |
| FR-12 | Docs and tests | Working Anvil examples, protocol fixtures, CI checks |

## Non-functional requirements
**Security:** no secrets logged, signer boundary, SSRF-safe endpoint policy guidance, chain-id verification, explicit approvals, dependency scanning and an external security review before any production readiness claim.

**Performance:** connection pooling, bounded queues, strict timeout budgets, async interface, benchmark against Java HttpClient and Web3j for equivalent reads. No unverified latency promises.

**Compatibility:** Java 21; EVM execution RPC; Sepolia and Anvil mandatory test networks, Base/Polygon/Besu compatibility via test matrix.

**Reliability:** deterministic error taxonomy, configurable backoff, cancellation and propagation, no automatic unsafe replacement.

## Out of scope (v0.1)
Hardware wallets/HSM plugins, browser wallets, ERC-721/1155, EIP-4337, EIP-712, logs streaming, cross-chain protocols, custody, hosted backends, non-EVM chains and private indexer.

## MVP demo
Given an Anvil instance and a funded ephemeral account: verify network, obtain balance, simulate a transfer, sign, send, wait for finality policy, and read the resulting receipt. Assert all value/fee calculations in exact integers.

## Success metrics / quality gates
- 100% correctness for golden ABI/transaction protocol vectors in scope.
- No high/critical known security finding at release.
- Integration suite on Anvil and independent client (Besu or Geth).
- Documentation sample compilation in CI.
- Publicly reproducible performance methodology.

## Risks
Transaction lifecycle complexity; network-specific RPC deviations; signer security; incorrect numeric units; expanding scope before base RPC correctness. Mitigations appear in design and ADRs.

## Open decisions
Name/Maven group, exact ERC-20 API ergonomics, release policy, signer implementations, supported chain configurations and whether an eventual Web3j-compatible adapter is worthwhile.