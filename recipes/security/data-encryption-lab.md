# Recipe: Data Encryption/Decryption Lab

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `encryption`, `aes`, `rsa`, `crypto`, `education`
> **Colab Advantage:** 🔒 Sandboxed — safe to experiment with crypto without key exposure

## 🎯 Goal
Learn and implement **encryption algorithms** — AES, RSA, hashing, digital signatures — with practical examples and security best practices.

## 📝 Prompt Template
```
Using Colab MCP, create a cryptography lab notebook.
1. Hashing: MD5, SHA-256, bcrypt — compare speed and security
2. Symmetric: AES encryption/decryption (CBC, GCM modes)
3. Asymmetric: RSA key generation, encrypt/decrypt, sign/verify
4. File Encryption: Encrypt/decrypt files with Fernet
5. Password Hashing: bcrypt/argon2 with salt, verify workflow
6. Comparison: Algorithm strengths, use cases, performance benchmarks
7. Best Practices: Key management, common mistakes, OWASP guidelines
```

## 💻 Key Output
```python
from cryptography.fernet import Fernet
key = Fernet.generate_key()
cipher = Fernet(key)
encrypted = cipher.encrypt(b"sensitive data")
# AES-256-GCM: Encrypt 1MB in 0.8ms | Decrypt: 0.7ms
# RSA-2048: Key gen 0.2s | Encrypt 0.1ms | Decrypt 2.3ms
# bcrypt: Hash password in 0.3s (cost factor 12)
```

## 🔗 Related: [JWT Debugger](jwt-debugger.md) · [PII Detector](pii-detector.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
