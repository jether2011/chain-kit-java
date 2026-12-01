# Operations, observability and resilience

## Runtime ownership
SDK lives inside application JVM; host application owns lifecycle, resource budgets, and operational SLOs. It is **not** a standalone service and does not provision infrastructure.

## Network reliability policies
- Default connection/request deadlines; separate RPC call, broadcast and receipt-wait timeouts.
- Backoff + jitter for safe read requests and transport failures.
- Do not blindly repeat `eth_sendRawTransaction`; exact same raw transaction may be re-sent only after documented reconciliation policy.
- Circuit breaker and provider failover are optional, not hard dependencies.
- Provider failover must verify chain ID and consider inconsistent pending nonce views.
- Limit max response payload and concurrent in-flight RPC requests.

## Observability
**Metrics:** RPC count/latency/error by method and endpoint label (scrub host secrets), transaction submission outcomes, confirmation wait duration, fee estimation failures, reorg observations, nonce conflict events.

**Tracing:** spans `chainkit.rpc`, `chainkit.tx.prepare`, `chainkit.tx.broadcast`, `chainkit.tx.confirm`; sanitized transaction hash may be linked; never private keys, raw Authorization headers or secrets.

**Logs:** JSON structured, correlation ID, chain ID and event category. Avoid unbounded hashes/addresses as metric labels.

## Operational runbook
| Symptom | Diagnosis | Response |
|---|---|---|
| Wrong chain | Compare expected + `eth_chainId` | Block signing/broadcast and reconfigure |
| RPC timeout | Latency, HTTP status, timeout budget | Retry safe reads; surface ambiguous send |
| Nonce too low | Reconcile pending count, known hashes | Do not blindly increment/re-sign |
| Stuck pending | Check mempool and replacement policy | Operator-controlled fee bump policy |
| Reorg | Compare receipt block hash with canonical chain | Roll back inclusion observation, resume monitoring |
| Reverted receipt | Inspect status, simulated call and reason | Expose typed revert, no automatic replay |
| Fee spike | Compare estimated total cost to configured ceiling | Reject without signing |

## Performance process
Publish load generator, client matrix, JVM flags, payload shapes and percentile latency. Benchmark cold/warm transport and sustained concurrency, without claiming Web3j is slow or inferior without controlled evidence.