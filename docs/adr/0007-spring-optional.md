# ADR-0007: Optional Spring Boot starter

**Status:** Proposed · **Date:** 2026-11-30

## Context
Many users build Spring services, but the SDK must remain Java-first.

## Decision
Ship `chainkit-spring-boot-starter` separately. Expose conditional auto-configuration, validated named clients and Micrometer bridge, without imposing Spring on core.

## Alternatives
Spring-only SDK; no Spring support; Spring annotations in common module.

## Consequences
More integration maintenance but clean plain Java usage. Spring dependency compatibility must be tested per supported release.

## Validation
ApplicationContextRunner tests, Java-only dependency tree and documentation examples.