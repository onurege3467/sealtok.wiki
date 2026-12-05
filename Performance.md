# Performance

`npm run benchmark` on Node 26.4, one core, with a 5-field payload:

| Operation | ops/s |
|---|---:|
| `sign` secret (AES-256-GCM) | 88,626 |
| `verify` secret (AES-256-GCM) | 93,982 |
| `sign` Ed25519 | 62,035 |
| `verify` Ed25519 | 27,231 |
| `verify` Ed25519, protobuf format | 27,225 |
| `inspect` | 730,633 |
| `sign` ML-DSA-65 | 2,605 |
| `verify` ML-DSA-65 | 13,013 |

Every cryptographic primitive is native `node:crypto`. The cost of the token format itself is small compared with the cryptography.
