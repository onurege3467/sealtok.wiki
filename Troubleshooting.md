# Troubleshooting

Each section starts with the message you see.

### `Secret string must be at least 32 characters`
`keys.secret(str)` needs a high-entropy string of at least 32 characters. To generate one:
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('base64url'))"
```

### `Secret buffer must be exactly 32 bytes`
A `Buffer` passed to `keys.secret` must be exactly 32 bytes. Use a string to derive a key from longer material.

### `sign() needs a secret or private key` / `verify() needs a secret or public key`
You passed the wrong half of a key pair, a raw string, or `undefined`. Sign with `privateKey` and verify with `publicKey`. Convert strings with `keys.secret()` or `keys.import()` first.

### `Unknown key format` / `Invalid ed25519 public key length`
The string passed to `keys.import` was not produced by `keys.export`, or it was cut off (for example by a shell, YAML or `.env` quoting). Check that it starts with `stk_` and has its full length.

### `AlgorithmMismatchError: expected v1.local, received v1.public`
The key type does not match the token: a secret key on a signed token, or an Ed25519 key on an ML-DSA token. Use the same kind of key that created the token.

### `InvalidTokenError: Token verification failed: Decryption failed: invalid key or corrupted data`
The token is encrypted and the secret is different, or the token was changed. Check that every service derives the key from the same string, without extra whitespace or a newline.

### `InvalidSignatureError`
The signature does not match this public key. The token was signed by a different key or modified after signing.

### `InvalidTokenError: Invalid audience` / `Invalid issuer`
`verify` was given `audience`/`issuer` options that the token does not satisfy. Compare `inspect(token).payload.aud` (for signed tokens) with your options.

### `InvalidTokenError: Token has no expiration`
The token has no `exp`. Tokens from `sign` always have one; this happens with tokens created by low-level code. Pass `requireExpiration: false` only if you really mean it.

### `TokenExpiredError` right after signing
- On sealtok 1.x, `expiresIn` was a number: 1.x read numbers as **milliseconds**, so `expiresIn: 60` lasted 60 ms. 2.0 reads them as seconds.
- The servers' clocks differ. Run NTP, or set `clockTolerance: 5`.
- `maxAge` is shorter than you meant.

### `TokenNotBeforeError`
`notBefore` is relative to now: `'5m'` means the token is valid from five minutes from now.

### `revokeToken(string) needs verify options`
Since 1.1, a string token is verified before it is revoked. Pass the result of `verify(t, key, { complete: true })`, or the options: `revokeToken(t, 'logout', { secret: key })`.

### `Cannot revoke token without jti`
`revokeToken` needs a `jti` claim. Issue tokens with `sign(…, { jti: () => crypto.randomUUID() })`, or revoke by user or session instead.

### A revoked token is still accepted
- Without `revocationStore` in the `verify` options, revocation is not checked.
- `MemoryStore` is per process. In a cluster, use Redis.
- `clockTolerance` is greater than `expiryGraceSeconds`. Raise the grace period.
- The user or session revocation outlived `sessionRevocationTtl` (all stores since 1.2).
- The identifier was not found. Check what `revocation.extractIdentifiers(inspect(token).payload)` returns, and set `userIdPath`/`sessionIdPath`.

### `better-sqlite3 is not installed`
Install it with `npm install better-sqlite3`. `ioredis` is needed in the same way for `RedisStore`.

### `keys.pair('pq')` throws
ML-DSA-65 needs Node.js ≥ 24.7. Check with `MLDSA65.isSupported()` before generating keys.

### The process does not exit
A store's cleanup timer or connection is still open. Call `await store.disconnect()`.
