# Keys

Keys are frozen objects whose type is fixed when they are created. Their bytes are held privately: `key.bytes` returns a copy, so changing it never changes the key. A `PublicKey` cannot be passed to `sign`. A `PrivateKey` cannot be passed to `verify`. A `SecretKey` cannot verify a signed token. These mistakes are caught by the TypeScript types and checked again at runtime.

### `keys.secret(from?)`

```ts
keys.secret()                                // random 32 bytes
keys.secret(process.env.SEALTOK_SECRET!)       // high-entropy string of at least 32 characters, expanded with HKDF-SHA256
keys.secret(crypto.randomBytes(32))          // raw Buffer, exactly 32 bytes
```

| Input | Result |
|---|---|
| none | 32 random bytes from `crypto.randomBytes` |
| `string` of 32+ characters | `HKDF-SHA256(ikm = string, salt = empty, info = "sealtok/v1/secret", 32 bytes)` |
| `string` of fewer than 32 characters | throws `TypeError` |
| `Buffer` of exactly 32 bytes | copied as is |
| `Buffer` of any other length | throws `TypeError` |

Deriving a key from the same string always gives the same key, so every instance that reads the same environment variable can verify every other instance's tokens.

HKDF does not slow down guessing. Use a string for random secrets (for example `openssl rand -base64 32`), never for something a person chose. For that, use `keys.fromPassword`.

### `keys.fromPassword(password, salt, options?)`

```ts
const key = await keys.fromPassword(password, process.env.APP_SALT!)   // scrypt, N=2^17, r=8, p=1
```

Derives a secret key with scrypt, which is memory-hard (about 128 MB per call with the defaults). The password is NFKC-normalized first. The salt is not secret, but it must be at least 16 bytes, unique to your application and stored, since the same password and salt always give the same key. `options` takes `{ N, r, p }`. Derive the key once at startup and reuse it: `sign` and `verify` cost nothing extra.

### `keys.pair(kind?)`

```ts
const { privateKey, publicKey } = await keys.pair()        // Ed25519
const { privateKey, publicKey } = await keys.pair('pq')    // ML-DSA-65, Node ≥ 24.7
```

### `keys.publicOf(privateKey)`

Recomputes the public key from a private key. You only need to store the private key.

### `keys.export(key)` / `keys.import(string)`

```ts
const str = keys.export(privateKey)   // "stk_ed_sk_…"
const key = keys.import(str)
```

| Prefix | Key | Bytes |
|---|---|---|
| `stk_sk_` | secret | 32 |
| `stk_ed_sk_` | Ed25519 private | 32 |
| `stk_ed_pk_` | Ed25519 public | 32 |
| `stk_pq_sk_` | ML-DSA-65 private (seed) | 32 |
| `stk_pq_pk_` | ML-DSA-65 public | 1952 |

The body after the prefix is base64url. `import` checks the prefix and the length and throws `TypeError('Unknown key format')` or `TypeError('Invalid … key length')` when they do not match. The prefix makes leaked keys easy to recognize in logs and in secret scanners.

Store exported keys in a secret manager or an environment variable. Never commit them.
