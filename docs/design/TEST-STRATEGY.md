# Test and validation strategy

## Testing pyramid
| Layer | Tools / scope | Release gate |
|---|---|---|
| Unit | JUnit 5, AssertJ, property testing | Typed values, arithmetic, codecs |
| Golden fixtures | EIP test vectors, independent implementations | RLP, signing hash, ABI, keccak |
| RPC contract | MockWebServer or HTTP test server | Envelope validation, status/error cases |
| Integration | Testcontainers + Anvil | Account read, transfer, receipt, ERC-20 |
| Cross-client | Besu/Geth test configuration | Protocol compatibility and reorg behavior |
| Chaos | Fault injection proxy | Unknown-submission, timeout and reorg |
| Security | SAST, dependency scan, redaction tests, fuzzing | No high/critical unaddressed |
| Performance | JMH + test harness | Publish baseline and comparison methodology |

## Scenarios
- All public examples compile and run on Java 21.
- Chain mismatch is rejected before signing.
- Send timeout yields ambiguous outcome and reconciliation via hash.
- Multiple concurrent transfers use coherent nonce allocation under one process.
- Two independent processes sharing account are documented unsafe absent external nonce coordinator.
- Binary calldata, dynamic ABI nested arrays and malicious offsets are roundtrip + negative-tested.
- No secrets leak to logs/traces/exceptions.
- Reorg observation changes confirmation state correctly.

## CI plan
Gradle build, spotless/checkstyle, ArchUnit, dependency/license scans, SAST, unit and integration tests, API compatibility diff, SBOM, generated docs links and Mermaid lint. Release gated by manually approved signature/provenance and reproducibility checks.

## Definition of security readiness
Passing automated tests is necessary but insufficient for production signing. Document signer threat model and obtain independent review before a production readiness claim.