# Sessions and refresh tokens

`createSessions` gives you short-lived access tokens and long-lived refresh tokens, with rotation and reuse detection built in.

```ts
import { createSessions, SQLiteStore, keys } from 'sealtok'

const sessions = createSessions({
  key: keys.secret(process.env.SEALTOK_SECRET!),
  store: new SQLiteStore({ database: './sessions.db' }),
  accessTtl: '15m',   // default
  refreshTtl: '30d',  // default
})

const { access, refresh, sessionId } = await sessions.issue({ userId: 42 }, { subject: 'user-42' })
const user = await sessions.verify(access)          // { userId: 42, sid: sessionId }
const next = await sessions.refresh(refresh)        // a new pair; the old refresh token is now spent
await sessions.revoke(sessionId)                    // log this session out everywhere
```

- **Each refresh token works once.** `refresh()` marks it used in the store with one atomic step (`INSERT OR IGNORE` in SQLite, `SET NX` in Redis), so two requests racing with the same token cannot both win.
- **Reuse means theft.** If a spent refresh token comes back, `refresh()` throws `TokenReusedError` (`TOKEN_REUSED`) and revokes the whole session: the attacker and the real user are both logged out, and the user signs in again.
- **Tokens cannot be swapped.** Refresh tokens carry their own audience. `verify` and the middleware refuse them unless you ask for that audience, so a refresh token never works as an access token, and the other way round.
- **Revoking a user ends their refreshes too.** `revokeAllForUser` (and composite revocations) are checked on refresh, not only on access tokens.
- `sid` is managed for you: a payload with `sid`, `sessionId`, `session_id` or `session` is refused by `issue()`. `refreshTtl` may not exceed the store's `sessionRevocationTtl` (30 days by default), so a revoked session cannot outlive its marker.
- Access tokens carry `sid`, so the normal revocation check (`verify(token, key, { revocationStore })`, or the middleware) also sees a revoked session.
- `verifyKey` takes a key list for [rotation](Recipes#key-rotation). With an Ed25519 or ML-DSA key, the public key is used to verify by default.

Use SQLite or Redis when more than one process handles refreshes; `MemoryStore` only sees its own process.
