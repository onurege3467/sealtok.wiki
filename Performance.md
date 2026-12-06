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

Every cryptographic primitive is native `node:crypto`. Each key prepares its `KeyObject` once and reuses it, which made encrypted tokens about three times faster in 1.1 (from ~89k/~94k ops/s). Ed25519 and ML-DSA-65 already run at the speed of `node:crypto` itself on one core.

## Using several cores

Since 1.2, Ed25519 and ML-DSA-65 `sign` and `verify` run on Node's thread pool, so concurrent calls spread over several cores and never block the event loop. With 64 calls in flight (10-core machine):

| Operation | one thread (`threads: false`) | thread pool, 4 threads | `UV_THREADPOOL_SIZE=10` |
|---|---:|---:|---:|
| `sign` Ed25519 | 64k | 208k | 265k |
| `verify` Ed25519 | 28k | 96k | 130k |
| `sign` ML-DSA-65 | 2.7k | 9.3k | 14.2k |
| `verify` ML-DSA-65 | 14k | 47k | 72k |

A lone Ed25519 call is about 30% slower, because handing it to a thread costs a few microseconds. For the lowest single-call latency, call `configure({ threads: false })` once at startup. Set `UV_THREADPOOL_SIZE` (before Node starts) to your core count to use them all. AES-256-GCM always runs on the calling thread; to spread it over every core, run one process per core (`node:cluster`, PM2).

 With a revocation store, all lookups for one token run at the same time: one Redis round trip instead of up to five.
