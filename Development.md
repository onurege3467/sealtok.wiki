# Development

```bash
npm test             # vitest, 1,300+ tests: every key kind × format × payload, tampering, time claims, fuzzed decoders, stores
npx tsc --noEmit     # type check
npm run benchmark    # ops/s on this machine
npm run build        # dist/ (ESM + CJS)
```

CI runs the type check, tests and build on Node 20, 22 and 24 for every pull request and every push to `main`.

## Releasing

```bash
npm version patch            # or minor / major; also updates VERSION in src/index.ts
git push --follow-tags
```

The `v*` tag starts the Release workflow. It checks that the tag, `package.json` and `VERSION` agree, runs the type check and tests, then publishes to npm through trusted publishing (OIDC). No npm token is stored anywhere, and every release carries a provenance attestation that links it to the commit it was built from.
