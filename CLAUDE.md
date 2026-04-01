# Project Vault

This is a project management vault for the Nexus API platform. You are an AI assistant helping manage tasks, sprints, meetings, and documentation.

## Vault Structure

```
Tasks/          — Individual task files (one per task)
Sprints/        — Sprint planning documents
Meetings/       — Meeting notes and standups
Decisions/      — Architecture Decision Records (ADRs)
Templates/      — Structural templates for creating new files
Prompts/        — Reusable prompt files (skills) you can execute
```

## Templates

When creating new files, always use the matching template:

| Template         | Use When                   |
| ---------------- | -------------------------- |
| [[Templates/Task]]         | Creating a new task        |
| [[Templates/Sprint]]       | Creating a new sprint plan |
| [[Templates/Meeting Note]] | Writing up a meeting       |

Copy the template structure exactly. Fill in the placeholder values.

## Conventions

### File naming
- Tasks: `[PREFIX-NNN] [Title].md` (e.g., `API-001 Rate Limiting Middleware.md`)
- Sprints: `Sprint NN (YYYY-MM-DD).md` (e.g., `Sprint 13 (2026-03-31).md`)
- Meetings: `YYYY-MM-DD [Type].md` (e.g., `2026-04-01 Standup.md`)
- Decisions: `[Title].md` (e.g., `Use Clerk for Auth.md`)

### Cross-references
- Always use `[[wikilinks]]` to link between files (e.g., `[[AUTH-001 Implement SSO]]`)
- Link tasks to their sprint, related tasks, and relevant decisions
- Link meetings to the tasks and decisions they discuss

### Status values
- Tasks: `todo`, `in-progress`, `blocked`, `review`, `done`
- Sprints: `planned`, `active`, `complete`

### Priority values
- `high`, `medium`, `low`

### Date format
- Always use ISO 8601: `YYYY-MM-DD` (e.g., `2026-04-01`)

### Frontmatter
- Every file has YAML frontmatter between `---` delimiters
- Tasks must have: `id`, `status`, `sprint`, `assignee`, `priority`, `tags`, `created`
- Sprints must have: `start-date`, `end-date`, `goal`, `status`, `tags`
- Meetings must have: `date`, `attendees`, `type`, `tags`

## Available Prompts

These are reusable skills you can execute. The user may ask you to run one by name.

| Prompt | What it does |
|--------|-------------|
| [[Prompts/write-task]] | Creates a new task file using the [[Templates/Task]] template |
| [[Prompts/summarize-meeting]] | Extracts decisions, action items, and open questions from meeting notes |
| [[Prompts/extract-action-items]] | Pulls all action items from meeting notes into a checklist |
| [[Prompts/write-sprint-plan]] | Generates a sprint plan from current tasks using the [[Templates/Sprint]] template |
| [[Prompts/review-task-status]] | Reports on all tasks grouped by status, flags stale items |
| [[Prompts/generate-standup-update]] | Writes a standup update from in-progress tasks |
| [[Prompts/run-sprint-planning]] | Multi-step workflow: chains [[Prompts/review-task-status]] → [[Prompts/summarize-meeting]] → [[Prompts/write-sprint-plan]] |

## Team

- **Alex** — Backend / infrastructure
- **Sam** — Frontend
- **Jordan** — Full-stack / auth

## Current State

- [[Sprint 13 (2026-03-31)]] is active
- [[Sprint 14 (2026-04-14)]] is planned
- Two-week sprint cadence, no gaps between sprints
