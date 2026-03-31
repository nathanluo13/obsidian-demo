---
id: UI-001
status: in-progress
sprint: "[[Sprint 13 (2026-03-31)]]"
assignee: Sam
priority: medium
tags:
  - task
  - frontend
  - design
  - dashboard
created: 2026-03-18
---

# UI-001 Dashboard Redesign

## Description

Redesign the Nexus API main dashboard to improve information density, navigation clarity, and visual consistency. The current dashboard was built as a prototype during the MVP phase and has accumulated layout debt — inconsistent spacing, no dark mode, poor data visualization, and a sidebar that doesn't scale.

The redesign covers:
1. **New layout system** — responsive grid with collapsible sidebar
2. **API usage overview** — real-time charts showing request volume, error rates, and latency (tied to [[API-001 Rate Limiting Middleware]] usage data)
3. **Quick actions panel** — create API key, view logs, manage team
4. **Dark mode** — using Tailwind v4's native dark mode support (per [[Tailwind v4 Migration]])
5. **Improved navigation** — breadcrumbs, command palette (Cmd+K), better mobile experience (see [[UI-002 Mobile Responsive Nav]])

Design mockups are in Figma: [Nexus Dashboard v2](https://figma.com/file/example)

## Acceptance Criteria

- [x] New layout component with collapsible sidebar (desktop: expanded, tablet: collapsed, mobile: drawer)
- [x] Dashboard home shows API usage charts (request volume, error rate, p95 latency)
- [ ] Dark mode toggle using Tailwind v4 `dark:` variant with system preference detection
- [ ] Command palette (Cmd+K / Ctrl+K) for quick navigation between pages
- [ ] Quick actions panel on dashboard home
- [x] All existing pages migrated to new layout (no regressions)
- [ ] Lighthouse performance score >= 90 on dashboard home
- [ ] Visual regression tests via Playwright screenshots
- [ ] Design review sign-off from the team

## Technical Notes

- Layout built with CSS Grid + Tailwind v4 (migrated per [[Tailwind v4 Migration]])
- Charts use `recharts` v3 — already in our dependency tree, upgraded from v2
- Command palette uses `cmdk` package (same one used by shadcn/ui)
- Dark mode: CSS custom properties for theme tokens, `prefers-color-scheme` media query + manual toggle stored in `localStorage`
- Sidebar state persisted in `localStorage`, respects `prefers-reduced-motion` for animation

### Component Breakdown

| Component | Status | Notes |
|-----------|--------|-------|
| `DashboardLayout` | Done | Grid layout with sidebar slot |
| `Sidebar` | Done | Collapsible, icons + labels, active state |
| `UsageCharts` | Done | Three chart cards using recharts |
| `CommandPalette` | In progress | Basic search works, need page index |
| `QuickActions` | Not started | Waiting on API key creation endpoint |
| `ThemeToggle` | Not started | Blocked on Tailwind v4 migration completion |

### Dependencies

- [[Tailwind v4 Migration]] — dark mode implementation depends on v4 migration
- [[API-001 Rate Limiting Middleware]] — usage charts consume rate limit metrics
- [[UI-002 Mobile Responsive Nav]] — mobile nav is a sub-task of this redesign

## Progress

### 2026-03-18
- Created task, reviewed Figma mockups with Jordan and Alex — Sam
- Decided on component breakdown and priority order

### 2026-03-20
- `DashboardLayout` component built with CSS Grid, 3-column layout (sidebar, main, optional panel)
- Sidebar component with expand/collapse animation — Sam

### 2026-03-24
- All existing pages migrated to new layout — no visual regressions detected
- `UsageCharts` component done — pulling mock data for now, will connect to real metrics endpoint
- Sam and Jordan paired on Tailwind v4 migration spike — Sam

### 2026-03-26
- Started `CommandPalette` using `cmdk` — basic fuzzy search working, need to build the page index
- Reviewed progress in standup — Alex suggested adding keyboard shortcuts for common actions — Sam

### 2026-03-31
- Tailwind v4 migration PR is up for review — once merged, can start dark mode implementation
- Discussed remaining work in [[2026-03-31 Planning]] — command palette and dark mode are the blockers
- Quick actions panel moved to [[Sprint 14 (2026-04-14)]] if not completed this sprint
