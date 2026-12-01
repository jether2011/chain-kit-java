# Security architecture / threat model

**State:** threat model proposal. This is not a security certification.

## Trust boundaries
```mermaid
flowchart LR
  User[Business Application] --> SDK[ChainKit Client]
  SDK --> RPC[Untrusted RPC endpoint]
  RPC --> Chain[(EVM Network)]
  SDK --> Signer[Signer port]
  Signer --> KeyVault[(Key material / HSM)]
  SDK -. telemetry redacted .-> Obs[(Telemetry)]
```

## STRIDE threat register
| Threat | Scenario | Required control |
|---|---|---|
| Spoofing | Malicious RPC redirects to wrong network | Verify `eth_chainId` at construction and before unsafe operations as policy |
| Tampering | RPC supplies malicious gas/nonce/ABI values | Validate quantities, limits, chain ID; simulation and fee caps |
| Repudiation | Lost transfer correlation | Tx hash and sanitized audit context, no secrets |
| Information disclosure | Key/log header leakage | Redact keys/seed/auth; never `toString()` sensitive material |
| Denial of service | Unbounded responses / retries | HTTP payload cap, concurrency limiter, timeouts, backoff |
| Elevation of privilege | Broad HSM signer policy | Signer-specific policy/allowlists and explicit user approvals |

## Key handling
- SDK must not auto-create persistent wallets or store plaintext credentials.
- Use a narrow `TransactionSigner` interface. Local key adapter for test/dev; production uses injected signer/HSM adapter with policy.
- Never write mnemonic, seed, key, signed payload if sensitive, or credential URL into diagnostics.
- Zeroization of immutable JVM objects cannot be guaranteed; prefer remote signing for high-value operations.
- Validate signature chain domain and EIP-1559 signing payload; independent vectors required.

## RPC endpoint security
- API credentials only through narrowly scoped request headers. Redact in structured logging.
- Validate URI scheme and prohibit insecure HTTP outside explicitly enabled local/test mode.
- Server-side applications using untrusted user input must whitelist destinations and DNS resolution to mitigate SSRF.
- Bound redirects, response sizes, JSON nesting and batch sizes.

## Transaction safety
- Display or programmatically enforce amount, destination, chain, and max fee before sign.
- Local `eth_call` simulation is advisory only and may differ from inclusion behavior.
- `eth_sendRawTransaction` timeout is ambiguous: query by hash and reconcile before submitting replacement.
- No automatic transaction replacement or cross-chain replay; nonce leases require durable coordination if multiple instances share a signing account.
- Never equate N blocks with guaranteed finality; allow explicit chain-specific finality policies.

## Supply chain and release
Dependabot/Renovate equivalent, SBOM, dependency/license scanning, signed release provenance, CodeQL/SpotBugs, no long-lived publishing secrets, dependency verification and independent crypto/security review. No production-readiness badge until review passes.

## Secure development checklist
Write threat-informed negative tests: malformed ABI and RPC quantities, chain mismatch, replay, duplicate submission, deep reorg, signer denial, fee manipulation, secret redaction, response bombs, TLS failure and provider timeout.