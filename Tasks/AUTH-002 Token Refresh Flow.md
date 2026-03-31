---
id: AUTH-002
status: done
sprint: "[[Sprint 12 (2026-03-17)]]"
assignee: Alex
priority: high
tags:
  - task
  - auth
  - tokens
  - security
created: 2026-03-10
---

# AUTH-002 Token Refresh Flow

## Description

Implement a robust token refresh mechanism for the Nexus API platform. API consumers authenticate and receive a short-lived JWT access token (15 minutes) plus a longer-lived refresh token (7 days). When the access token expires, the client should be able to silently obtain a new one without re-authenticating.

Per [[Use Clerk for Auth]], Clerk handles session token rotation on the frontend automatically. However, our API layer issues its own JWTs for machine-to-machine (M2M) and SDK access, so we need a dedicated refresh endpoint.

Key requirements:
- Access tokens: 15-minute TTL, signed with RS256
- Refresh tokens: 7-day TTL, single-use (rotation), stored hashed in database
- Refresh token reuse detection — if a refresh token is used twice, revoke the entire token family
- Rate limit refresh endpoint to prevent abuse

## Acceptance Criteria

- [x] `POST /api/v1/auth/refresh` endpoint accepts a refresh token and returns a new access + refresh token pair
- [x] Old refresh token is invalidated after use (rotation)
- [x] Reuse detection: using an already-rotated refresh token revokes all tokens in that family
- [x] Access token claims include `sub`, `org_id`, `scopes`, `iat`, `exp`
- [x] Refresh endpoint is rate-limited to 10 requests per minute per client
- [x] Token family tracking stored in Convex with proper indexes
- [x] SDK (`@nexus/sdk`) transparently handles refresh — callers don't manage tokens manually
- [x] Unit tests for rotation logic, reuse detection, and edge cases
- [x] Integration tests hitting the live endpoint with Clerk-issued tokens

## Technical Notes

- Token families tracked via `family_id` (UUID) — each initial auth creates a family, each refresh creates a new generation within that family
- Refresh tokens stored as SHA-256 hashes in `token_families` Convex table
- Reuse detection works by checking if the presented refresh token's generation is less than the current generation — if so, someone is replaying an old token
- RS256 signing key pair stored in environment, rotated quarterly
- The `@nexus/sdk` wraps `fetch` with an interceptor that catches 401s, calls `/auth/refresh`, retries the original request, and queues concurrent requests during refresh

### Dependencies

- [[AUTH-001 Implement SSO]] — SSO sessions feed into the same token family system
- [[API-001 Rate Limiting Middleware]] — refresh endpoint uses the same rate limiter

## Progress

### 2026-03-10
- Created task, designed token rotation schema — Alex

### 2026-03-11
- Implemented `token_families` table in Convex with indexes on `family_id` and `user_id`
- Built refresh endpoint with basic rotation (no reuse detection yet) — Alex

### 2026-03-13
- Added reuse detection logic — if a token generation mismatch is detected, all tokens in the family are revoked
- Jordan reviewed and caught an edge case: concurrent refresh requests could both succeed before rotation completes. Added a mutex via Convex transaction — Alex

### 2026-03-15
- SDK refresh interceptor implemented and tested
- Request queuing during refresh works — 50 concurrent requests in test all resolve correctly after a single refresh
- Rate limiting integrated with [[API-001 Rate Limiting Middleware]] — Alex

### 2026-03-17
- All tests passing (24 unit, 8 integration)
- Alex demoed the full flow in [[2026-03-28 Sprint Review]] (retroactively linked)
- Task marked **done**

### 2026-03-18
- Minor cleanup: added `token_type` field to response body for OAuth 2.0 spec compliance — Alex
