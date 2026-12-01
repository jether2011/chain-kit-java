# ABI, contracts and ERC-20 design

## Scope
Provide ABI v2 encoding/decoding, typed contract calls and convenient ERC-20 wrapper. Contract bytecode generation, event streaming and broad token standards follow later.

## Data flow
```mermaid
flowchart LR
  User[Java caller] --> Erc20[ERC-20 Facade]
  Erc20 --> Call[Contract Call Builder]
  Call --> ABI[ABI Encoder / Decoder]
  ABI --> RPC[eth_call / eth_estimateGas]
  RPC --> Node[(EVM Node)]
  Call --> Tx[Transaction Orchestrator]
  Tx --> Sign[Signer Port]
  Tx --> RPC
```

## ABI v2
Encode head/tail offsets, fixed and dynamic primitive values, arrays, tuples and nested composites. Keccak-256 for selectors (not standardized SHA3-256). Strict length/offset bounds and recursion depth to resist adversarial payloads. Panic/custom revert decoding and event topics are future-compatible building blocks.

## ERC-20 interface
Read: `name`, `symbol`, `decimals`, `totalSupply`, `balanceOf`, `allowance`. Write: `transfer`, `approve`, `transferFrom` (explicit signer). Return `TokenAmount` with atomic base units and decimals context. Do not assume all deployed tokens behave exactly according to standard; handle missing or nonstandard return values with explicit opt-in compatibility policies.

## Contract write flow
A contract write is a transaction with `to=contract`, `value` optional and ABI-encoded call data. All signer, nonce, fee, chain verification and receipt policies apply unchanged.

## Tests
Ethereum ABI canonical vectors, fuzzed offsets, nested tuples, invalid Unicode/hex boundaries, revert reasons, ERC-20 deployment on Anvil and network cross-check.