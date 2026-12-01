# ADR-0009: Preserve existing repository MIT license

**Status:** Proposed · **Date:** 2026-11-30

## Context
Early architectural proposal suggested Apache-2.0, but repository already contains a 2026 MIT license.

## Decision
**Keep the existing MIT LICENSE unchanged.** A later license change requires explicit maintainer decision, contributor/licensing review and separate commit.

## Alternatives
Change to Apache-2.0 now, or dual-license.

## Consequences
Avoid silently changing repository rights; dependency compatibility and patent considerations should be reviewed before public releases.

## Validation
Automated license headers and third-party dependency license inventory.