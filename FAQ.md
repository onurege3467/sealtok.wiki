# FAQ

**Is this a JWT library?** No. The format is not JWT and is not compatible with JWT tools. The design follows PASETO's idea of one algorithm per version, with a smaller binary encoding.

**Can a frontend read the token?** An encrypted token cannot be read without the secret, so a browser cannot read it. A signed token can be read by anyone, including a browser.

**Is a number in `expiresIn` seconds or milliseconds?** Seconds, since 2.0, as in JWT: `expiresIn: 60` is one minute. In 1.x it was milliseconds, so check numeric values when you upgrade. Strings such as `'15m'` mean the same in both.

**Does it work in browsers, Deno or Bun?** It targets Node.js and uses `node:crypto`. Bun and Deno's Node compatibility layer may work but are not tested.

**How large can a payload be?** In either format the finished token may be at most `maxTokenLength` characters (256 KB by default). `sign` and `verify` share that default, so every token `sign` creates verifies with default options; that leaves about 190 KB for encoded claims. Keep tokens small anyway: they travel with every request.

**Do I need `protobufjs`?** No. The protobuf format has its own small built-in codec. The peer dependency entry is left over and will be removed.

**What about Edge runtimes?** Not supported yet, because they lack `node:crypto`.

**Why not just use JWT?** JWT lets the token name its own verification algorithm, which has caused `alg: none` and algorithm-confusion attacks; its claims are readable by anyone; and encrypting them (JWE) is a separate, slower spec. sealtok has no algorithm field (the key decides), encrypts secret-key tokens by default, produces smaller tokens, offers post-quantum signatures and is about 5× faster for secret-key tokens. Keep JWT when other systems require it. See [Performance](Performance) and [Migrating](Migrating).
