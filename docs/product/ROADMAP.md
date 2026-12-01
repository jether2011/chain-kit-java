# Product roadmap (proposed)

| Release | Outcome | Exit evidence |
|---|---|---|
| v0.1-alpha.1 | Structured project, typed model, RPC read client | Anvil connection, block and balance demo |
| v0.1-alpha.2 | Signing and native EIP-1559 transactions | Golden vectors and Anvil transfer integration |
| v0.1-beta | ABI reads/writes and ERC-20 operations | Fixtures, contract integration tests |
| v0.1 | Spring starter, observability, docs, hardening | CI gates and release candidate validation |
| v0.2 | Event filters/streams, ERC-721/1155, typed contract wrappers | Reorg-resilient subscription tests |
| v0.3 | Multiple providers, EIP-712, hardware/HSM signer ports | Provider failover and signing conformance |
| Later | EIP-4337, account abstraction, CCIP, cross-chain, tracing | Independent ADRs and explicit scope |

Roadmap is directional, not a schedule commitment. New EIP/network support requires compatibility, threat and test reviews.