# Performance

`npm run benchmark` on Node 26.4 (10-core machine), one call at a time on one core (`threads: false`), with a 5-field payload:

| Operation | ops/s |
|---|---:|
| `sign` secret (AES-256-GCM) | 308,172 |
| `verify` secret (AES-256-GCM) | 364,394 |
| `sign` Ed25519 | 61,530 |
| `verify` Ed25519 | 27,636 |
| `verify` Ed25519, protobuf format | 27,943 |
| `inspect` | 1,091,860 |
| `sign` ML-DSA-65 | 2,583 |
| `verify` ML-DSA-65 | 13,832 |

Every cryptographic primitive is native `node:crypto`. Each key prepares its `KeyObject` once and reuses it, which made encrypted tokens about three times faster in 1.1 (from ~89k/~94k ops/s); 1.3 added another third with an allocation-free binary codec and a pooled IV source. Ed25519 and ML-DSA-65 already run at the speed of `node:crypto` itself on one core.

## Compared with JWT libraries

Same machine (Node 26.4), same 5-field payload, one call at a time on one core, sealtok 1.3.0, `jose` 6.3.0, `jsonwebtoken` 9.0.3:

| Token | Library | sign ops/s | verify ops/s | Length |
|---|---|---:|---:|---:|
| Secret key, **encrypted** | **sealtok** | **375k** | **392k** | **245** |
| | `jose` (JWE `dir` + `A256GCM`) | 53k | 65k | 299 |
| Secret key, signed only (payload readable) | `jsonwebtoken` (HS256) | 70k | 55k | 299 |
| | `jose` (HS256) | 50k | 57k | 299 |
| Ed25519, signed | **sealtok** | **62k** | **27k** | **294** |
| | `jose` (EdDSA) | 36k | 19k | 326 |

An encrypted sealtok token is about 5× faster to make and 7× faster to check than a signed-only HS256 JWT. The script is `benchmarks/compare.mjs` in the repository.

## Using several cores

Since 1.2, Ed25519 and ML-DSA-65 `sign` and `verify` run on Node's thread pool, so concurrent calls spread over several cores and never block the event loop. With 64 calls in flight (10-core machine):

| Operation | one thread (`threads: false`) | thread pool, 4 threads | `UV_THREADPOOL_SIZE=10` |
|---|---:|---:|---:|
| `sign` Ed25519 | 62k | 205k | 221k |
| `verify` Ed25519 | 28k | 91k | 122k |
| `sign` ML-DSA-65 | 2.6k | 8.7k | 13.7k |
| `verify` ML-DSA-65 | 14k | 45k | 67k |

A lone Ed25519 call is about 30% slower, because handing it to a thread costs a few microseconds. For the lowest single-call latency, call `configure({ threads: false })` once at startup. Set `UV_THREADPOOL_SIZE` (before Node starts) to your core count to use them all. AES-256-GCM always runs on the calling thread; to spread it over every core, run one process per core (`node:cluster`, PM2).

 With a revocation store, all lookups for one token run at the same time: one Redis round trip instead of up to five.
