# sigil

**Fast, minimal, post-quantum ready tokens for Node.js.** Tokens are encrypted (AES-256-GCM) or signed (Ed25519 or ML-DSA-65). The package has no runtime dependencies and is a modern alternative to JWT.

```ts
import { sign, verify, keys } from 'sealtok'

const key = keys.secret(process.env.SIGIL_SECRET!)
const token = await sign({ userId: 42 }, key, { expiresIn: '15m' })
const { userId } = await verify(token, key)
```

## Where to start

| You want to… | Read |
|---|---|
| Decide between encrypted and signed tokens | [Choosing a key type](Choosing-a-Key-Type) |
| Create, store and load keys | [Keys](Keys) |
| Issue tokens | [Signing](Signing) |
| Check tokens and handle failures | [Verifying](Verifying), [Errors](Errors) |
| Log users out or block stolen tokens | [Revocation](Revocation), [Revocation stores](Revocation-Stores) |
| Know exactly what a token contains | [Token format](Token-Format) |
| Understand the guarantees and their limits | [Security model](Security-Model) |
| Copy a working pattern | [Recipes](Recipes) |
| Move from `webtoken` or JWT | [Migrating](Migrating) |
| Fix a specific error | [Troubleshooting](Troubleshooting) |
| Use the crypto primitives directly | [Low-level API](Low-Level-API) |

## At a glance

- The key decides the algorithm: `keys.secret()` → AES-256-GCM, `keys.pair()` → Ed25519, `keys.pair('pq')` → ML-DSA-65.
- Every token has an expiry. The default is 1 hour, and tokens without `exp` are rejected.
- `verify` returns your payload. Pass `complete: true` to get every claim and the header.
- Every error extends `SigilError` and has a stable `code`.
- Revocation works with memory, SQLite or Redis, by token, user, session or a composite key.

Install with `npm install sealtok` (the package name; the library is called sigil).

Requirements: Node.js ≥ 20 (≥ 24.7 for ML-DSA-65). The package ships as ESM and CommonJS.
