# Public API design — proposed contracts

## Design tenets
- Common operations read like intent; dangerous side effects remain explicit.
- No implicit signer discovery or secret persistence.
- Sync convenience API is backed by shared async semantics; avoid `join()` inside event loops.
- Exact units, typed errors and no silent retries on non-idempotent calls.
- `AutoCloseable` for owned client resources.

## Read example
```java
try (ChainKit chain = ChainKit.builder()
    .network(Network.sepolia())
    .rpcUrl(URI.create(System.getenv("RPC_URL")))
    .requestTimeout(Duration.ofSeconds(10))
    .build()) {
  ChainId chainId = chain.network().chainId();
  Wei balance = chain.accounts().balanceOf(Address.parse("0x..."));
  Block block = chain.blocks().latest();
}
```

## Native transfer example
```java
TransactionResult outcome = chain.transfers()
    .nativeAsset()
    .to(Address.parse("0x..."))
    .amount(Ether.parse("0.01"))
    .feePolicy(FeePolicy.eip1559())
    .signWith(signer)
    .sendAndWait(ConfirmationCriteria.blocks(3));
```
No API should promise immediate economic finality from a fixed number of confirmations. Finality is chain-specific and exposed explicitly.

## Contract and ERC-20 example
```java
Erc20 token = chain.contracts().erc20(Address.parse("0x..."));
String symbol = token.symbol();
TokenAmount amount = token.balanceOf(owner);
TransactionResult sent = token.transfer(recipient, amount)
    .signWith(signer).sendAndWait();
```
`TokenAmount` couples base units to token decimals; avoid assuming 18 decimals.

## Asynchronous usage
```java
CompletionStage<Wei> balance = chain.accounts().balanceOfAsync(address);
```

## Contract compatibility commitments
- Abstractions must not expose `JsonNode`, Spring classes or Web3j types in public API.
- API uses `java.net.URI`, `Duration`, `BigInteger`, `CompletionStage`.
- Cancellation and timeouts are documented and propagated.
- Caller-provided signer is scoped to a transaction, not a global mutable singleton.

All snippets in this document represent **design sketches, not implemented or compiled APIs**.