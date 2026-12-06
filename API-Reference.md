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

// Revocation
new MemoryStore(config?) / new SQLiteStore(config?) / new RedisStore(config?)
new RevocationManager({ store, identifierConfig?, debug? })
createRevocationManager(store, options?)

// Errors
SealtokError, InvalidTokenError, InvalidSignatureError, AlgorithmMismatchError,
TokenExpiredError, TokenNotBeforeError, TokenRevokedError

// Types
KeyKind, SecretKey, PrivateKey, PublicKey, SigningKey, VerifyingKey, AnyKey,
SignOptions, VerifyOptions, DecodedToken, TokenPayload, TokenHeader,
IdentifierConfig, CompositeKeyConfig, RevocationStore

// Low-level primitives
AES256GCM, Ed25519, MLDSA65
VERSION   // '1.2.0'
```

The [wiki](Home) documents each of these in full.
