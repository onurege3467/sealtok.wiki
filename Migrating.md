# Migrating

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
