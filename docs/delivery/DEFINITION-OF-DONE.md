# Definition of done / release gates

## Every PR
- Explicit requirement + affected modules.
- Updated Mermaid and architecture docs when behavior changes.
- No new dependency cycle or core-to-adapter import.
- Java 21 compile + unit tests + static checks.
- Negative/error cases; public API examples updated.
- Security review of RPC, signer, money and address handling.

## Protocol-sensitive PR
- Official EIP/execution API reference.
- Golden vectors from independent implementation.
- Fuzz/property tests for decoder and malformed input.
- Anvil integration and independent client interoperability.

## Public release
- Signed reproducible artifacts, BOM, sources/javadoc and Maven Central metadata.
- SBOM, dependency audit and license inventory.
- Changelog, SemVer policy, migration guidance.
- Security contact, vulnerability reporting policy.
- No high/critical known issue; documented independent review for signing path.
- Do not claim audited/production-ready without completed review evidence.

## Documentation quality
Mermaid source renders, internal links pass, architecture matches actual code, ADR statuses reflect actual decisions, unimplemented features marked proposed.