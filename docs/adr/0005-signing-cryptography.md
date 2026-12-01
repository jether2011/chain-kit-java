# ADR-0005: Signing boundary and vetted cryptography

**Status:** Proposed · **Date:** 2026-11-30

## Context
Private keys and signature correctness are security-critical, and custody varies by deployment.

## Decision
Define `TransactionSigner` port and test/dev local signer backed by reviewed Bouncy Castle primitives. Production signer may use remote HSM/KMS integration behind the same port; do not require local secret storage. Implement EVM protocol-specific signing domain and serialization in `chainkit-evm`.

## Alternatives
Write elliptic curve arithmetic from scratch (rejected); depend on Web3j wallet; direct KMS SDK in core.

## Consequences
Strong isolation and testability, but responsibility for known-vector signing interoperability, signature malleability constraints and memory redaction.

## Validation
Known EIP-1559 vectors, sender recovery, mismatched chain rejection, key redaction tests and independent security review.