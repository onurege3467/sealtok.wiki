# Inspecting

```ts
const { header, payload } = inspect(token)
```

`inspect` reads a **signed** token's claims without checking the signature. Use it for logging, debugging, or to pick a key by `iss` before you verify. **Never base a decision on what it returns.** Anyone can create a token that `inspect` accepts.

Encrypted tokens cannot be inspected; `inspect` throws `InvalidTokenError`. A malformed token also throws `InvalidTokenError` after work that grows linearly with its size.
