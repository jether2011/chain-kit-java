# ADR-0010: Evaluate Web3j, ethers-kt and headlong

**Status:** Proposed · **Date:** 2026-11-30

## Context
The SDK aims for better Java developer ergonomics without blindly reinventing tested primitives. Previous project requirements also raised Web3j, ethers-kt and headlong evaluation.

## Decision
Adopt an independent public API and **do not depend on Web3j at runtime in v0.1**. Evaluate Web3j as a reference implementation and comparator, headlong as a potential ABI codec component, and ethers-kt as a Kotlin ergonomics/reference candidate rather than a Java baseline dependency.

## Comparison
| Candidate | Strength | Cost / caveat | Planned usage |
|---|---|---|---|
| Web3j | End-to-end Java EVM interaction, broad established API | Transitive dependency and API influence | Interop tests and benchmarking |
| headlong | Focused Ethereum ABI support | Only addresses subset of SDK; API/license review necessary | Evaluate behind ABI adapter boundary |
| ethers-kt | Kotlin-first Ethereum ecosystem ergonomics | Interop and maintenance assessment required | API design comparison, optional future module |
| Native implementation | Own type system and boundaries | Highest correctness/security maintenance burden | Core EVM/RPC implementation |

No benchmark superiority or current version support is asserted until measured.

## Integration illustrations
```java
// Desired stable facade: independent of implementation choice
ContractCall<Balance> call = chain.contracts()
    .at(tokenAddress)
    .read("balanceOf(address)", Balance.class, owner);
// A potential HeadlongAbiAdapter can encode the call without leaking its types.
```

### Optional future adapter interfaces
```java
interface AbiCodec {
  byte[] encode(FunctionDescriptor function, List<AbiValue> arguments);
  List<AbiValue> decode(FunctionDescriptor function, byte[] encoded);
}
interface TransactionCodec {
  byte[] encode(UnsignedTransaction transaction);
  TransactionHash hash(SignedTransaction signed);
}
```
These are **illustrative**, not compiled API. A Web3j compatibility module may adapt its RPC/ABI value types at the edges, never inside `chainkit-api`.

## Validation
Document exact compatible versions and licenses at implementation time; run matching ABI vectors across headlong/Web3j/native; measure bundle size, throughput, allocations and error ergonomics with published harness.

## References
- https://github.com/hyperledger-web3j/web3j
- https://github.com/esaulpaugh/headlong
- Ethereum ABI: https://docs.soliditylang.org/en/latest/abi-spec.html
