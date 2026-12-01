# ADR-0006: Explicit nonce ownership and confirmation semantics

**Status:** Proposed · **Date:** 2026-11-30

## Context
Duplicate nonces, ambiguous RPC broadcasts, reorgs and pending receipts can cause user fund loss or double intent execution.

## Decision
Use explicit per-account nonce manager and transaction outcome state machine. Client-local concurrency only; multi-process account sharing needs external coordinator. Confirmation criteria configurable; no automatic assumptions of economic finality.

## Alternatives
Always query pending nonce independently per request; implicit synchronous send-and-forget; unconditional retry/bump.

## Consequences
More explicit API and state; safer behavior under partial failure. Requires robust state reconciliation and documentation.

## Validation
Concurrent transfer tests, RPC response loss, receipt reorg and duplicate-send fault injection.