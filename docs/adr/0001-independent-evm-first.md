# ADR-0001: Independent SDK, EVM-first

**Status:** Proposed · **Date:** 2026-11-30

## Context
Goal is simpler Java blockchain development than direct Web3j APIs. General multi-chain design would increase abstraction leakage and protocol implementation burden.

## Decision
Build an independent EVM-first SDK with an ergonomic facade, no runtime Web3j dependency. Expose stable typed domain interfaces; allow optional compatibility adapters later.

## Alternatives
1. Web3j facade: fastest delivery but limits independence.
2. Immediate multi-chain SDK: broad market but insufficiently cohesive v0.1.
3. Independent EVM-first (selected).

## Consequences
+ Ownership of API and protocol internals.
+ Rich abstraction and no transitive Web3j requirement.
− Significant burden for cryptographic and ABI correctness.
− Security review and compatibility suite required.

## Validation
End-to-end Anvil transfer; independent EIP vectors; integration against Besu/Geth; public API user test.