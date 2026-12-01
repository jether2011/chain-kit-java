# ADR-0004: Java HttpClient as primary JSON-RPC adapter

**Status:** Proposed · **Date:** 2026-11-30

## Context
An SDK should avoid mandatory heavyweight network stacks and own response/error validation.

## Decision
Use Java 21 HttpClient with Jackson inside `chainkit-rpc`, strict JSON-RPC 2.0 typing, bounded parsing and configurable timeout/backoff. Public interfaces remain transport-neutral.

## Alternatives
OkHttp; Apache HttpComponents; Web3j RPC implementation.

## Consequences
Minimal core footprint and JDK-native transport; must build authentication, batch behavior, robust timeouts and error semantics explicitly.

## Validation
Mock RPC contract tests, TLS tests, provider interoperability and load tests.