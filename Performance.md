# Performance

`npm run benchmark` on Node 26.4, one core, with a 5-field payload:

| Operation | ops/s |
|---|---:|
| `sign` secret (AES-256-GCM) | 233,495 |
| `verify` secret (AES-256-GCM) | 269,871 |
| `sign` Ed25519 | 61,023 |
| `verify` Ed25519 | 27,474 |
| `verify` Ed25519, protobuf format | 27,721 |
| `inspect` | 672,222 |
| `sign` ML-DSA-65 | 2,612 |
| `verify` ML-DSA-65 | 13,722 |

Every cryptographic primitive is native `node:crypto`. Each key prepares its `KeyObject` once and reuses it, which made encrypted tokens about three times faster in 1.1 (from ~89k/~94k ops/s). Ed25519 and ML-DSA-65 already run at the speed of `node:crypto` itself. With a revocation store, all lookups for one token run at the same time: one Redis round trip instead of up to five.
