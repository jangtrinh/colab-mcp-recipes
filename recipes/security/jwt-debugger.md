# Recipe: JWT Token Debugger

> **Difficulty:** 🟢 Beginner · **Time:** ~5 min · **Tags:** `jwt`, `auth`, `debugging`, `security`
> **Colab Advantage:** 🔒 Sandboxed — safely decode tokens without exposing secrets locally

## 🎯 Goal
**Debug and validate JWT tokens** — decode headers/payloads, verify signatures, check expiration, and test auth flows.

## 📝 Prompt Template
```
Using Colab MCP, create a JWT debugger notebook.
1. Decode: Parse JWT into header, payload, signature (no secret needed)
2. Inspect: Display claims (iss, sub, exp, iat, custom claims)
3. Validate: Check expiration, issuer, audience
4. Generate: Create test JWTs with custom claims and expiry
5. Compare: Side-by-side comparison of two tokens
6. Security: Common JWT vulnerabilities (alg: none, weak secret, etc.)
```

## 💻 Key Output
```python
import jwt
token = "eyJhbGciOiJIUzI1NiIs..."
decoded = jwt.decode(token, options={"verify_signature": False})
# Header: {"alg": "HS256", "typ": "JWT"}
# Payload: {"sub": "user_42", "role": "admin", "exp": 1710892800}
# Status: ⚠️ EXPIRED (expired 3 days ago)
```

## 🔗 Related: [PII Detector](pii-detector.md) · [Data Encryption Lab](data-encryption-lab.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
