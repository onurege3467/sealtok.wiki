# Errors

Every error extends `SealtokError`, which has a stable `code`.

| Class | `code` | When | Extra fields |
|---|---|---|---|
| `MalformedTokenError` | `MALFORMED_TOKEN` | Not a well-formed token: bad base64, header, length or payload bytes | |
| `ClaimError` | `INVALID_CLAIM` | Genuine token, but wrong `iss` or `aud`, or no `exp` | `claim`: `'iss'`, `'aud'` or `'exp'` |
| `InvalidTokenError` | `INVALID_TOKEN` | Parent class of the two above (catch it to handle both); also missing-key configuration errors | |
| `InvalidSignatureError` | `INVALID_SIGNATURE` | Wrong key: the signature does not match the public key, or the secret cannot open the token (wrong secret or tampered ciphertext) | |
| `AlgorithmMismatchError` | `ALGORITHM_MISMATCH` | The token's algorithm does not belong to the key type | |
| `TokenExpiredError` | `TOKEN_EXPIRED` | `exp` + `clockTolerance` has passed, or `maxAge` has been exceeded | `expiredAt: Date` |
| `TokenNotBeforeError` | `TOKEN_NOT_BEFORE` | `nbf` − `clockTolerance` is still in the future | `notBefore: Date` |
| `SchemaError` | `INVALID_PAYLOAD` | The payload does not match the `schema` option | `issues`: `{ message, path? }[]` |
| `TokenReusedError` | `TOKEN_REUSED` | A spent refresh token was used again; the session is now revoked | `sessionId` |
| `TokenRevokedError` | `TOKEN_REVOKED` | The revocation store reports the token as revoked | `jti`, `revokedAt`, `reason` |

`keys.*`, `sign` and `verify` throw a plain `TypeError` when they are called with a key of the wrong type or with invalid input such as a short secret.

```ts
import { SealtokError, TokenExpiredError } from 'sealtok'

try {
  const data = await verify(token, key)
} catch (err) {
  if (err instanceof TokenExpiredError) return res.status(401).json({ error: 'expired', at: err.expiredAt })
  if (err instanceof SealtokError) return res.status(401).json({ error: err.code })
  throw err   // a bug, not a bad token
}
```

To avoid giving attackers hints, reply with one generic 401 and log `err.code` on the server.
