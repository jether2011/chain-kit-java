# ADR-0003: Java 21 baseline and Gradle Kotlin DSL

**Status:** Proposed · **Date:** 2026-11-30

## Context
Modern Java features, virtual threads, consistent builds and Kotlin DSL are valuable.

## Decision
Target Java 21 bytecode, Gradle Kotlin DSL, version catalog, BOM publication, reproducible build metadata.

## Alternatives
Java 17 baseline (wider support); Maven (more familiar to some teams).

## Consequences
Modern API design and toolchain, at cost of excluding older JVMs. Kotlin consumers do not require Kotlin runtime in core.

## Validation
CI on Java 21 and a supported newer JDK; compile usage from pure Java and Kotlin.