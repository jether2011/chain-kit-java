# Transaction architecture — EIP-1559

## Pipeline and boundaries
```mermaid
sequenceDiagram
  actor Caller
  participant API as Transfers API
  participant Core as Tx Orchestrator
  participant RPC as RPC Port
  participant Signer as Signer Port
  participant Node as EVM Node
  Caller->>API: amount, recipient, signer, policy
  API->>Core: Immutable transfer intent
  Core->>RPC: eth_chainId + pending nonce + fees
  RPC->>Node: JSON-RPC reads
  Node-->>RPC: Network state
  Core->>RPC: eth_estimateGas / optional eth_call
  RPC->>Node: Validate execution estimate
  Node-->>RPC: Estimate / revert
  Core->>Core: Fee cap + chain + nonce validation
  Core->>Signer: Domain-separated EIP-1559 sighash
  Signer-->>Core: Signature or rejection
  Core->>RPC: eth_sendRawTransaction(signed bytes)
  RPC->>Node: Broadcast
  alt hash returned
    Node-->>Core: transaction hash
    Core-->>Caller: Submitted hash
  else timeout / connection lost
    Core-->>Caller: SubmissionUnknown(hash if derivable)
  end
  opt Caller requests confirmation
    loop until criterion / timeout
      Core->>RPC: receipt + canonical block verification
    end
    Core-->>Caller: Included / confirmed / reverted / reorg / timeout
  end
```

## Envelope
EIP-2718 typed transaction type `0x02` per EIP-1559. Sign the proper typed payload including chain ID, nonce, maxPriorityFeePerGas, maxFeePerGas, gasLimit, destination, value, data and access list. No homegrown secp256k1 arithmetic. Verify serialized bytes and recovered sender against reference implementations.

## Nonce coordination
A nonce is scoped to `(chainId, sender)`. Pending RPC count is a hint, not a globally consistent lock. In-process `NonceManager` can serialize concurrent submits per account in one JVM, but distributed applications **must** supply external coordination or an account partitioning strategy. Track nonce lease, tx hash, broadcast result, confirmation and replacement. Reconcile when submission uncertain.

## Fee strategy
Read base fee and priority fee; use configurable method and user maximum total fee. EIP-1559 fee cap and priority cap must satisfy invariants; never silently substitute legacy pricing. Gas estimates are hints; bounded multiplier configurable and surfaced in preview.

## Transaction lifecycle
```mermaid
stateDiagram-v2
  [*] --> PREPARED
  PREPARED --> SIGNED: signer approves
  PREPARED --> FAILED_PRE_BROADCAST: validation or signer rejects
  SIGNED --> BROADCAST: accepted by node
  SIGNED --> SUBMISSION_UNKNOWN: response lost
  SUBMISSION_UNKNOWN --> BROADCAST: hash observed
  BROADCAST --> INCLUDED: receipt found
  INCLUDED --> CONFIRMED: confirmation criterion met
  INCLUDED --> REORGED: block orphaned
  REORGED --> BROADCAST: monitor resumes
  INCLUDED --> REVERTED: status=0
  BROADCAST --> REPLACED: same nonce replacement detected
  BROADCAST --> EXPIRED: policy timeout; status unknown
```
`EXPIRED` signals client waiting timeout, **not on-chain invalidation**.

## Correctness test matrix
Chain mismatch, malformed fee fields, zero-value, 1-wei, maximum typed ints, signer denial, preflight revert, duplicate nonce, provider timeout after broadcast, multiple pending transfers, underpriced replacement, deep reorg, absent receipt, reverted receipt. Signed raw fixture hashes must match independently generated vectors.