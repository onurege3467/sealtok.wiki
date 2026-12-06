# Token format

This page describes the bytes of a sealtok token. You do not need it to use the library. It is for auditors, for people writing another implementation, and for debugging.

## Overall shape

A token is two base64url strings (RFC 4648 §5, without padding) joined by a single `.`:

```
encrypted (v1.local, v2.local):   B64(header) "." B64(iv ‖ ciphertext ‖ tag)
signed    (v1.public, v3.public): B64(header ‖ body) "." B64(signature)
```

Before decoding, `verify` rejects a token longer than `maxTokenLength` (262,144 characters by default) or one that does not have exactly two parts.

## Header (3 bytes)

| Byte | Meaning | Values |
|---|---|---|
| 0 | version | `0x01` v1 · `0x02` v2 · `0x03` v3 |
| 1 | purpose | `0x01` local (encrypted) · `0x02` public (signed) |
| 2 | body format | `0x01` binary · `0x02` protobuf |

Any other value is rejected. Version and purpose together name the algorithm:

| Algorithm | Crypto | Key |
|---|---|---|
| `v1.local` | AES-256-GCM | 32-byte secret. Accepted on verify and never produced by `sign` (legacy label) |
| `v2.local` | AES-256-GCM | 32-byte secret. Produced by `sign` with `keys.secret()` |
| `v1.public` | Ed25519 | 32-byte private key / 32-byte public key |
| `v3.public` | ML-DSA-65 (FIPS 204) | 32-byte seed / 1,952-byte public key |

`verify` reads the header first and compares the algorithm with the key it was given. A secret key accepts only `v1.local` and `v2.local`, an Ed25519 public key only `v1.public`, and an ML-DSA public key only `v3.public`. Anything else fails with `AlgorithmMismatchError` before any cryptography runs.

## Encrypted tokens

```
part 1 = header                       (exactly 3 bytes)
part 2 = iv (12) ‖ ciphertext ‖ tag (16)
```

- AES-256-GCM with a random 96-bit IV from `crypto.randomBytes` for every token.
- **AAD = the 3 header bytes.** Changing the header makes decryption fail.
- The plaintext is the body described under "Body" below. After decrypting, the inner header must equal the outer header.
- If part 1 is longer than 3 bytes the token is rejected.

## Signed tokens

```
part 1 = header (3) ‖ body
part 2 = signature                     (Ed25519: 64 bytes · ML-DSA-65: 3,309 bytes)
```

The signature covers all of part 1, both header and body. The body is plain, so anyone can read the claims; this is what `inspect()` does.

## Body

The body holds the header again and the claims, in one of two encodings. In the `binary` format the body starts with `uint16 BE header length` (always `00 03`), then the 3 header bytes, then the claims. After decoding, this inner header must equal the outer header. The claims are:

| Claim | Type | Notes |
|---|---|---|
| `iss` | string | issuer |
| `sub` | string | subject |
| `aud` | string or string[] | an array is joined with `\0` and split again when read |
| `exp` | uint32 (unix seconds) | always set by `sign` |
| `nbf` | uint32 | optional |
| `iat` | uint32 | always set by `sign` |
| `jti` | string | optional |
| `data` | JSON string | your payload, `JSON.stringify`-ed |

Strings are UTF-8.

### `binary` (format `0x01`)

After the inner header, a sequence of tag-length-value records ending with an end marker:

```
[marker: 1 byte] [length: uint16 big-endian] [value: length bytes] … [0x00]
```

A value of 65,535 bytes or more uses an escape: the length field is `0xFFFF` and a `uint32` big-endian length follows.

```
[marker] [0xFFFF] [length: uint32 big-endian] [value]
```

| Marker | Claim | Value |
|---|---|---|
| `0x01` | iss | UTF-8 |
| `0x02` | sub | UTF-8 |
| `0x03` | aud | UTF-8, joined with `\0` |
| `0x04` | exp | uint32 BE (length is always 4) |
| `0x05` | nbf | uint32 BE |
| `0x06` | iat | uint32 BE |
| `0x07` | jti | UTF-8 |
| `0x08` | data | UTF-8 JSON |
| `0x00` | end | none |

Since 1.1 there is no 64 KB limit per value. Tokens with values under 65,535 bytes are encoded exactly as in 1.0. The decoder checks every length against the remaining buffer and always advances, so it finishes in linear time.

### `protobuf` (format `0x02`)

A small built-in protobuf codec. It does not need `protobufjs`. The body is:

```
varint(headerLen) header-message varint(payloadLen) payload-message
```

| Message | Field | Number | Wire type |
|---|---|---|---|
| header | version | 1 | varint |
| header | purpose | 2 | varint |
| header | format | 3 | varint |
| payload | iss | 1 | length-delimited |
| payload | sub | 2 | length-delimited |
| payload | aud | 3 | length-delimited |
| payload | exp | 4 | varint |
| payload | nbf | 5 | varint |
| payload | iat | 6 | varint |
| payload | jti | 7 | length-delimited |
| payload | data | 8 | length-delimited (JSON) |

Varints are decoded as unsigned and capped at 5 bytes. Every length is checked against the buffer. Unknown fields with wire type 0 or 2 are skipped, and any other wire type is rejected. Values have no per-field size limit.

## Example

`sign({ a: 1 }, ed25519PrivateKey)` produces a part 1 that starts like this:

```
01 02 01                     header: v1, public, binary
00 03 01 02 01               inner header length (3) and the header again
04 00 04 xx xx xx xx         exp
06 00 04 xx xx xx xx         iat
08 00 07 7b 22 61 22 3a 31 7d   data = {"a":1}
00                           end
```

Run `inspect(token).raw` or decode part 1 with `Buffer.from(part, 'base64url')` to look at a real token.

The decoder checks every field length, varint and tag against the remaining buffer and rejects a truncated or malformed body.
