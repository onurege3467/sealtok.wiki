# Choosing a key type

|                     | `keys.secret()` | `keys.pair()` | `keys.pair('pq')` |
|---------------------|-----------------|---------------|-------------------|
| Algorithm           | AES-256-GCM (`v2.local`) | Ed25519 (`v1.public`) | ML-DSA-65 (`v3.public`) |
| Who can create tokens | anyone with the key | private-key holder | private-key holder |
| Who can verify      | anyone with the key | anyone with the public key | anyone with the public key |
| Payload hidden      | ✅ encrypted | ❌ readable by anyone | ❌ readable by anyone |
| Quantum-safe        | ✅ | ❌ | ✅ |
| Token size (sample payload) | ~245 chars | ~295 chars | ~4.6 KB |
| Verify ops/s (Node 26; one core → 64 in flight) | ~260k | ~27k → ~100k | ~14k → ~48k |
| Node.js             | ≥ 20 | ≥ 20 | ≥ 24.7 |

How to pick:

- **One service issues and checks its own tokens** (sessions, API keys, password-reset links): use `secret`.
- **Other services must verify tokens but must not be able to create them** (microservices, a public API gateway): use `pair()`.
- **Signatures must stay unforgeable against future quantum computers** (long-lived tokens, regulated environments): use `pair('pq')`.
