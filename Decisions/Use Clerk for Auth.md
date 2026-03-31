---
date: 2026-03-20
status: accepted
tags:
  - decision
  - auth
  - architecture
---

# Use Clerk for Auth

## Context

The Nexus API platform needs a robust authentication layer supporting SSO, social login, MFA, and fine-grained session management. We evaluated three options:

1. **Build custom auth** using Passport.js + sessions — full control but heavy maintenance burden, security risk surface area we don't want to own.
2. **Auth0** — mature, but pricing scales poorly past 10k MAUs and the Developer Pro plan locks important features (RBAC, custom domains) behind enterprise tiers.
3. **Clerk** — modern, React-first SDK, built-in session management, generous free tier (10k MAUs), straightforward pricing at scale.

Key factors in our evaluation:
- We need SSO (SAML + OIDC) for enterprise customers by Q3
- Our frontend is React/Next.js, so DX with React hooks matters
- We want to avoid managing password hashing, token rotation, and session storage ourselves
- Jordan flagged that Auth0's React SDK had multiple breaking changes across v1 to v2

## Decision

**Use Clerk as our authentication provider for the Nexus API platform.**

Clerk's `@clerk/nextjs` package provides drop-in middleware, session management, and prebuilt UI components. For the API layer, we'll use Clerk's JWT templates to issue short-lived tokens verified by our middleware.

Integration points:
- **Frontend**: `<ClerkProvider>` wrapping the app, `useAuth()` / `useUser()` hooks
- **API**: JWT verification middleware using Clerk's JWKS endpoint
- **SSO**: Clerk's Enterprise SSO add-on (SAML + OIDC), available on Pro plan
- **Webhooks**: Clerk webhook events synced to our database via `svix`

## Consequences

**Positive:**
- Dramatically reduces auth implementation time — [[AUTH-001 Implement SSO]] becomes a configuration task rather than a ground-up build
- [[AUTH-002 Token Refresh Flow]] can leverage Clerk's built-in session token rotation
- Team can focus on core platform features instead of auth plumbing
- Clerk's prebuilt `<UserButton>` and `<SignIn>` components accelerate [[UI-001 Dashboard Redesign]]

**Negative:**
- Vendor lock-in — migrating away from Clerk later would require rewriting auth flows
- Monthly cost scales with MAU ($25/mo base + $0.02/MAU after 10k)
- Some Clerk features (machine-to-machine tokens) are still in beta
- Team needs to learn Clerk-specific patterns (e.g., `auth()` server function in Next.js)

**Mitigations:**
- Abstract auth behind an internal `@nexus/auth` package so Clerk-specific code is isolated
- Document the abstraction layer so a future swap is feasible
- Budget $200/mo for auth costs through Q4, revisit at 15k MAU threshold

## References

- [Clerk docs](https://clerk.com/docs)
- [Clerk vs Auth0 comparison](https://clerk.com/compare/auth0)
- Discussed in [[2026-03-28 Sprint Review]] and finalized in [[2026-03-31 Planning]]
