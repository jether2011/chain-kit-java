# Architecture overview

## Purpose and scope
Chain Kit is an embedded **client SDK**, not a service. It offers domain-oriented Java APIs to read EVM state, interact with contracts and explicitly sign and submit transactions. Business applications retain custody choices and policy.

## Architectural style
Hexagonal / ports-and-adapters, aligned to module boundaries. Domain and application services depend only on contracts, typed values and interfaces. Frameworks, JSON-RPC transports and concrete signing implementations depend inward. Spring Boot is a consumer adapter.

## Key quality attributes
| Quality | Design response | Verification |
|---|---|---|
| Usability | Fluent DSL; single obvious path per task | Runnable examples, usability tests |
| Security | Signer interface, redaction, chain check, limits | Threat tests and audit |
| Correctness | BigInteger/BigDecimal boundary, EIP vectors | Property and golden-vector tests |
| Reliability | Send-outcome ambiguity, nonce ownership, confirmations | Failure injection on Anvil |
| Performance | HttpClient reuse, async transport, bounded concurrency | Reproducible benchmarks |
| Extensibility | Provider + signer ports; capability negotiation | Adapter contract tests |
| Maintainability | Gradle module isolation and ArchUnit rules | CI module dependency checks |

## Reference topology
```mermaid
flowchart LR
  APP[Java or Kotlin Application] --> API[chainkit-api]
  API --> CORE[chainkit-core]
  CORE --> PORTS[RPC and Signer Ports]
  PORTS --> RPC[chainkit-rpc: HTTP JSON-RPC]
  PORTS --> SIGN[chainkit-crypto: Signer Adapters]
  RPC --> NODE[(EVM RPC Node)]
  SIGN --> KEY[(External Keys / Local Key Material)]
  CORE --> ABI[chainkit-abi]
  CORE --> EVM[chainkit-evm]
  CONTRACTS[chainkit-contracts] --> API
  CONTRACTS --> ABI
  SPRING[chainkit-spring-boot-starter] --> API
```
The arrows are **conceptual call relationships**, not Gradle dependency edges. See [MODULES](MODULES.md) for the allowed compile-time graph.

## Constraints and assumptions
- Java 21 LTS as initial language baseline.
- RPC providers are potentially unreliable and untrusted; the caller controls endpoints.
- EVM compatibility is not proof of identical behavior across chains.
- No silent address/network conversion or unit truncation.
- The library must never store production private keys by default.
- Independent SDK: no Web3j runtime dependency for first-party implementation.

## Cross-cutting boundaries
Public-facing `ChainKit` facade creates isolated client contexts. A client owns a closeable transport and configuration; shared transport must define ownership. Signer is supplied independently and may have policy/HSM or remote implementations. Core domain never knows HTTP or Spring.

## Architecture constraints
- Only JSON-RPC `eth_*` methods necessary for documented use cases are supported initially.
- All chain-specific features use explicit capability/configuration; no blind inference.
- Library does not assume RPC broadcast means transaction inclusion.
- ABI and signing must be tested against independent known vectors.

## Future evolution
Network/provider adapters, WebSocket log streams, HSM signers, EIP-712, 4337 and Chainlink modules can be built as extensions without destabilizing core types. Each extension requires an ADR.