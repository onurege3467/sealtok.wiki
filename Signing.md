# Signing

```ts
const token = await sign(payload, key, options?)
```

`payload` is any JSON-serializable object. It is stored in the token as `data` and returned by `verify`. `key` is a `SecretKey` or a `PrivateKey`.

| Option | Type | Default | Effect |
|---|---|---|---|
| `expiresIn` | `string \| number` | `'1h'` | Sets `exp`. A string with a unit (`'30s'`, `'15m'`, `'12h'`, `'7d'`, `'2w'`, `'1y'`) or a number of **milliseconds**. |
| `notBefore` | `string \| number` | none | Sets `nbf` relative to now. The token is rejected until then. |
| `issuer` | `string` | none | Sets `iss`. |
| `audience` | `string \| string[]` | none | Sets `aud`. Values must be non-empty and must not contain `\0`. |
| `subject` | `string` | none | Sets `sub`. |
| `jti` | `string \| () => string` | none | Sets the token ID. **Required if you want to revoke individual tokens.** |
| `format` | `'binary' \| 'protobuf'` | `'binary'` | How claims are encoded. `binary` is the default and slightly smaller. Both carry payloads of any size up to `maxTokenLength`. |
| `maxTokenLength` | `number` (chars) | `262144` | Refuse to create a longer token. Matches the `verify` default. |

`iat` (issued at) is always set. Time units are case-insensitive. A number is always milliseconds: `expiresIn: 60` means 60 ms, not 60 seconds.

```ts
await sign({ role: 'admin' }, key, {
  expiresIn: '15m',
  issuer: 'auth.example.com',
  audience: ['api', 'admin'],
  subject: 'user-42',
  jti: () => crypto.randomUUID(),
})
```
