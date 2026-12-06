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
| `revokeToken(token, reason?, verifyOptions?)` | that one token | a `jti` claim |
| `revokeTokenFlexible(token, identifierConfig?, reason?, verifyOptions?)` | token, user, session or composite key, whichever the token yields | any identifier |
| `revokeUser(userId, reason?)` | every token of that user issued up to now; tokens issued later stay valid | |
| `unrevokeUser(userId)` | undoes `revokeUser` | |
| `revokeSession(sessionId, reason?)` | every token of that session | |

Other methods: `isRevoked(jti)`, `isUserRevoked(userId, iat?)`, `isSessionRevoked(sessionId)`, `getRevokedTokensForUser(userId)`, `checkRevoked(decodedToken)`, `cleanup()`, `startAutoCleanup(ms?)`, `stopAutoCleanup()`, `disconnect()`, `getStore()`, `extractIdentifiers(payload, config?)`. `createRevocationManager(store, options?)` is a shortcut for the constructor.

> **Only verified tokens are revoked.** Pass the result of `verify(token, key, { complete: true })`, or a string plus verify options (`{ secret }` or `{ publicKey }`), which is verified first. A string without options throws, so a client cannot choose which jti, user or session is revoked by sending a forged token to your logout endpoint.

`revokeUser` records the time it was called and rejects tokens whose `iat` is not later than that, so a user who logs in again gets working tokens. Tokens without `iat` are always rejected while the revocation stands. `verify` checks the jti, user, session and composite revocations at the same time.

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
| `sessionRevocationTtl` | `2592000` (30 days) | How long a `revokeUser` or `revokeSession` lasts in every store. Make it at least your longest token lifetime. |
| `autoCleanupInterval` | `60000` ms | How often expired entries are pruned. `0` turns it off. |
| `keyPrefix` | `'webtoken:revoke:'` | Redis key prefix. |
| `identifierConfig` | default chain | How identifiers are read from tokens (see below). |
| `debug` | `false` | Log store operations to the console. |

Call `await store.disconnect()` on shutdown so SQLite and Redis connections and cleanup timers do not keep the process alive. A Redis client or SQLite connection you passed in yourself is left open.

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
