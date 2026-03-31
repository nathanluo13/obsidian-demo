---
date: 2026-03-25
status: accepted
tags:
  - decision
  - frontend
  - css
---

# Tailwind v4 Migration

## Context

The Nexus API dashboard frontend currently runs Tailwind CSS v3.4. Tailwind v4 shipped stable in February 2026 with significant changes:

- **CSS-first configuration** — `tailwind.config.js` replaced by `@theme` directives in CSS
- **Lightning CSS engine** — 2-5x faster builds, native nesting, no PostCSS dependency
- **Automatic content detection** — no more `content: [...]` configuration
- **New color system** — OKLCH-based palette with better perceptual uniformity

Sam ran a spike (2 hours) testing the migration on a branch. Key findings:
- The official `@tailwindcss/upgrade` codemod handled ~85% of changes automatically
- Our custom `tailwind.config.js` theme extensions need manual conversion to `@theme` blocks
- Some `@apply` usage in component CSS files breaks and needs refactoring
- The `prettier-plugin-tailwindcss` already supports v4

Jordan raised a concern about [[UI-001 Dashboard Redesign]] — migrating mid-redesign could cause churn. After discussion, we decided the redesign is early enough that migrating now avoids carrying tech debt.

## Decision

**Migrate the Nexus API dashboard from Tailwind CSS v3.4 to v4.**

Migration plan:
1. Run the official codemod on the dashboard app
2. Manually convert `tailwind.config.js` theme tokens to `@theme` CSS blocks
3. Fix any `@apply` breakages (Sam estimates ~15 instances)
4. Update `prettier-plugin-tailwindcss` to v4-compatible version
5. Verify all pages visually using Playwright screenshot comparisons

Timeline: Complete during [[Sprint 13 (2026-03-31)]], tracked as part of [[UI-001 Dashboard Redesign]].

## Consequences

**Positive:**
- Build times drop from ~3.2s to ~0.8s in dev (measured on Sam's spike branch)
- CSS-first config is more maintainable and easier to share across packages
- OKLCH color palette produces better contrast ratios — helps accessibility
- Removes PostCSS as a dependency (one less thing to maintain)
- [[UI-002 Mobile Responsive Nav]] benefits from v4's improved container query support

**Negative:**
- Short-term velocity hit (~1 day of Sam's time for manual fixups)
- Team needs to learn CSS-first config syntax (low effort, well-documented)
- Any third-party Tailwind plugins we use might not support v4 yet (checked: all 3 of ours do)

**Mitigations:**
- Sam will pair with Jordan during the conversion to knowledge-share
- Add Playwright visual regression tests as a gate before merging

## References

- [Tailwind v4 release blog](https://tailwindcss.com/blog/tailwindcss-v4)
- [Upgrade guide](https://tailwindcss.com/docs/upgrade-guide)
- Spike branch: `feat/tailwind-v4-spike`
- Discussed in [[2026-03-28 Sprint Review]], accepted in [[2026-03-31 Planning]]
