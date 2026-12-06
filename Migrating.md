# Migrating

### From sealtok 1.x to 2.0

Tokens are unchanged: 2.0 reads every 1.x token and 1.x reads 2.0 tokens. Check these four things:

| 1.x | 2.0 |
|---|---|
| A number in `expiresIn`, `notBefore` or `maxAge` meant **milliseconds** | It means **seconds**, as in JWT. `expiresIn: 3600000` now means 41 days: write `3600` or `'1h'`. Strings like `'15m'` are unchanged. |
| A wrong secret threw `InvalidTokenError` (`INVALID_TOKEN`) | It throws `InvalidSignatureError` (`INVALID_SIGNATURE`), the same as a wrong public key |
| `sign` added no `jti` unless you passed one | Every token gets a random UUID `jti`, so any token can be revoked. Pass `jti: false` for the old behaviour. |
| `performance.useBufferPool`, `performance.cacheValidations` | Removed (they had no effect since 1.1) |
| `import { AES256GCM, Ed25519, MLDSA65 } from 'sealtok'` | `from 'sealtok/advanced'` |
| Bad tokens and claim mismatches threw `InvalidTokenError` with code `INVALID_TOKEN` | Still `instanceof InvalidTokenError`, but now the subclasses `MalformedTokenError` (`MALFORMED_TOKEN`) and `ClaimError` (`INVALID_CLAIM`). Update checks on `err.code`. |
| A custom `RevocationStore` subclass | Gets a default `consume()`; override it with an atomic version if your store is shared between processes |

New in 2.0: [key lists for rotation](Recipes#key-rotation), [public keys shared over HTTP](Sharing-Public-Keys), [sessions with refresh tokens](Sessions), [payload schemas](Verifying#checking-the-payload-shape) (Zod, Valibot, ArkType), [`sealtok/web`](Edge) with edge middleware, and [framework middleware](Frameworks).

### From sealtok 1.1 to 1.2

- `sign` refuses a token longer than `maxTokenLength` (256 KB, the same default as `verify`). Before, it made tokens that `verify` then rejected.
- In `MemoryStore` and `SQLiteStore`, `revokeUser` and `revokeSession` now expire after `sessionRevocationTtl` (30 days), as they already did in Redis.
- `RedisStore.disconnect()` no longer closes a client you passed in.
- `audience` values containing `\0` are refused.
- Ed25519 and ML-DSA-65 run on the thread pool by default. `configure({ threads: false })` restores 1.1's behavior.

### From sealtok 1.0 to 1.1

- `revokeToken(string)` and `revokeTokenFlexible(string)` now verify the token. Pass `verify(t, key, { complete: true })` or verify options as the last argument.
- `revokeUser` only rejects tokens issued up to that moment, and `unrevokeUser` undoes it. With Redis, delete the old `{prefix}user:revoked` set.
- Custom stores must implement `unrevokeUser` and take `iat` in `isUserRevoked`.
- For keys from passwords, switch to `keys.fromPassword`. `keys.secret(string)` is unchanged, so existing tokens stay valid.
- `useBufferPool` and `cacheValidations` did nothing and are deprecated.

### From `webtoken`

`webtoken` has been withdrawn from npm and `sealtok` replaces it. Reissue tokens after you switch: compatibility with tokens issued by `webtoken` is not guaranteed.

| `webtoken` | `sealtok` |
|---|---|
| `createToken({ algorithm, secret, payload, expiresIn })` | `sign(payload, keys.secret(secret), { expiresIn })` |
| `createToken({ algorithm: 'v1.public', privateKey, … })` | `sign(payload, keys.import(…), …)` |
| `verifyToken(token, { secret })` | `verify(token, keys.secret(secret))` |
| `verifyToken(token, { publicKey })` | `verify(token, publicKey)` |
| `decodeToken(token)` | `inspect(token)` |
| `WebTokenError` | `SealtokError` |
| `algorithms: [...]` option | removed; the key decides |

### From JWT (`jsonwebtoken`, `jose`)

| JWT | sealtok |
|---|---|
| `jwt.sign(payload, secret, { expiresIn: '1h' })` (HS256) | `sign(payload, keys.secret(secret), { expiresIn: '1h' })`, which also encrypts |
| `jwt.sign(payload, privateKey, { algorithm: 'EdDSA' })` | `sign(payload, privateKey)` with `keys.pair()` |
| `jwt.verify(token, secret, { algorithms: ['HS256'] })` | `verify(token, key)`; no algorithms list needed |
| `jwt.decode(token)` | `inspect(token)` (signed tokens only) |
| `expiresIn: 3600` (seconds) | `expiresIn: 3600` or `'1h'`; numbers are seconds, as in JWT |
| `TokenExpiredError`, `JsonWebTokenError` | `TokenExpiredError`, `SealtokError` |

Your claims move from the top level into `data`. `verify` returns `data` directly, so application code usually does not change.
