# Security Baseline

A leaked secret always blocks. Other missing controls are reported as review findings and listed in the PR; they block only if the project's `AGENTS.md` says so (write that outside the OPM block, which init may refresh).

1. **Secrets:** No tokens, credentials, or `.env` files committed. Secret scanning and push protection on.
2. **Dependencies:** Dependabot or Renovate for every ecosystem; Dependency Review on PRs.
3. **SAST:** CodeQL plus strict lint/typecheck gates in CI.
4. **Exceptions:** Each deferred CVE needs rationale, compensating controls, owner, and expiry.
