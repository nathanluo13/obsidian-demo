Read all files in Tasks/. For each task, report:

- **Task ID** (from the `id` field in frontmatter)
- **Title** (from the heading or filename)
- **Current status** (from the `status` field in frontmatter)
- **Assignee** (from the `assignee` field, if any)
- **Sprint** (from the `sprint` field, if any)

Group the tasks by status: `done`, `in-progress`, `todo`, `blocked`.

Flag any tasks that are `in-progress` but have no progress entries in the last 7 days. Flag any tasks with `todo` status that have a past due date.

Output the report as a markdown table with a summary count at the top. Link all task names using `[[wikilinks]]`.

See also: [[Workshop/Prompt Progression/Stage 5/Prompts/generate-standup-update]], [[Workshop/Prompt Progression/Stage 5/Prompts/write-sprint-plan]]
