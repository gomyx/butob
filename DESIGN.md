# How butob is built

Covers header typ for JSON Web Tokens. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret, so this case is handled explicitly.
