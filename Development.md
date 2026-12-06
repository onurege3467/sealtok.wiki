# Development

```bash
npm test             # vitest, 1,300+ tests: every key kind × format × payload, tampering, time claims, fuzzed decoders, stores
npx tsc --noEmit     # type check
npm run benchmark    # ops/s on this machine
npm run build        # dist/ (ESM + CJS)
```

The repository has no CI, so run these before you merge.
