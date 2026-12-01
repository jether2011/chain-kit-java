# Spec-driven implementation plan

**State:** Proposed. No module source code delivered by this documentation-only change.

## Phase 0 — Repository and architecture baseline
- Create Gradle multi-project build, version catalog, Java toolchain, license policy and CI.
- Add sample module scaffolds and architecture test rules.
- Establish project namespace and package naming decision.
- **Exit:** `./gradlew check` green without functional code.

## Phase 1 — Domain + read-only JSON-RPC
- Implement Address/EIP-55, Wei, ChainId, TxHash, RpcMethod and error hierarchy.
- Implement Java HttpClient adapter with strict JSON-RPC validation, TLS and timeouts.
- Expose `chain.network().chainId()`, `blocks().latest()`, `accounts().balanceOf()`.
- **Exit:** Anvil read demo and independent RPC fixtures.

## Phase 2 — Transaction serialization and signing
- Implement Keccak-256, typed transaction encoders, secp256k1 signer adapter.
- Introduce explicit `SigningContext`, EIP-1559 fee policy and gas estimate.
- Verify golden vectors and sender recovery.
- **Exit:** sign one known transaction matching independent reference.

## Phase 3 — Broadcast / nonce / confirmations
- Separate broadcast success from unknown outcome.
- Local nonce coordinator, explicit external coordination contract.
- Receipt monitor supports canonicality and timeout.
- **Exit:** funded Anvil transfer + ambiguous network failure tests.

## Phase 4 — ABI and ERC-20
- Solidity ABI v2 codec, view calls, contract write and revert decode.
- ERC-20 interface including allowance and decimals.
- **Exit:** deploy standard test token and run read/write integrations.

## Phase 5 — DX and distribution
- Optional Spring Boot starter with named chain configs.
- Examples, API reference, JMH baseline and cross-client suite.
- SBOM, release provenance, compatibility check and independent review.
- **Exit:** reproducible tagged candidate, publish only after release approval.

## Milestone dependencies
See [delivery-roadmap.mmd](../diagrams/delivery-roadmap.mmd).

## Work item template
For each feature record: requirement ID, boundary/module, public interface, sequence/state diagram, error cases, threat analysis, test fixtures, acceptance criteria, performance budget, docs update and release-note impact.

## Suggested issue backlog
| Epic | Examples |
|---|---|
| Foundation | Gradle build; API packages; CI matrix; ADR ratification |
| RPC | Quantity codec; transport; response validators; endpoint auth |
| Crypto | Keccak; EIP-55; secp256k1 adapter; test vectors |
| Transactions | Fee estimator; nonce coordinator; EIP-1559 encoder; reconciliation |
| Contracts | ABI arrays/tuples; ERC-20; revert decoding |
| Framework | Spring conditions; named clients; Micrometer |
| Quality | Anvil/Besu contract tests; threat model; release validation |

Keep features small enough for code review and avoid accepting broad crypto code without independent vectors.