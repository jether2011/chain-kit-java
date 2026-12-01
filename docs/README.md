# Documentation map

| Area | Document | Purpose |
|---|---|---|
| Product | [PRD](product/PRD.md) | Personas, goals, acceptance criteria and scope |
| Product | [Roadmap](product/ROADMAP.md) | Release progression |
| Architecture | [Overview](architecture/OVERVIEW.md) | Quality attributes and design constraints |
| Architecture | [C4 model](architecture/C4.md) | System context, containers/modules and component views |
| Architecture | [Modules](architecture/MODULES.md) | Dependency rules and module responsibilities |
| Architecture | [Domain model](architecture/DOMAIN-MODEL.md) | Types, contracts, invariants and errors |
| Architecture | [API design](architecture/API-DESIGN.md) | Fluent/async public interfaces and example usage |
| Architecture | [Security](architecture/SECURITY.md) | Threats, controls, key material handling |
| Architecture | [Operations](architecture/OPERATIONS.md) | Resilience, observability and runbook expectations |
| Design | [RPC protocol](design/RPC.md) | Transport, parsing, idempotency and retry |
| Design | [Signing and transactions](design/TRANSACTIONS.md) | EIP-1559, nonce, gas, lifecycle |
| Design | [ABI and contracts](design/CONTRACTS.md) | Codec, contract adapters and ERC-20 |
| Design | [Spring starter](design/SPRING-STARTER.md) | Optional integration |
| Design | [Test strategy](design/TEST-STRATEGY.md) | Interoperability and security assurance |
| Decisions | [ADR index](adr/README.md) | Proposed architectural decisions |
| Diagrams | [Mermaid index](diagrams/README.md) | Editable diagram sources |
| Diagrams | [Archify](archify/README.md) | Archify-ready structured source |
| Delivery | [Implementation plan](delivery/IMPLEMENTATION-PLAN.md) | Epics and build order |
| Delivery | [Definition of done](delivery/DEFINITION-OF-DONE.md) | Release gates |

## Documentation governance
**All decisions are proposed**, not accepted, until reviewed. ADR statuses document this explicitly. Source of truth is Markdown tracked in Git; diagram source is Mermaid or Archify JSON. Keep diagrams and prose in one PR with related implementation changes. Document assumptions before claiming an implementation exists.

## External standards
- [Ethereum Execution APIs](https://github.com/ethereum/execution-apis)
- [EIP-1559](https://eips.ethereum.org/EIPS/eip-1559)
- [EIP-2718](https://eips.ethereum.org/EIPS/eip-2718)
- [EIP-2930](https://eips.ethereum.org/EIPS/eip-2930)
- [EIP-712](https://eips.ethereum.org/EIPS/eip-712) (future)
- [EIP-4337](https://eips.ethereum.org/EIPS/eip-4337) (future)
- [Web3j](https://docs.web3j.io/) as compatibility benchmark, not a mandatory runtime dependency.