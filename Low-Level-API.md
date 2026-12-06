# Low-level API

`sign`/`verify` cover almost every use. The crypto primitives are also exported for advanced cases, such as encrypting a value that is not a token or interoperating with another system. They work on raw `Buffer`s and **do not** add expiry, an algorithm binding or a header. If you use them, you are responsible for those.

```ts
import { AES256GCM, Ed25519, MLDSA65, VERSION } from 'sealtok'
```

## AES256GCM

```ts
const key = await AES256GCM.generateKey()                       // 32 random bytes
const sealed = await AES256GCM.encrypt(plaintext, key, aad?)    // iv(12) ‖ ciphertext ‖ tag(16)
const opened = await AES256GCM.decrypt(sealed, key, aad?)       // throws if tampered or wrong key/aad
const derived = await AES256GCM.deriveKey(password, salt, iterations = 600_000)  // PBKDF2-SHA256
```

- The key must be exactly 32 bytes.
- A fresh random IV is used for every call. Never reuse the output of one call as input to another.
- `deriveKey` is for passwords typed by people. For a token key from a password, prefer `keys.fromPassword` (scrypt). For random secrets read from the environment, `keys.secret(string)` (HKDF) is enough.

## Ed25519

```ts
const { privateKey, publicKey } = await Ed25519.generateKeyPair()   // 32-byte raw keys
const sig = await Ed25519.sign(data, privateKey)                     // 64 bytes
const ok = await Ed25519.verify(data, sig, publicKey)                // boolean, never throws on a bad signature
const pub = Ed25519.getPublicKeyFromPrivate(privateKey)
```

## MLDSA65

```ts
MLDSA65.isSupported()                                                // false on Node < 24.7
const { privateKey, publicKey } = await MLDSA65.generateKeyPair()   // 32-byte seed, 1,952-byte public key
const sig = await MLDSA65.sign(data, privateKey)                     // 3,309 bytes
const ok = await MLDSA65.verify(data, sig, publicKey)
const pub = MLDSA65.getPublicKeyFromPrivate(privateKey)
```

The private key is the 32-byte FIPS 204 seed, the most compact form. Keys are converted to native `KeyObject`s internally.

## Converting between the two APIs

`keys.*` objects wrap the same raw bytes:

```ts
const { privateKey } = await keys.pair()
privateKey.bytes          // Buffer that Ed25519.sign accepts

const raw = await Ed25519.generateKeyPair()
const pk = keys.import('stk_ed_sk_' + raw.privateKey.toString('base64url'))
```

## `VERSION`

The package version as a string (`'1.2.0'`).
