# FAQ

**Is this a JWT library?** No. The format is not JWT and is not compatible with JWT tools. The design follows PASETO's idea of one algorithm per version, with a smaller binary encoding.

**Can a frontend read the token?** An encrypted token cannot be read without the secret, so a browser cannot read it. A signed token can be read by anyone, including a browser.

**Why is a number in `expiresIn` milliseconds?** For consistency with `setTimeout` and `Date`. Use strings such as `'15m'` to avoid mistakes.

**Does it work in browsers, Deno or Bun?** It targets Node.js and uses `node:crypto`. Bun and Deno's Node compatibility layer may work but are not tested.

**How large can a payload be?** With the default `binary` format, the JSON-encoded payload is limited to 65,535 bytes. With `format: 'protobuf'` the only limit is `maxTokenLength` on the verifying side (256 KB by default). Keep tokens small anyway: they travel with every request.

**Do I need `protobufjs`?** No. The protobuf format has its own small built-in codec. The peer dependency entry is left over and will be removed.

**What about Edge runtimes?** Not supported yet, because they lack `node:crypto`.
