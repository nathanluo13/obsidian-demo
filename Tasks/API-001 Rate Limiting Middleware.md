---
id: API-001
status: in-progress
sprint: "[[Sprint 13 (2026-03-31)]]"
assignee: Alex
priority: high
tags:
  - task
  - api
  - middleware
  - infrastructure
created: 2026-03-18
---

# API-001 Rate Limiting Middleware

## Description

Build a configurable rate limiting middleware for the Nexus API platform. Rate limiting is critical for protecting backend services, ensuring fair usage across tenants, and enforcing plan-based API quotas.

The middleware needs to support multiple strategies:
1. **Fixed window** — simple counter per time window (for basic endpoints)
2. **Sliding window** — smoother rate limiting for high-traffic endpoints
3. **Token bucket** — burst-friendly limiting for the SDK's batch endpoints

Rate limits vary by plan tier:
- **Free**: 100 req/min, 1,000 req/hour
- **Pro**: 1,000 req/min, 50,000 req/hour
- **Enterprise**: Custom limits, configurable per org

The middleware should be a standalone package (`@nexus/rate-limit`) usable across all API routes.

## Acceptance Criteria

- [x] `@nexus/rate-limit` package created with fixed window, sliding window, and token bucket algorithms
- [x] Middleware reads plan tier from the authenticated user's claims (ties into [[AUTH-002 Token Refresh Flow]] JWT claims)
- [ ] Redis-backed storage for distributed rate limiting across multiple API instances
- [ ] Rate limit headers (`X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`) included in all responses
- [ ] 429 Too Many Requests response includes `Retry-After` header
- [ ] Enterprise orgs can have custom limits set via admin API
- [ ] Dashboard shows current usage vs. limits (feeds into [[UI-001 Dashboard Redesign]])
- [x] Unit tests for each algorithm with time mocking
- [ ] Load tests verifying correctness under 10k concurrent requests

## Technical Notes

- Using `ioredis` for Redis connectivity — Upstash Redis for production, local Redis in Docker for dev
- Sliding window implemented using Redis sorted sets (`ZADD` + `ZRANGEBYSCORE` + `ZCARD`)
- Token bucket uses Redis hash with `tokens` and `last_refill` fields, atomic refill via Lua script
- Plan tier extracted from JWT `plan` claim — if missing, defaults to Free tier limits
- The Lua scripts for atomic operations are in `packages/rate-limit/src/lua/`

### Architecture

```
Request → Auth Middleware → Rate Limit Middleware → Route Handler
                ↓                    ↓
          JWT validation      Redis check + headers
                              ↓ (if over limit)
                          429 + Retry-After
```

### Dependencies

- Redis (Upstash in prod, Docker locally)
- [[AUTH-002 Token Refresh Flow]] — JWT claims carry plan tier info
- [[UI-001 Dashboard Redesign]] — usage dashboard needs rate limit data

## Progress

### 2026-03-18
- Created task, started package scaffolding — Alex
- Set up `packages/rate-limit/` with tsconfig, vitest config, and basic exports

### 2026-03-20
- Fixed window algorithm implemented and tested (12 unit tests passing)
- Sliding window algorithm implemented using sorted sets — Alex

### 2026-03-24
- Token bucket algorithm implemented with Lua script for atomic refill
- All three algorithms have passing unit tests with mocked time — Alex
- Middleware wrapper created — reads plan tier from JWT, selects appropriate algorithm + limits

### 2026-03-28
- Discussed Redis deployment strategy in [[2026-03-28 Sprint Review]]
- Alex needs to coordinate with DevOps on Upstash provisioning
- Remaining: Redis integration, response headers, load testing

### 2026-03-31
- Started Redis integration using `ioredis`. Local Docker setup works.
- Discussed remaining work in [[2026-03-31 Planning]] — should be completable this sprint
