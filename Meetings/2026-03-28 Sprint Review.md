---
date: 2026-03-28
attendees:
  - Alex
  - Sam
  - Jordan
type: review
tags:
  - meeting
  - sprint-12
---

# 2026-03-28 Sprint Review

## Attendees

- Alex (backend / infra)
- Sam (frontend)
- Jordan (full-stack / auth)

## Sprint 12 Summary

**Goal**: Ship SSO and token refresh for enterprise auth launch
**Result**: Both tasks completed. Sprint goal met.

## Demo: SSO Integration — Jordan

Jordan demoed [[AUTH-001 Implement SSO]] end-to-end:

1. **Admin flow**: Created a new SAML connection in the Nexus dashboard org settings page. Showed how the metadata URL is validated and certificate info is displayed.
2. **User flow**: Logged in via the test Okta tenant — redirected to Okta, authenticated, returned to Nexus dashboard with a valid session.
3. **Diagnostics**: Showed the SSO diagnostics panel with connection health, last successful auth timestamp, and certificate expiry warning.
4. **Enforcement**: Toggled SSO enforcement on — email/password login is blocked for the org. Toggled off — fallback works again.

**Feedback:**
- Sam suggested adding a "Test Connection" button that does a dry-run SAML assertion without requiring a full login. Jordan will add this as a fast-follow.
- Alex asked about session duration when SSO is enforced — confirmed it follows Clerk's session settings (default 7 days, configurable).

## Demo: Token Refresh Flow — Alex

Alex demoed [[AUTH-002 Token Refresh Flow]]:

1. **Basic flow**: Showed a token pair being issued, access token expiring after 15 minutes (simulated with reduced TTL), and the SDK transparently refreshing.
2. **Reuse detection**: Used an already-rotated refresh token — the entire token family was revoked and the user was forced to re-authenticate. Showed the Convex dashboard with the revoked family record.
3. **Concurrent requests**: Fired 50 simultaneous API requests with an expired access token. All 50 queued behind a single refresh call and resolved with the new token.
4. **Rate limiting**: Showed the refresh endpoint rejecting requests after 10/min threshold (using the preliminary rate limiter from [[API-001 Rate Limiting Middleware]]).

**Feedback:**
- Jordan flagged that the 429 error message should include a human-readable explanation, not just the status code. Alex will fix.
- Sam asked if the SDK exposes refresh events for the dashboard to show a "session refreshed" toast. Alex will add an `onTokenRefresh` callback.

## Discussion: Tailwind v4 Migration

Sam presented findings from the [[Tailwind v4 Migration]] spike:

- Codemod handled 85% of conversion automatically
- 15 `@apply` instances need manual fixing
- Build time improvement: 3.2s -> 0.8s
- Team agreed to accept the migration — recorded in [[Tailwind v4 Migration]] decision doc

**Decision:** Proceed with Tailwind v4 migration in Sprint 13 as part of [[UI-001 Dashboard Redesign]].

## Discussion: Rate Limiting Architecture

Alex presented the architecture for [[API-001 Rate Limiting Middleware]]:

- Three algorithm options: fixed window, sliding window, token bucket
- Redis-backed for distributed rate limiting
- Plan-tier-aware via JWT claims

**Key discussion:**
- Jordan asked about rate limiting for WebSocket connections (future consideration, not in scope for API-001)
- Sam asked about showing rate limit usage in the dashboard — Alex will expose a metrics endpoint that [[UI-001 Dashboard Redesign]] can consume
- Team discussed Redis hosting: Upstash vs self-hosted. **Decision:** Upstash for simplicity — managed, pay-per-request, built-in connection pooling.

## Discussion: Auth Provider Decision

Finalized [[Use Clerk for Auth]] decision record:
- Jordan drafted the ADR based on the evaluation done over Sprint 12
- Team reviewed and accepted
- Key concern (vendor lock-in) mitigated by the `@nexus/auth` abstraction package

## Action Items

- [ ] Jordan: Add "Test Connection" button to SSO config page (fast-follow, not a sprint task)
- [x] Alex: Add human-readable 429 error messages to rate limiter
- [ ] Alex: Add `onTokenRefresh` callback to `@nexus/sdk`
- [x] Sam: Create PR for Tailwind v4 migration
- [x] Jordan: Finalize [[Use Clerk for Auth]] ADR in decision docs

## Next Sprint

[[Sprint 13 (2026-03-31)]] planning scheduled for [[2026-03-31 Planning]].
