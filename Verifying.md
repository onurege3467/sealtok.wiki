# Verifying

```ts
const data = await verify(token, key, options?)
```

`key` is a `SecretKey` or a `PublicKey`. Verification runs these steps in order and stops at the first failure:

1. **Length**: reject a token longer than `maxTokenLength` before decoding anything.
2. **Algorithm**: read the 3-byte header and reject the token if its algorithm does not match the key type.
3. **Cryptography**: decrypt and authenticate (AES-GCM, with the header as AAD), or check the signature over header and body.
4. **Decode** the claims. The header inside the body must match the outer header.
5. **Claims**: `iss`, `aud`, `exp`, `nbf`, `maxAge`.
6. **Revocation**, if a `revocationStore` is given.

| Option | Type | Default | Effect |
|---|---|---|---|
| `issuer` | `string \| string[]` | none | `iss` must be one of these. |
| `audience` | `string \| string[]` | none | At least one `aud` value must match. |
| `clockTolerance` | `number` (seconds) | `0` | Grace period for `exp` and `nbf` to absorb clock skew between servers. |
| `maxAge` | `string \| number` | none | Reject tokens whose `iat` is older than this, even if `exp` is later. |
| `requireExpiration` | `boolean` | `true` | Reject tokens without `exp`. Tokens from `sign` always have one. |
| `maxTokenLength` | `number` (chars) | `262144` | Reject longer tokens before decoding. |
| `complete` | `boolean` | `false` | Return `{ header, payload, signature, raw }` instead of only the data. |
| `revocationStore` | store | none | Check revocation after every other check passes. |
| `skipRevocationCheck` | `boolean` | `false` | Skip the store for this call. |
| `identifierConfig` | `IdentifierConfig` | store's config | Override how revocation identifiers are read for this call. |
| `onRevoked` | `(token) => void` | none | Called just before `TokenRevokedError` is thrown. |

```ts
const full = await verify(token, key, { complete: true })
full.header    // { version: 'v2', purpose: 'local', format: 'binary' }
full.payload   // { iss, sub, aud, exp, nbf, iat, jti, data }
```

Encrypted tokens sealed with the legacy `v1.local` label are also accepted by a secret key; the encryption is identical.
