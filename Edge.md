# Edge and browsers

`sealtok/web` runs on WebCrypto alone, with no Node APIs: Cloudflare Workers, Vercel Edge, Deno, Bun and browsers. It writes the same tokens as the Node entry, so you can sign on one side and verify on the other.

```ts
import { sign, verify, keys } from 'sealtok/web'

const key = await keys.import(env.SEALTOK_KEY)   // a string from keys.export(), Node or web
const user = await verify(request.headers.get('authorization')!.slice(7), key)
```

Differences from the Node entry:

- Key functions are async (`await keys.secret(str)`, `await keys.import(str)`), because WebCrypto is.
- Secret keys and Ed25519 only. ML-DSA-65 needs the Node entry.
- Binary format only (the default). Revocation stores and sessions stay on Node.
- **No revocation check.** `sealtok/web` verifies signature and claims only, so a token revoked on Node (logout, reuse, `revokeAllForUser`) still passes at the edge until it expires. Keep access tokens short (`accessTtl` is 15 minutes by default), or check revocation with a Node service behind the edge.

The same middleware works on the edge, with the same options as [`sealtok/middleware`](Frameworks):

```ts
import { honoAuth, withAuth } from 'sealtok/web'

app.use('/api/*', honoAuth(key, { authorize: (u) => u.role === 'admin' }))   // Hono on Workers, Deno, Bun
export const GET = withAuth(key, async (req, user) => Response.json(user))      // Next.js edge route
```

The types of `sealtok/web` do not need `@types/node`.

`keys.secret(str)` derives the same key from the same string on both sides.
