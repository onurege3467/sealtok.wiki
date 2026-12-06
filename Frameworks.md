# Frameworks

> Available from sealtok 2.0.

`sealtok/middleware` checks the token of each request in Express, Fastify, Koa, Hono and any Fetch-API handler (Next.js route handlers, Bun, Deno). It has no framework dependency and adds under 3 KB.

```ts
import { expressAuth, fastifyAuth, koaAuth, honoAuth, withAuth } from 'sealtok/middleware'

// Express: the payload is req.auth
app.get('/me', expressAuth(key), (req, res) => res.json(req.auth))

// Fastify: the payload is request.auth
app.get('/me', { preHandler: fastifyAuth(key) }, async (request) => request.auth)

// Koa: the payload is ctx.state.auth
app.use(koaAuth(key))

// Hono: the payload is c.get('auth')
app.use('/api/*', honoAuth(key))

// Next.js App Router (app/api/me/route.ts), Bun.serve, Deno.serve
export const GET = withAuth(key, async (req, auth) => Response.json(auth))
```

The token is read from `Authorization: Bearer <token>`, then from a cookie if you name one. A missing or invalid token gets `401`, and a token refused by `authorize` gets `403`, both with a JSON body (`{ error, message }`) and an RFC 6750 `WWW-Authenticate` header, before your handler runs.

| Option | Default | Effect |
|---|---|---|
| `cookie` | none | Also read the token from this cookie. The header wins when both are present. |
| `optional` | `false` | Let requests without a token through with `auth` undefined. A bad token still gets `401`. |
| `property` | `'auth'` | Where the payload is stored (`req.user`, `ctx.state.user`, `c.get('user')`, …). |
| `authorize` | none | `(auth) => boolean \| Promise<boolean>`, run after the token is verified, for roles or ownership. `false` answers `403 insufficient_scope`; an exception is passed on as a server error. |
| `complete` | `false` | Store the whole decoded token (`{ header, payload }`) so `sub`, `exp`, `jti` and `aud` are available, not only your data. |
| `getToken` | none | `(header) => string \| undefined`: read the token from anywhere else, such as `header('x-api-key')`. |
| any `verify` option | | `issuer`, `audience`, `maxAge`, `revocationStore`, … are passed to `verify`. |

Options are checked once, when the middleware is created: a wrong key type throws a `TypeError` at startup instead of failing every request. The payload type can be given, and `authorize` is checked against it:

```ts
type User = { userId: string; role: 'admin' | 'user' }
app.delete('/users/:id', expressAuth<User>(key, { authorize: (u) => u.role === 'admin' }), handler)
```

`authenticate(header, key, options?)` is the framework-free core: it returns the payload or throws `AuthError` (`status` 401 or 403, `challenge`, `body`), for adapters of your own.

## Examples

### Cookie sessions with Express

```ts
app.use(expressAuth(key, { cookie: 'session', revocationStore: store }))
```

### An API key header

```ts
app.use(expressAuth(key, { getToken: (header) => header('x-api-key') }))
```

### Public pages that show more to signed-in users

```ts
app.get('/', expressAuth(key, { optional: true }), (req, res) => res.render('home', { user: req.auth }))
```

### Next.js route with dynamic params

```ts
// app/api/posts/[id]/route.ts
export const GET = withAuth(key, async (req, auth, { params }) => Response.json({ id: (await params).id, by: auth }))
```

sealtok needs `node:crypto`, so it does not run on the Edge runtime. In Next.js, check tokens in route handlers and server actions, or set `export const config = { runtime: 'nodejs' }` in `middleware.ts` (Next.js 15.5 and later).

### Only the owner may change a post

```ts
app.put('/posts/:id', expressAuth<{ userId: string }>(key), async (req, res) => {
  const post = await db.posts.find(req.params.id)
  if (post.authorId !== req.auth.userId) return res.status(403).end()
  // ...
})
```

`authorize` runs before the route and only sees the token, so it suits checks that need nothing else (a role, a plan). Checks that need the request or the database belong in the handler, as above.
