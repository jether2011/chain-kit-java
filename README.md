# Chain Kit Java
**A developer-first, modular Java SDK for EVM-compatible blockchain networks.**

> Status: architecture proposal, no production implementation yet. Java 21 baseline. Independent EVM-first SDK. Existing repository MIT license remains authoritative.

## Vision
Make Ethereum-compatible networks approachable from Java through a small, safe, typed and fluent API. Protocol complexity stays behind clean ports, while explicit signing and predictable transaction lifecycles protect developers from unsafe defaults.

## Start here
1. [Documentation index](docs/README.md)
2. [Product requirements](docs/product/PRD.md)
3. [Architecture overview](docs/architecture/OVERVIEW.md)
4. [C4 diagrams](docs/architecture/C4.md)
5. [Implementation plan](docs/delivery/IMPLEMENTATION-PLAN.md)
6. [Architecture decisions](docs/adr/README.md)
7. [Archify diagram source](docs/archify/README.md)

## Proposed API (illustrative only)
```java
try (ChainKit chain = ChainKit.builder()
    .network(Network.sepolia())
    .rpcUrl(URI.create(System.getenv("RPC_URL")))
    .build()) {
    Wei balance = chain.accounts().balanceOf(Address.parse("0x..."));
    System.out.println(balance);
}
```
The sample is design intent, **not compile-verified code**.

### Non-goals for v0.1
Non-EVM networks, in-house cryptographic primitives, account abstraction, cross-chain bridging, automated trading, hosted custody, a blockchain node or indexer, and an always-on database.

## Development principles
- Secure defaults, explicit side effects, non-custodial architecture.
- Typed values (Address, Wei, ChainId, TxHash), no floating-point amounts.
- Core uses dependency inversion; network, crypto and framework are adapters.
- Async first with sync convenience; no blocking on event-loop threads.
- Spring Boot is optional; Kotlin-compatible without Kotlin runtime.
- Public APIs evolve with SemVer and compatibility tests.

See [the delivery milestones](docs/delivery/IMPLEMENTATION-PLAN.md).