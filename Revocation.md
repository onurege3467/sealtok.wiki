# Revocation

A token is valid until it expires. Revocation lets you reject one earlier, for example on logout, after a password change, or when a device is stolen.

```ts
import { MemoryStore, RevocationManager } from 'sealtok'

const store = new MemoryStore()
const revocation = new RevocationManager({ store })

// Issue tokens with a jti so they can be revoked one by one
const token = await sign({ userId: 'u1', sessionId: 's1' }, key, { jti: () => crypto.randomUUID() })

// Logout: revoke a token you have already verified
await revocation.revokeToken(await verify(token, key, { complete: true }), 'logout')

// Verification now fails
await verify(token, key, { revocationStore: store })   // throws TokenRevokedError
```

### What can be revoked

| Method | Revokes | Needs |
|---|---|---|
| `revokeToken(token, reason?)` | that one token | a `jti` claim |
| `revokeTokenFlexible(token, identifierConfig?, reason?)` | token, user, session or composite key, whichever the token yields | any identifier |
| `revokeUser(userId, reason?)` | every token of that user, including ones issued later | |
| `revokeSession(sessionId, reason?)` | every token of that session | |

Other methods: `isRevoked(jti)`, `isUserRevoked(userId)`, `isSessionRevoked(sessionId)`, `getRevokedTokensForUser(userId)`, `checkRevoked(decodedToken)`, `cleanup()`, `startAutoCleanup(ms?)`, `stopAutoCleanup()`, `disconnect()`, `getStore()`, `extractIdentifiers(payload, config?)`. `createRevocationManager(store, options?)` is a shortcut for the constructor.

> **Revoke tokens you have verified.** Passed a string, `revokeToken` and `revokeTokenFlexible` decode the token without checking its signature. If a client can send any string to your logout endpoint, it can choose which jti, user or session is revoked. Call `verify(token, key, { complete: true })` first and pass the result.

### Stores

| Store | Persistence | Shared across instances | Peer dependency |
|---|---|---|---|
| `MemoryStore` | process memory | no | none |
| `SQLiteStore` | a file, or `:memory:` | instances on one host | `better-sqlite3` ≥ 11 |
| `RedisStore` | Redis, with TTLs | yes | `ioredis` ≥ 5 |

```ts
new MemoryStore()

new SQLiteStore({ database: './revocations.db' })   // or { memory: true }, or { connection: existingDb }

new RedisStore({ url: 'redis://localhost:6379' })   // or { host, port, password, db }, or { client: existingIoredis }
```

Options shared by every store:

| Option | Default | Effect |
|---|---|---|
| `expiryGraceSeconds` | `300` | A revocation is kept this long after the token's `exp`. **Set it to at least the largest `clockTolerance` you pass to `verify`**, or a revoked token is accepted again for a short time after it expires. |
| `sessionRevocationTtl` | `2592000` (30 days) | How long `RedisStore.revokeSession` lasts. Make it at least your longest token lifetime. |
| `autoCleanupInterval` | `60000` ms | How often expired entries are pruned. `0` turns it off. |
| `keyPrefix` | `'webtoken:revoke:'` | Redis key prefix. |
| `identifierConfig` | default chain | How identifiers are read from tokens (see below). |
| `debug` | `false` | Log store operations to the console. |

Call `await store.disconnect()` on shutdown so SQLite and Redis connections and cleanup timers do not keep the process alive.

### Where identifiers come from

When a token is verified, the store looks for identifiers in its claims. Registered claims (`sub`, `jti`) are read first, then the `data` you signed.

- **User ID**: `userIdPath` if set, otherwise the first match in `sub`, `userId`, `uid`, `user_id`, `accountId`, `memberId`, `id`, `data.userId`, `data.uid`, `data.user_id`, `data.accountId`, `data.id`, `user?.id`, `account?.userId`. Override this list with `fallbackChain`.
- **Session ID**: `sessionIdPath` if set, otherwise `sessionId`, `session_id`, `sid`, `session`, `data.sessionId`, `data.sid`.
- **Token ID**: the `jti` claim.

```ts
new MemoryStore({
  identifierConfig: {
    userIdPath: 'user.id',                         // dot path into the payload
    sessionIdPath: 'auth.session',
    compositeKey: { fields: ['tenantId', 'userId'], separator: ':' },
    fallbackChain: ['sub', 'data.accountId'],
    extractIdentifiers: (payload) => ({ userId: String((payload as any).data?.uid) }),  // full control
  },
})
```

A composite key lets you revoke a combination, for example one user inside one tenant. Field values are joined with `separator` (default `':'`), so make sure the values cannot contain it.

See [`examples/revocation.mts`](https://github.com/onurege3467/webToken/blob/main/examples/revocation.mts) for a runnable version.

Storage details, TTLs and production advice for each store: [Revocation stores](Revocation-Stores).
