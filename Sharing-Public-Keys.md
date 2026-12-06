# Sharing public keys between services

One service signs; others verify with its public keys, fetched from a URL. Rotation then needs no redeploy of the verifiers.

```ts
// Issuer: serve the key set (newest first)
app.get('/.well-known/sealtok-keys', (req, res) => res.json(keys.toKeySet([currentPublic, previousPublic])))

// Verifiers: anywhere a key is accepted
const issuerKeys = remoteKeys('https://auth.example.com/.well-known/sealtok-keys')
const user = await verify(token, issuerKeys)
app.use(expressAuth(issuerKeys))
```

- The set is cached for `ttl` seconds (default 300). Concurrent first requests share one fetch.
- A token signed by a key not in the cache triggers one refetch, at most every `minRefresh` seconds (default 30), so a new key is picked up quickly while forged tokens cannot flood the endpoint.
- If the endpoint is down or slow (`timeout`, default 5 s), the last good set keeps working, and a failed request is not retried for `minRefresh` seconds. A healthy set is always refetched once `ttl` passes.
- Only `https://` URLs, and redirects are refused, so nobody on the network can swap the keys. `allowInsecure: true` permits `http://` for local development only.
- Only public keys are allowed in a set; `toKeySet` and `remoteKeys` both refuse anything else. Publishing an empty set (`toKeySet([])`) withdraws every key: nothing verifies until a new key appears.
- Options: `ttl`, `minRefresh`, `timeout`, `headers`, `fetch`, `allowInsecure`. `sealtok/web` has the same `remoteKeys` (Ed25519 keys).
