# Frameworks

> Available from sealtok 2.0.

`sealtok/middleware` checks the token of each request in Express, Fastify, Hono and any Fetch-API handler (Next.js route handlers, Bun, Deno). It has no framework dependency and adds about 2 KB.

```ts
import { expressAuth, fastifyAuth, honoAuth, withAuth } from 'sealtok/middleware'

// Express: the payload is req.auth
app.get('/me', expressAuth(key), (req, res) => res.json(req.auth))

// Fastify: the payload is request.auth
app.get('/me', { preHandler: fastifyAuth(key) }, async (request) => request.auth)

// Hono: the payload is c.get('auth')
app.use('/api/*', honoAuth(key))

// Next.js App Router (app/api/me/route.ts), Bun.serve, Deno.serve
export const GET = withAuth(key, async (req, auth) => Response.json(auth))
```

The token is read from `Authorization: Bearer <token>`, then from a cookie if you name one. A missing or invalid token gets `401` with a JSON body (`{ error, message }`) and an RFC 6750 `WWW-Authenticate` header, before your handler runs.

| Option | Default | Effect |
|---|---|---|
| `cookie` | none | Also read the token from this cookie. The header wins when both are present. |
| `optional` | `false` | Let requests without a token through with `auth` undefined. A bad token still gets `401`. |
| `property` | `'auth'` | Where the payload is stored (`req.user`, `c.get('user')`, …). |
| `getToken` | none | `(header) => string \| undefined`: read the token from anywhere else, such as `header('x-api-key')`. |
| any `verify` option | | `issuer`, `audience`, `maxAge`, `revocationStore`, … are passed to `verify`. |

`authenticate(header, key, options?)` is the framework-free core: it returns the payload or throws `AuthError` (`status`, `challenge`, `body`), for adapters of your own. A wrong key type is a programming error and is thrown, not turned into a `401`.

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
