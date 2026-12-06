# Edge and browsers

`sealtok/web` runs on WebCrypto alone, with no Node APIs: Cloudflare Workers, Vercel Edge, Deno, Bun and browsers. It writes the same tokens as the Node entry, so you can sign on one side and verify on the other.

```ts
import { sign, verify, keys } from 'sealtok/web'

const key = await keys.import(env.SEALTOK_KEY)   // a string from keys.export(), Node or web
const user = await verify(request.headers.get('authorization')!.slice(7), key)
```

Differences from the Node entry:

- Key functions are async (`await keys.secret(str)`, `await keys.import(str)`), because WebCrypto is.
- Secret keys and Ed25519 only. ML-DSA-65 needs the Node entry.
- Binary format only (the default). Revocation stores, sessions and the middleware stay on Node.

`keys.secret(str)` derives the same key from the same string on both sides.
