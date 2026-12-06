# Revocation stores

This page covers what each store keeps, how long it keeps it, and how to run it in production. To learn how to revoke tokens, see [Revocation](Revocation).

## Choosing a store

| | `MemoryStore` | `SQLiteStore` | `RedisStore` |
|---|---|---|---|
| Survives restart | no | yes | yes (Redis persistence) |
| Shared by several processes | no | processes on one host, same file | yes |
| Expiry | pruned on read and by the cleanup timer | rows deleted by cleanup | native Redis TTLs |
| Peer dependency | none | `better-sqlite3` ≥ 11 | `ioredis` ≥ 5 |
| Best for | tests, a single process | one server, simple deployments | clusters, serverless, many instances |

All three behave the same through `RevocationManager` and `verify(…, { revocationStore })`.

## Shared options

```ts
{
  expiryGraceSeconds: 300,        // keep revocations this long after the token's exp
  sessionRevocationTtl: 2592000,  // how long revokeUser / revokeSession last, all stores (30 days)
  autoCleanupInterval: 60000,     // ms; 0 turns the timer off
  keyPrefix: 'webtoken:revoke:',  // Redis key prefix
  identifierConfig: { … },        // see Revocation
  debug: false,
}
```

### `expiryGraceSeconds`

`verify` accepts a token until `exp + clockTolerance`. If a store forgot a revocation exactly at `exp`, a revoked token would be accepted again during that tolerance window. Each store therefore keeps a revocation until `exp + expiryGraceSeconds`.

**Rule:** `expiryGraceSeconds ≥` the largest `clockTolerance` used anywhere you verify. The default of 300 seconds covers any tolerance up to 5 minutes.

### `sessionRevocationTtl`

A store does not know how long a user's or session's tokens live, so every store keeps a `revokeUser` or `revokeSession` for `sessionRevocationTtl` seconds. After that it no longer counts and `cleanup()` deletes it (since 1.2; before, `MemoryStore` and `SQLiteStore` kept them forever). **Set it to at least your longest token lifetime**, for example the lifetime of your refresh tokens. Otherwise an old session's token can work again.

## MemoryStore

```ts
const store = new MemoryStore()
```

It keeps four structures:

- revoked tokens by `jti`, with their `exp`
- the jtis revoked for each user (used by `getRevokedTokensForUser`)
- revoked users with the time of revocation, kept apart from per-token state; a jti value can never mark a whole user
- revoked sessions and composite keys

Everything is lost when the process exits. In a cluster, each instance has its own state, so a token revoked on one instance is still accepted by the others. Use Redis there.

## SQLiteStore

```ts
const store = new SQLiteStore({ database: './data/revocations.db' })
const store = new SQLiteStore({ memory: true })            // in-memory database
const store = new SQLiteStore({ connection: existingDb })  // better-sqlite3 instance you created
```

The store creates its tables the first time it is used:

| Table | Columns |
|---|---|
| `revoked_tokens` | `jti` (PK), `user_id`, `session_id`, `exp`, `revoked_at`, `reason`, `identifiers_json`, `composite_key` |
| `revoked_users` | `user_id` (PK), `revoked_at`, `reason` |
| `revoked_sessions` | `session_id` (PK), `jti`, `revoked_at`, `reason` |

Every query uses bound parameters, so identifiers cannot inject SQL. Cleanup deletes token rows whose `exp` is more than `expiryGraceSeconds` in the past.

`revoked_users.revoked_at` is compared with each token's `iat`; `unrevokeUser` deletes the row. Revoked users and sessions are never deleted automatically. Delete those rows yourself once nothing valid can still carry them.

## RedisStore

```ts
new RedisStore({ url: 'redis://:password@redis.internal:6379/0' })
new RedisStore({ host: 'redis.internal', port: 6379, password, db: 0 })
new RedisStore({ client: existingIoredisClient })
```

| Key | Type | TTL |
|---|---|---|
| `{prefix}jti:{jti}` | string (JSON) | `exp + expiryGraceSeconds − now` |
| `{prefix}user:{userId}` | set of jtis | same as the token |
| `{prefix}userrev:{userId}` | revocation time (unix seconds) | `sessionRevocationTtl` |
| `{prefix}session:{sessionId}` | string | the token's TTL, or `sessionRevocationTtl` for `revokeSession` |
| `{prefix}composite:{key}` | hash | `exp + expiryGraceSeconds − now` |

Identifiers are inserted into key names as they are. Keep user and session IDs free of `:` and `*`, or use a prefix of your own, so that IDs from different namespaces cannot collide.

A user-wide revocation lasts `sessionRevocationTtl` seconds, so set it to at least your longest token lifetime. `unrevokeUser` removes it earlier. 1.0 kept revoked users in a permanent set `{prefix}user:revoked`; 1.1 no longer reads it, so delete that key after upgrading.

## Shutting down

```ts
await store.disconnect()     // stops the cleanup timer and closes SQLite/Redis connections the store opened itself
```

If you skip this, the cleanup timer and open connections can keep Node.js running.

## Writing your own store

Extend the abstract `RevocationStore` and implement `revoke`, `isRevoked`, `revokeAllForUser`, `isUserRevoked(userId, iat?)`, `unrevokeUser`, `revokeSession`, `isSessionRevoked`, `getRevokedTokensForUser`, `revokeByCompositeKey`, `isCompositeKeyRevoked`, `cleanup` and `disconnect`. Use `this.cutoff()` (now − `expiryGraceSeconds`) as the token expiry boundary and `this.ttlCutoff()` (now − `sessionRevocationTtl`) for user and session revocations, and keep user-wide state apart from per-token state.
