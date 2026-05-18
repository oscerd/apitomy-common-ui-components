# PQC Remediation Summary

_Applied 2026-05-18, based on `PQC_READINESS_REPORT.md`._

Scope applied: **Migration Roadmap → Phase 1 ("Can Do Now")** plus any **Priority: High**
recommended change with no external blocker. Per the report, Priority: High is
**"None applicable"**, so the actionable work was the three Phase 1 items (which
also cover the Priority: Medium "document the posture" and Priority: Low
"hygiene" recommendations). Phase 2 and Phase 3 were explicitly excluded by the
task rules and by the report's own blockers.

## Changes Made

### 1. Dropped the non-CSPRNG `Math.random()` fallback
- **File:** `lib/auth/useAuth.ts` — function `generateStateId()`
- **What changed:** Removed the legacy fallback
  `` return `${Date.now()}-${Math.random().toString(36).substring(2, 15)}`; ``
  and the surrounding `typeof crypto !== "undefined" && crypto.randomUUID`
  guard. The function now returns `crypto.randomUUID()` unconditionally, with an
  updated comment. No signature, export, or call-site change.
- **Why:** Phase 1 ("Optionally drop the `Math.random()` fallback — code
  hygiene") and Recommended Changes → Priority: Low. The report states
  `crypto.randomUUID()` is available in every secure-context browser/runtime
  this React 19 / Node 20 toolchain targets, making the fallback effectively
  dead code and a slightly weaker (non-CSPRNG) path. Removing it eliminates the
  weaker branch with no behavioral change in supported environments.

### 2. Documented the OIDC / cryptographic / PQC posture (new `SECURITY.md`)
- **File:** `SECURITY.md` (created — none existed)
- **What changed:** Added a security policy documenting that the library
  performs no cryptography of its own; that OIDC ID-token signature verification
  is delegated to the `oidc-client-ts` peer dependency and the identity
  provider; that the strength of those signatures (RS256/ES256 today) is
  determined upstream, not by this library; and that PQC adoption for this path
  is gated on external standards/implementations (IETF/OpenID JOSE PQC specs,
  `oidc-client-ts`, W3C Web Crypto ML-DSA, IdPs). Also records that
  `oidc-client-ts` is intentionally kept as a peer dependency for crypto
  agility.
- **Why:** Phase 1 ("Add documentation of the OIDC quantum-readiness posture —
  no functional change") and Recommended Changes → Priority: Medium ("Document
  the inherited posture … add a short note to `SECURITY.md`/`README`"). No
  functional change.

### 3. Added a README pointer to the security posture
- **File:** `README.md` — new short `## Security` section appended at end
- **What changed:** Added a brief paragraph stating the library performs no
  cryptography of its own and that OIDC token verification is delegated to
  `oidc-client-ts`/the IdP, linking to `SECURITY.md`.
- **Why:** Same Phase 1 / Priority: Medium documentation item. The report's
  stated purpose is to "set correct expectations for downstream consumers";
  consumers of this npm library primarily read the README, so a pointer there
  ensures the posture is discoverable. Minimal, additive, no functional change.

## Verified — No Change Required

### Keep `oidc-client-ts` as a peer dependency (Phase 1)
- The report's third Phase 1 item ("Keep `oidc-client-ts` as a peer dependency
  … already the case"). Confirmed: `package.json` lists
  `"oidc-client-ts": "~3"` under `peerDependencies`. No edit needed; the
  rationale is now also captured in `SECURITY.md`.

## Skipped Items and Reasons

- **Recommended Changes → Priority: High (Harvest-Now-Decrypt-Later):** Marked
  "None applicable" by the report — the library performs no key exchange, key
  encapsulation, or bulk encryption, so there is no recorded-traffic
  confidentiality exposure originating here. Nothing to apply.

- **Recommended Changes → Priority: Medium — "Track PQC support in the OIDC
  stack" (the monitoring half):** This is an ongoing process/monitoring
  recommendation, not a source change. The report explicitly states "No code
  change is possible or warranted today." The actionable documentation half was
  applied (items 2 and 3); the monitoring guidance is recorded in `SECURITY.md`
  for maintainers. No patch to apply.

- **Migration Roadmap → Phase 2 (Requires Library/Runtime Updates):** Excluded
  by task rules and blocked externally — no PQC-/hybrid-capable `oidc-client-ts`
  release exists, and it would additionally require a Node/browser runtime whose
  Web Crypto API exposes ML-DSA verification. Not actionable in this repository.

- **Migration Roadmap → Phase 3 (Blocked on External Standards):** Excluded by
  task rules and blocked externally — depends on IETF/OpenID PQC & hybrid JOSE
  signature standardization, `oidc-client-ts` implementing them, the W3C Web
  Crypto API exposing ML-DSA, and identity providers issuing PQC-signed tokens.
  None are under this project's control; no source change can close this gap
  today.

- **Replace hardcoded quantum-vulnerable algorithm / protocol-version
  strings (crypto-agility rule):** Not applicable. The report's "Hardcoded /
  Inflexible" section found none — there are no hardcoded algorithm strings,
  pinned TLS/protocol literals, or provider/cipher constants in source. The
  OIDC layer is already configuration-driven and the crypto-bearing library is
  a peer dependency, so there was nothing to make crypto-agile.

## Notes / Verification

- `lib/`, `src/` swept post-change: no remaining `Math.random()` usage.
- `npm run lint` / `npm run build` were **not** run: `node_modules` is not
  installed and dependency installation is outside the minimal-edit scope. The
  change is type-safe — `crypto.randomUUID()` returns `string` (matching the
  `generateStateId(): string` signature) and was already invoked in this same
  function, so no new type or lib resolution is introduced.
- `PQC_READINESS_REPORT.md` was not modified. `pqc-findings.json` was not
  present and was not created/modified. No git operations were performed.
