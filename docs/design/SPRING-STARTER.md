# Spring Boot starter — optional integration

## Goal
Offer conventional Spring configuration without introducing Spring into `chainkit-api` or core. Initial target: Spring Boot version verified compatible with Java 21 at implementation time, not hard-coded on architecture docs.

## Example (illustrative)
```yaml
chainkit:
  clients:
    sepolia:
      chain-id: 11155111
      rpc-url: ${CHAINKIT_SEPOLIA_RPC_URL}
      request-timeout: 10s
    local:
      chain-id: 31337
      rpc-url: http://127.0.0.1:8545
      allow-insecure-local: true
```

## Required behavior
- `@ConfigurationProperties` validation and clear failure messages.
- Named/qualified clients; no ambiguous default in multi-chain applications.
- Conditional auto-configuration and classpath isolation.
- No private-key property binding or global signer bean by default.
- Clean shutdown for owned transports, Micrometer optional.
- Customizers for transport, confirmation policy, signer and RPC credentials.
- No WebFlux/Reactor requirement for Java-only use.

## Tests
ApplicationContextRunner with absent/present dependencies, conflicting client names, invalid URLs and chain mismatch, conditional bean override and HTTP stub integration.