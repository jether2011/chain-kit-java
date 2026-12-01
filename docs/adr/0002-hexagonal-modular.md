# ADR-0002: Hexagonal, modular Java architecture

**Status:** Proposed · **Date:** 2026-11-30

## Context
Signers, RPC providers and frameworks must vary without coupling the core.

## Decision
Gradle modules with `chainkit-api` types/ports, inward-facing core orchestration, and outward-facing transport/crypto adapters. No Spring types in public API.

## Alternatives
Monolithic jar; plugin-heavy runtime architecture; independent microservices.

## Consequences
Small module overhead; compile-time discipline; testability with fake ports; runtime dependency composition is explicit. SDK is embedded and **not** a set of microservices.

## Validation
Architecture tests for forbidden imports and cycles; test suite using fake ports.