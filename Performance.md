# Performance

`npm run benchmark` on Node 26.4 (10-core machine), one call at a time on one core (`threads: false`), with a 5-field payload:

| Operation | ops/s |
|---|---:|
| `sign` secret (AES-256-GCM) | 227,104 |
| `verify` secret (AES-256-GCM) | 261,649 |
| `sign` Ed25519 | 60,350 |
| `verify` Ed25519 | 27,344 |
| `verify` Ed25519, protobuf format | 27,801 |
| `inspect` | 663,461 |
| `sign` ML-DSA-65 | 2,563 |
| `verify` ML-DSA-65 | 13,634 |

Every cryptographic primitive is native `node:crypto`. Each key prepares its `KeyObject` once and reuses it, which made encrypted tokens about three times faster in 1.1 (from ~89k/~94k ops/s). Ed25519 and ML-DSA-65 already run at the speed of `node:crypto` itself on one core.

## Compared with JWT libraries

Same machine (Node 26.4), same 5-field payload, one call at a time on one core, sealtok 1.2.1, `jose` 6.3.0, `jsonwebtoken` 9.0.3:

| Token | Library | sign ops/s | verify ops/s | Length |
|---|---|---:|---:|---:|
| Secret key, **encrypted** | **sealtok** | **251k** | **257k** | **245** |
| | `jose` (JWE `dir` + `A256GCM`) | 37k | 46k | 299 |
| Secret key, signed only (payload readable) | `jsonwebtoken` (HS256) | 53k | 56k | 299 |
| | `jose` (HS256) | 49k | 55k | 299 |
| Ed25519, signed | **sealtok** | **63k** | **28k** | **294** |
| | `jose` (EdDSA) | 35k | 20k | 326 |

An encrypted sealtok token is about 5× faster to make and check than a signed-only HS256 JWT. The script is `benchmarks/compare.mjs` in the repository.

## Using several cores

Since 1.2, Ed25519 and ML-DSA-65 `sign` and `verify` run on Node's thread pool, so concurrent calls spread over several cores and never block the event loop. With 64 calls in flight (10-core machine):

| Operation | one thread (`threads: false`) | thread pool, 4 threads | `UV_THREADPOOL_SIZE=10` |
|---|---:|---:|---:|
| `sign` Ed25519 | 60k | 211k | 221k |
| `verify` Ed25519 | 27k | 100k | 122k |
| `sign` ML-DSA-65 | 2.6k | 9.3k | 13.7k |
| `verify` ML-DSA-65 | 14k | 48k | 67k |

A lone Ed25519 call is about 30% slower, because handing it to a thread costs a few microseconds. For the lowest single-call latency, call `configure({ threads: false })` once at startup. Set `UV_THREADPOOL_SIZE` (before Node starts) to your core count to use them all. AES-256-GCM always runs on the calling thread; to spread it over every core, run one process per core (`node:cluster`, PM2).

 With a revocation store, all lookups for one token run at the same time: one Redis round trip instead of up to five.
