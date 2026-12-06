# Security model

What sealtok guarantees:

- **Authenticity.** Nobody without the key can create a token that `verify` accepts or change one byte of an existing token.
- **Confidentiality** of encrypted tokens. Nobody without the secret can read their payload.
- **Algorithm binding.** The key type decides the algorithm. Algorithm-swap and `none` attacks do not apply.
- **No key material in tokens.** Keys never travel inside a token.
- **Bounded work on untrusted input.** Oversized tokens (> 256 KB by default) are rejected before decoding, and decoders never loop or recurse without bound.
- **Strict time claims.** Tokens without `exp` are rejected by default.
- **Key hygiene.** String secrets must be at least 32 characters and are expanded with HKDF-SHA256; passwords go through `keys.fromPassword` (scrypt). Keys are frozen objects and their bytes cannot be changed from outside.

What it does not do:

- **Hide signed payloads.** Anyone holding a `v1.public` or `v3.public` token can read its claims. Use a secret key for private data.
- **Prevent replay** inside the validity window. Keep `expiresIn` short and use revocation where it matters.
- **Store keys safely for you.** Keep them in a secret manager, and rotate them by verifying with the old and new key during the switch.
- **Make plain `inspect()` output trustworthy.** It is unverified.

AES-256-GCM is considered quantum-resistant (Grover's algorithm only halves its effective strength). Ed25519 is not. Use `keys.pair('pq')` when signatures must be too.

The project went through a full security audit in December 2026. Every finding is fixed and has a regression test in [`tests/audit-regressions.test.ts`](https://github.com/onurege3467/webToken/blob/main/tests/audit-regressions.test.ts). Report vulnerabilities privately through GitHub's security advisories for this repository.
