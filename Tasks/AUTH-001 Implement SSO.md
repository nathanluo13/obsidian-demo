---
id: AUTH-001
status: done
sprint: "[[Sprint 12 (2026-03-17)]]"
assignee: Jordan
priority: high
tags:
  - task
  - auth
  - sso
  - enterprise
created: 2026-03-10
---

# AUTH-001 Implement SSO

## Description

Implement Single Sign-On (SSO) support for enterprise customers of the Nexus API platform. This enables organizations to authenticate their team members through their existing identity provider (Okta, Azure AD, Google Workspace, etc.) instead of managing separate credentials.

Per [[Use Clerk for Auth]], we're leveraging Clerk's Enterprise SSO add-on rather than building SAML/OIDC flows from scratch. The scope is:

1. Enable Clerk Enterprise SSO on our organization
2. Configure SAML and OIDC connection types in the Clerk dashboard
3. Build the organization-level SSO settings page in the Nexus dashboard
4. Add connection testing and diagnostics UI
5. Write documentation for enterprise customers to configure their IdP

## Acceptance Criteria

- [x] SAML 2.0 connections can be created and configured via the dashboard
- [x] OIDC connections can be created and configured via the dashboard
- [x] SSO login flow works end-to-end with a test Okta tenant
- [x] SSO login flow works end-to-end with Azure AD test tenant
- [x] Organization admins can enable/disable SSO enforcement
- [x] Fallback to email/password works when SSO is not enforced
- [x] Connection diagnostics page shows metadata URL, certificate status, and last auth event
- [x] E2E tests cover the full SSO flow using a mock IdP
- [x] Customer-facing docs published to docs.nexusapi.dev

## Technical Notes

- Clerk's `<OrganizationProfile>` component handles most of the SSO config UI out of the box
- We extended it with a custom `SSODiagnostics` component that queries Clerk's backend API for connection health
- SAML metadata XML parsing handled by Clerk — we just store the metadata URL
- Added `sso_enforced` boolean to our org settings table in Convex
- The mock IdP for E2E tests uses `saml-idp` npm package running on localhost:7000

### Dependencies

- Clerk Pro plan with Enterprise SSO add-on (activated 2026-03-12)
- `@clerk/nextjs` v5.x (already on v5.3.2)
- [[AUTH-002 Token Refresh Flow]] — SSO sessions need the same token refresh behavior

## Progress

### 2026-03-10
- Created task, started Clerk SSO documentation review — Jordan

### 2026-03-12
- Clerk Enterprise SSO add-on activated, SAML connection type enabled
- Created test Okta tenant and configured basic SAML connection
- Initial login flow working (SAML only) — Jordan

### 2026-03-14
- OIDC connection type working with Google Workspace test tenant
- Built `SSODiagnostics` component showing connection metadata and cert expiry
- Alex reviewed the diagnostics UI and suggested adding "last successful auth" timestamp — Jordan

### 2026-03-17
- Organization settings page complete with SSO enforcement toggle
- Fallback flow tested and working
- E2E tests passing: 8 test cases covering SAML, OIDC, enforcement on/off, error states
- Customer docs PR merged to docs repo — Jordan

### 2026-03-18
- Final review from Alex, all feedback addressed
- Task marked **done** in [[Sprint 12 (2026-03-17)]] review
