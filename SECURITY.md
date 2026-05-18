# Security Policy

## Reporting a Vulnerability

Please report suspected security vulnerabilities privately using the GitHub
Security Advisory ("Report a vulnerability") feature on the
[apicurio-common-ui-components](https://github.com/Apicurio/apicurio-common-ui-components)
repository. Please do not open a public issue for security reports.

## Cryptographic Posture

`@apicurio/common-ui-components` is a browser-side React/TypeScript UI component
library. It performs **no cryptographic operations of its own**. The only
randomness it generates is an opaque, non-secret session-correlation identifier
via the CSPRNG-backed Web Crypto `crypto.randomUUID()`.

Transport security (TLS) is entirely the responsibility of the host browser and
is not configured by this library.

## Post-Quantum Cryptography (PQC) Readiness

This library contains **no quantum-vulnerable algorithms** in its own source or
configuration. There are no hardcoded algorithm or protocol-version strings, and
no key exchange, key encapsulation, or bulk encryption performed here, so there
is no harvest-now-decrypt-later exposure originating in this codebase.

The library's only post-quantum-relevant exposure is **inherited, not local**:

- The optional OIDC authentication path (`lib/auth/useAuth.ts`) delegates all
  token handling to the [`oidc-client-ts`](https://github.com/authts/oidc-client-ts)
  peer dependency.
- OIDC ID-token **signature verification** is performed inside `oidc-client-ts`
  using whatever algorithm the identity provider signs with — in practice RS256
  (RSA-2048) or ES256 (ECDSA P-256). Both are broken by Shor's algorithm on a
  future cryptographically relevant quantum computer (CRQC). The realistic
  quantum risk for OIDC is token/assertion forgery at attack time, not
  retrospective decryption of short-lived, TLS-protected tokens.

**The strength of OIDC token signatures is determined by the identity provider
and by `oidc-client-ts`, not by this library.** Adopting PQC for this path is
gated on upstream support that does not yet exist:

1. IETF / OpenID standardization of PQC and hybrid JOSE signature algorithms,
2. `oidc-client-ts` implementing PQC / hybrid signature verification,
3. the W3C Web Crypto API exposing ML-DSA (FIPS 204) verification in browsers,
   and
4. identity providers issuing PQC-signed tokens.

No source change in this repository can close this gap today. To preserve
crypto-agility, `oidc-client-ts` is intentionally kept as a **peer dependency**
(`package.json`), so consuming applications retain full control over its version
and can adopt a PQC-capable release as soon as one ships. Maintainers should
monitor `oidc-client-ts` and the W3C Web Crypto API for ML-DSA / hybrid
signature support and update the peer dependency range when available.

_Last reviewed: 2026-05-18._
