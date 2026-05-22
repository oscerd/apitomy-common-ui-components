# PQC Remediation Summary: apitomy-common-ui-components

_Applied on 2026-05-22, based on `PQC_READINESS_REPORT.md`._

## Scope

This remediation applied **only** the items the report lists under
**Migration Roadmap → Phase 1: Can Do Now** and **Priority: High** recommended
changes that have **no external blocker**. Items marked _Requires
Library/Runtime Updates_ (Phase 2) or _Blocked on External Standards_ (Phase 3)
were intentionally left untouched, per the remediation rules.

## Outcome at a glance

- **PQC code changes applied: 0.** This is a browser-side React UI component
  library that implements **no cryptography of its own**. A full sweep of the
  ~55 TypeScript/JavaScript source files confirmed the report's finding of
  **zero hardcoded algorithm names, protocol-version strings (`"TLSv1.2"`,
  etc.), or cipher-suite lists** — there was nothing quantum-vulnerable to
  replace with a configurable/hybrid PQC equivalent.
- **Configuration changes applied: 1** — the only concrete item listed under
  Phase 1 (an optional, explicitly non-PQC toolchain-hygiene alignment).

## Changes Made

### 1. `.nvmrc` — align local Node version with CI (Node 20)

- **File:** `.nvmrc`
- **What changed:** `v16.17.1` → `20`
- **Why:** This is the single concrete item the report lists under
  **Phase 1: Can Do Now**. The repo's `.nvmrc` pinned Node **v16.17.1** while
  both CI workflows (`.github/workflows/verify.yaml:16` and
  `release.yaml:21`) build on **Node 20**. Aligning `.nvmrc` to `20` matches the
  CI runtime. (It is also factually necessary independent of CI: the project's
  build toolchain — `vite` 8 — requires Node ≥ 20, so the old v16 pin could not
  build the project locally via `nvm use`.)
- **Important caveat — this is NOT a PQC fix.** The report explicitly classifies
  this item as _"Optional hygiene, unrelated to PQC … it has no bearing on
  quantum readiness since runtime crypto is the browser's, not Node's."_ It was
  applied solely because it is the only actionable change listed under the
  Phase 1 section, it is minimal and reversible, and the report endorses it as
  "worth aligning." A reviewer who wants to keep the PR strictly PQC-scoped can
  drop this one-line change with no effect on quantum readiness.

## Skipped Items (with reasons)

### PQC-SIG-001 — OIDC token JWT signature validation (`lib/auth/useAuth.ts:190`, `:278`, `:351`)

- **Status in report:** Quantum-Vulnerable (Medium). Listed under
  **Phase 2: Requires Library/Runtime Updates** and **Phase 3: Blocked on
  External Standards**.
- **Reason skipped:**
  1. The remediation rules forbid attempting changes the report marks
     _Requires Library/Runtime Updates_ or _Blocked on External Standards_.
  2. There is **nothing in this repository to change.** The OIDC `UserManager`
     uses `response_type: "code"` (an OAuth flow type, not a crypto algorithm).
     The JWT signature algorithm (RS256 / ES256) is dictated by the **identity
     provider's JWKS** and verified by the **browser's Web Crypto API** — it is
     never hardcoded in this source. The client already exhibits good
     crypto-agility by delegation: it will adopt a PQC JWS algorithm (ML-DSA /
     FIPS 204 or a hybrid) automatically once the IdP, `oidc-client-ts`, and the
     browser support it. No source edit can advance this today.
- **Blockers:** Finalized IETF JOSE/JWT PQC `alg` standard (none exists yet);
  identity-provider PQC signing + JWKS support; browser Web Crypto PQC
  verification support.

### Priority: High (Harvest-Now-Decrypt-Later / key exchange)

- **Reason skipped:** The report states _"None in this repository."_ The
  HNDL-relevant protection — the TLS key exchange protecting tokens in transit —
  is provided by the **browser's TLS stack**, not by this code. There is no
  key-exchange, key-encapsulation, or data-encryption code here to migrate.

### `crypto.randomUUID()` (`lib/auth/useAuth.ts:40`)

- **Reason skipped:** Already quantum-safe. A CSPRNG used to mint an opaque
  redirect-state ID; random generation is unaffected by Shor's algorithm and
  Grover gives only an irrelevant quadratic speedup. No action needed (report:
  Priority Low — "No change needed").

## Verification

- Re-scanned all non-`node_modules`/`dist` source for crypto and
  protocol-version indicators (`TLSv*`, `ciphers`, `RS256`/`ES256`, `ECDSA`,
  `crypto.subtle`, `createCipher`, `md5`/`sha1`, etc.). The only matches were
  inside `PQC_READINESS_REPORT.md` itself — **no actionable hardcoded crypto in
  the source.**
- `PQC_READINESS_REPORT.md` and `pqc-findings.json` were **not modified**.
- No source/logic files were changed; the sole edit is the one-line `.nvmrc`
  toolchain alignment above.
