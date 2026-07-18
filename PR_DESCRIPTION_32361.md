# PR Description — Issue #32361: Handle govulncheck GO-2026-5932 noise on dev-v3

## Summary
This PR addresses recurring `govulncheck` failures caused by `GO-2026-5932` (`golang.org/x/crypto/openpgp`) in provenance signing code paths. The advisory has no fixed release (`Fixed in: N/A`), so dependency bump automation cannot resolve it.

Closes #32361.

## Problem
On the v3 line, `govulncheck` repeatedly fails for:
- `golang.org/x/crypto/openpgp` (module `golang.org/x/crypto`)
- advisory `GO-2026-5932`
- fixed version: not available

This creates persistent red checks on routine dependency PRs and makes it harder to distinguish real new vulnerabilities from known accepted risk.

## Root Cause
- Helm provenance implementation uses `x/crypto/openpgp` APIs in `pkg/provenance/sign.go`.
- The upstream package is deprecated/unmaintained and the vulnerability entry has no patch release.
- Dependabot/go module updates cannot clear this result because no newer safe version exists in the same module path.

## Proposed Resolution
Two-track approach:

1. **Near-term stabilization (this PR scope for v3 maintenance)**
   - Document and codify `GO-2026-5932` as an accepted, known-unfixable advisory for the v3 line.
   - Scope or suppress that specific advisory in `govulncheck` execution for `dev-v3` CI so checks are actionable again.
   - Keep all other `govulncheck` findings blocking/visible.

2. **Long-term remediation (follow-up)**
   - Migrate provenance implementation away from `golang.org/x/crypto/openpgp`.
   - Preferred candidate: `github.com/ProtonMail/go-crypto/openpgp` (or equivalent maintained replacement).
   - Validate API compatibility and wire-format behavior to avoid provenance verification regressions.

## Why this approach
- Prevents permanent CI noise on routine maintenance PRs.
- Maintains security visibility for all other vulnerabilities.
- Avoids rushed cryptography migration in a stable maintenance branch without full compatibility validation.

## Risk Assessment
- **Security risk**: Existing risk from deprecated `openpgp` remains until migration.
- **Operational risk**: Over-suppressing could hide unrelated advisories if suppression is too broad.
- **Mitigation**:
  - Suppress only `GO-2026-5932` on the v3 branch path.
  - Leave all other vulnerability checks unchanged.
  - Track migration in follow-up issue/PR.

## Testing Plan
- Run provenance package unit tests to ensure no behavioral drift from CI/config updates.
- Run project tests used in regular contributor flow for confidence:
  - `make test-unit`
  - targeted provenance tests as needed
- Run `govulncheck` and confirm:
  - `GO-2026-5932` handling matches the intended policy for v3
  - other vulnerabilities still fail the check as expected

## Manual Verification
1. Open a Go dependency PR against v3 maintenance line.
2. Confirm `govulncheck` no longer fails solely due to `GO-2026-5932`.
3. Confirm required checks remain unaffected.
4. Confirm newly introduced vulnerabilities still surface and fail appropriately.

## Rollout
- Apply policy only to v3 maintenance branch workflow.
- Keep `main` policy unchanged unless maintainers choose consistent behavior there too.
- Announce accepted risk note in release/changelog context for transparency.

## Follow-up Tasks
- Implement provenance migration off `x/crypto/openpgp`.
- Add compatibility tests against existing signed chart provenance artifacts.
- Remove suppression once migration is complete.

## Checklist
- [x] Full local PR description drafted.
- [ ] CI policy/config update implemented.
- [ ] Validation evidence attached from CI and local runs.
