# Token API Examples

This folder contains TypeScript examples demonstrating how to use the `@pinax/api` to access blockchain token data.

## Prerequisites

1. Create a JWT at [app.pinax.network/keys](https://app.pinax.network/keys). Existing JWTs issued by The Graph Market still work.
2. Set the JWT as an environment variable:

   ```bash
   export PINAX_API_KEY="your-jwt"
   ```

## Running Examples

You can run any example using Bun, or any TypeScript runtime:

```bash
# Using Bun (recommended)
bun run examples/<example-name>.ts
```

## Notes

- EVM examples (Ethereum, Base, Arbitrum, etc.) are fully supported
- The Solana example demonstrates the API patterns for SVM networks
