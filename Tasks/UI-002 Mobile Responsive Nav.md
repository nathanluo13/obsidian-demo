---
id: UI-002
status: todo
sprint: "[[Sprint 14 (2026-04-14)]]"
assignee: Sam
priority: medium
tags:
  - task
  - frontend
  - mobile
  - navigation
created: 2026-03-25
---

# UI-002 Mobile Responsive Nav

## Description

Implement a fully responsive mobile navigation system for the Nexus API dashboard. This is a follow-on from [[UI-001 Dashboard Redesign]] — the desktop layout is done, but the mobile experience needs dedicated attention.

Currently on mobile viewports (< 768px):
- The sidebar doesn't collapse properly — it overlaps content
- Navigation items are too small for touch targets (< 44px)
- There's no bottom navigation or hamburger menu
- The command palette ([[UI-001 Dashboard Redesign]]) isn't accessible on mobile

Proposed mobile navigation pattern:
1. **Hamburger menu** (top-left) opens a full-screen drawer overlay
2. **Bottom tab bar** with 4-5 primary actions (Dashboard, APIs, Logs, Settings, Profile)
3. **Swipe gestures** — swipe right to open drawer, swipe left to close
4. **Mobile command palette** — triggered by search icon in bottom bar instead of Cmd+K

Reference: [Material Design navigation patterns](https://m3.material.io/components/navigation-bar)

## Acceptance Criteria

- [ ] Sidebar converts to full-screen drawer on viewports < 768px
- [ ] Bottom tab bar with 5 primary navigation items, 44px minimum touch targets
- [ ] Hamburger menu icon in header triggers drawer
- [ ] Swipe right from left edge opens drawer (with `prefers-reduced-motion` respect)
- [ ] Active tab state clearly indicated (filled icon + label)
- [ ] Drawer includes all sidebar items plus user profile section
- [ ] Mobile command palette opens from bottom bar search icon
- [ ] Tested on iOS Safari, Chrome Android, and Firefox mobile viewports
- [ ] No horizontal scroll on any dashboard page at 320px width
- [ ] Lighthouse mobile performance score >= 85

## Technical Notes

- Drawer animation: CSS `transform: translateX()` with `will-change: transform` for GPU acceleration
- Swipe detection using `@use-gesture/react` (already in project for other interactions)
- Bottom tab bar is a separate `<MobileNav>` component, rendered conditionally based on viewport width via `useMediaQuery` hook
- Tailwind v4 container queries (`@container`) may be useful here — evaluate once [[Tailwind v4 Migration]] is complete
- Need to handle the "safe area" insets for notched devices (`env(safe-area-inset-bottom)`)

### Component Breakdown

| Component | Description |
|-----------|-------------|
| `MobileNav` | Bottom tab bar, 5 items |
| `MobileDrawer` | Full-screen slide-in drawer |
| `HamburgerButton` | Animated hamburger → X icon |
| `SwipeHandler` | Gesture detection wrapper |

### Dependencies

- [[UI-001 Dashboard Redesign]] — must be mostly complete before mobile nav work begins
- [[Tailwind v4 Migration]] — container queries support

## Progress

### 2026-03-25
- Created task based on discussion in sprint review
- Sam sketched initial mobile wireframes in Figma

### 2026-03-31
- Task reviewed in [[2026-03-31 Planning]] — confirmed for [[Sprint 14 (2026-04-14)]]
- Jordan volunteered to help with gesture implementation if needed
