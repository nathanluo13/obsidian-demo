This is a multi-step workflow for sprint planning. Execute each step in order and show me the result before continuing to the next step.

**Step 1: Review current task status**
Run [[Workshop/Prompt Progression/Stage 5/Prompts/review-task-status]] against the files in Tasks/. Show me the full status report so we know where everything stands.

**Step 2: Summarize the latest meeting**
Run [[Workshop/Prompt Progression/Stage 5/Prompts/summarize-meeting]] against the most recent file in Meetings/ (by date in the filename). Pull out decisions, action items, and anything that affects sprint planning.

**Step 3: Write the sprint plan**
Run [[Workshop/Prompt Progression/Stage 5/Prompts/write-sprint-plan]] using the [[Workshop/Prompt Progression/Stage 5/Templates/Sprint]] template. Use the task status report (Step 1) and meeting context (Step 2) to create the next sprint plan. Save it in Sprints/ with the filename format `Sprint NN (YYYY-MM-DD).md`.

After each step, pause and show me what you produced. I want to review before you move on.
