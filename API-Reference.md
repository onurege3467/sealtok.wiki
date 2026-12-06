# API reference

```ts
// Functions
sign<T>(payload: T, key: SecretKey | PrivateKey, options?: SignOptions): Promise<string>
verify<T>(token: string, key: SecretKey | PublicKey, options?: VerifyOptions): Promise<T>
verify<T>(token: string, key: SecretKey | PublicKey, options: VerifyOptions & { complete: true }): Promise<DecodedToken<T>>
inspect<T>(token: string): DecodedToken<T>

// Keys
keys.secret(from?: string | Buffer): SecretKey
keys.fromPassword(password: string, salt: string | Buffer, options?: { N?, r?, p? }): Promise<SecretKey>
keys.pair(kind?: 'ed25519' | 'pq'): Promise<{ privateKey: PrivateKey; publicKey: PublicKey }>
keys.publicOf(key: PrivateKey): PublicKey
keys.export(key: AnyKey): string
keys.import(str: string): AnyKey
configure(options: { threads?: boolean }): void   // threads: true by default
keys.toKeySet(publicKeys): { keys: string[] }
remoteKeys(url, { ttl?, minRefresh?, headers?, fetch? }): KeyProvider   // usable wherever a key is

// sealtok/middleware
expressAuth(key, options?)   fastifyAuth(key, options?)   koaAuth(key, options?)   honoAuth(key, options?)
withAuth(key, handler, options?)   authenticate(header, key, options?)   tokenFrom(header, options?)
AuthError, type AuthOptions

// Revocation
new MemoryStore(config?) / new SQLiteStore(config?) / new RedisStore(config?)
new RevocationManager({ store, identifierConfig?, debug? })
createRevocationManager(store, options?)

// Sessions
createSessions({ key, store, verifyKey?, accessTtl?, refreshTtl?, issuer?, audience? })

// Errors
SealtokError, InvalidTokenError, MalformedTokenError, ClaimError, InvalidSignatureError,
AlgorithmMismatchError, TokenExpiredError, TokenNotBeforeError, TokenRevokedError, TokenReusedError

// Types
KeyKind, SecretKey, PrivateKey, PublicKey, SigningKey, VerifyingKey, AnyKey,
SignOptions, VerifyOptions, DecodedToken, TokenPayload, TokenHeader,
IdentifierConfig, CompositeKeyConfig, RevocationStore

// sealtok/web: sign, verify, inspect, keys (async), same errors
// sealtok/advanced: AES256GCM, Ed25519, MLDSA65 (raw primitives)
VERSION   // '1.3.0'
```

The [wiki](Home) documents each of these in full.
