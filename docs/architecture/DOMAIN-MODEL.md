# Domain model and invariants

## Aggregates / value objects
| Type | Representation | Invariant |
|---|---|---|
| `Address` | 20 bytes | Parse hex strictly; output checksum case per EIP-55 |
| `ChainId` | positive BigInteger / long where bounded | Compared against remote `eth_chainId` |
| `Wei` | nonnegative BigInteger | No floating point |
| `Ether` | exact decimal conversion helper | Reject fractional wei and overflow |
| `Gas` | nonnegative BigInteger | Fee budget separately enforced |
| `TxHash` | exactly 32 bytes | No malformed hash accepted |
| `Nonce` | nonnegative BigInteger | Per-sender sequence coordinator |
| `BlockRef` | tag / number / hash | Explicit finality semantics |
| `UnsignedTransaction` | immutable typed envelope | Chain ID/nonce/fees validated |
| `SignedTransaction` | immutable raw bytes + hash | Only signed under matching chain |
| `TransactionReceipt` | RPC-derived result | Inclusion is not finality |
| `ContractCall` | ABI method + args + address | ABI validation before RPC |

## Behavioral ports
```java
interface RpcClient {
    <T> CompletionStage<T> call(RpcMethod<T> method);
}
interface TransactionSigner {
    CompletionStage<Signature> sign(SigningPayload payload, SigningContext context);
}
interface NonceManager {
    CompletionStage<NonceLease> reserve(Address sender, ChainId chainId);
}
interface ConfirmationPolicy {
    CompletionStage<ConfirmationResult> await(TxHash hash, ConfirmationCriteria criteria);
}
```
Names and signatures are **illustrative**, subject to API reviews. The production nonce manager needs explicit lease/commit/release/reconciliation behavior; never treat a reservation as an on-chain lock.

## Error taxonomy
`ChainKitException` subclasses: `ConfigurationException`, `InvalidAddressException`, `RpcTransportException`, `RpcProtocolException`, `RpcExecutionException`, `ChainMismatchException`, `SigningRejectedException`, `TransactionSubmissionUnknownException`, `TransactionRevertedException`, `ConfirmationTimeoutException`, `AbiEncodingException`. Errors carry recoverability hints without embedding private keys, credentials or raw Authorization headers.

## State machine
A transaction may be BUILT, SIGNED, SUBMISSION_UNKNOWN, BROADCAST, INCLUDED, CONFIRMED, REORGED, REPLACED, REVERTED or FAILED_PRE_BROADCAST. Broadcast and inclusion are distinct observations. A timeout never proves a transaction failed.