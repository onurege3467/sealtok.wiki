# Recipes

### Express middleware

```ts
import { verify, keys, SealtokError } from 'sealtok'

const key = keys.secret(process.env.SEALTOK_SECRET!)

export async function auth(req, res, next) {
  const token = req.headers.authorization?.replace(/^Bearer /, '')
  if (!token) return res.sendStatus(401)
  try {
    req.user = await verify(token, key, { audience: 'api', clockTolerance: 5 })
    next()
  } catch (err) {
    if (err instanceof SealtokError) return res.sendStatus(401)
    next(err)
  }
}
```

### Access and refresh tokens

```ts
const access  = await sign({ uid }, key, { expiresIn: '15m', audience: 'api' })
const refresh = await sign({ uid, sessionId }, key, { expiresIn: '30d', audience: 'refresh', jti: () => crypto.randomUUID() })

// Use different audiences so neither token is accepted in place of the other
await verify(refresh, key, { audience: 'refresh', revocationStore: store })
```

### Issuer and verifier on different services

```ts
// auth service: the only holder of the private key
const priv = keys.import(process.env.SEALTOK_PRIVATE_KEY!)
const token = await sign({ uid }, priv, { issuer: 'auth' })

// any other service: holds only the public key
const pub = keys.import(process.env.SEALTOK_PUBLIC_KEY!)
await verify(token, pub, { issuer: 'auth' })
```

### Key rotation

Pass a list of keys; they are tried in order, so put the current key first. A list can mix secret and public keys.

```ts
const current = keys.secret(process.env.SEALTOK_SECRET!)
const previous = keys.secret(process.env.SEALTOK_SECRET_OLD!)

const data = await verify(token, [current, previous])
app.use(expressAuth([current, previous]))   // the middleware takes the same list
```

Only a wrong key moves on to the next one. If a key matches but the token is expired or has the wrong audience, that error is thrown straight away.

Sign with the new key only. Remove the old key once the longest token lifetime has passed.

### Cookies

Encrypted and Ed25519 tokens fit easily in a cookie. Set `HttpOnly`, `Secure` and `SameSite`. ML-DSA tokens (~4.6 KB) can exceed the 4 KB cookie limit, so send them in the `Authorization` header.
