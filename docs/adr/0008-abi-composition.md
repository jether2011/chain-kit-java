# ADR-0008: Independent ABI module with vetted interoperability

**Status:** Proposed · **Date:** 2026-11-30

## Context
ABI offsets, dynamic values and Solidity types are common sources of subtle bugs.

## Decision
Expose independent ABI typed interface in `chainkit-abi` and implement an internal codec validated against independent test vectors. Consider headlong as a separately evaluated adapter or implementation detail only if its interface and lifecycle meet requirements. Never leak third-party types in public API.

## Alternatives
Direct Web3j ABI; headlong library backend; custom codec.

## Consequences
Independent stable API; codec implementation or dependency selection requires correctness verification and license diligence.

## Validation
Solidity ABI v2 fixture matrix, nested array fuzzing and cross-library vectors.