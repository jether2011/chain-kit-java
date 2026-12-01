# Gradle module architecture

## Proposed repository
```text
chain-kit-java/
├── chainkit-api/                 # public stable API + typed models/ports
├── chainkit-core/                # application orchestration
├── chainkit-rpc/                 # HTTP JSON-RPC transport
├── chainkit-crypto/              # crypto primitives and local signer
├── chainkit-abi/                 # ABI codec
├── chainkit-evm/                 # RLP, EIP-2718/1559 transactions
├── chainkit-contracts/           # generic contract and ERC-20 support
├── chainkit-events/              # future module
├── chainkit-spring-boot-starter/  # optional module
├── chainkit-testkit/
├── chainkit-examples/
└── docs/
```

## Compile-time graph — direction of dependency
```mermaid
flowchart TD
  API[chainkit-api]
  CORE[chainkit-core] --> API
  RPC[chainkit-rpc] --> API
  CRYPTO[chainkit-crypto] --> API
  ABI[chainkit-abi] --> API
  EVM[chainkit-evm] --> API
  EVM --> CRYPTO
  CONTRACTS[chainkit-contracts] --> API
  CONTRACTS --> ABI
  SPRING[chainkit-spring-boot-starter] --> CORE
  SPRING --> RPC
  SPRING --> CRYPTO
  SPRING --> CONTRACTS
  CORE --> ABI
  CORE --> EVM
  TEST[chainkit-testkit] --> API
```
**Runtime composition** wires `core` to `rpc` and `crypto` via ports, not reverse compile-time coupling.

## Responsibilities and anti-responsibilities
| Module | Owns | Must not own |
|---|---|---|
| api | Immutable values, public interfaces, error contracts | HTTP/Jackson/Spring |
| core | Use cases, policies, orchestration | Transport-specific exceptions |
| rpc | Serialization, HTTP, response validation, RPC errors | Signature keys |
| crypto | secp256k1 signer implementation, keccak utilities | Nonce/fee selection |
| abi | ABI types and codecs | HTTP calls |
| evm | Transaction encoding, typed envelopes and sighash | Endpoint selection |
| contracts | ABI-derived contract wrappers and ERC-20 | Global nonce state |
| spring starter | Conditional wiring and configuration | Business policies |
| testkit | Fixtures, fake ports, Anvil helpers | Production runtime dependencies |

## Build gates
- Architectural test: no imports from core/api to adapter packages.
- No cyclic dependency graph.
- Public API compatibility checks on tagged releases.
- Test fixtures stay in testkit; no hidden core singletons.
- A release BOM aligns all modules to one version.

## Build tooling
Gradle Kotlin DSL, version catalog, dependency locking, reproducible jars, CI JDK 21, Maven Central metadata/signatures. Build source code and artifacts are separate deliverables from this documentation.