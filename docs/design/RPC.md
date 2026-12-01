# JSON-RPC transport detailed design

## Scope
Minimum `eth_chainId`, `eth_blockNumber`, `eth_getBalance`, `eth_getBlockByNumber`, `eth_getTransactionByHash`, `eth_getTransactionReceipt`, `eth_estimateGas`, `eth_feeHistory`, `eth_getTransactionCount`, `eth_call`, `eth_sendRawTransaction`. Follow the Ethereum [Execution APIs](https://github.com/ethereum/execution-apis).

## Pipeline
```mermaid
sequenceDiagram
  participant A as Application
  participant C as ChainKit RPC API
  participant V as Request Validator
  participant H as Java HttpClient
  participant N as RPC Node
  A->>C: blockNumberAsync()
  C->>V: validate method and params
  V->>H: serialize JSON-RPC 2.0, unique id
  H->>N: POST / JSON
  N-->>H: result or error
  H-->>V: bounded JSON parse
  V-->>C: typed result or typed exception
  C-->>A: CompletionStage<BlockNumber>
```

## Error handling
Transport errors (DNS/TLS/deadline) are different from HTTP errors, malformed JSON-RPC responses and on-chain execution errors. Verify `jsonrpc`, matching request `id`, and `result` vs `error` exclusivity. A `200` response with an RPC error is not success.

## Idempotency policy
Read-only RPC calls are generally repeatable but may observe different heads. Calls like `eth_sendRawTransaction` require hash reconciliation; never automatically change nonce/signature on retry. Do not retry arbitrary `eth_call` without a pinned block when deterministic reads are required.

## Implementation
Use Java 21 `HttpClient` with reuse and bounded timeouts. Jackson is internal to adapter. Configure max response size, authenticated headers, tracing interceptors and endpoint TLS. No default logging of RPC payloads containing secrets.

## Acceptance
Contract tests with mock server; malformed id/version/type/hex/range cases; Anvil and independent client; HTTPS failures and timeout tests; no endpoint credentials in logs.