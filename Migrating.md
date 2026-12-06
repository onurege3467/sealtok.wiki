# Migrating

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
| `expiresIn: 3600` (seconds) | `expiresIn: '1h'`. **A number means milliseconds in sealtok.** |
| `TokenExpiredError`, `JsonWebTokenError` | `TokenExpiredError`, `SealtokError` |

Your claims move from the top level into `data`. `verify` returns `data` directly, so application code usually does not change.
