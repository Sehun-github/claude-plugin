---
name: sprint-create
description: Create a sprint by bulk-generating Linear issues and registering them to the calendar. Triggers on create sprint, bulk issue creation, or sprint kickoff requests.
---

Collect sprint details from the user, then create issues and calendar events.

Ask the user for:
1. Sprint name (e.g. "Login Feature Implementation")
2. Duration (start date ~ end date)
3. Project selection (fetch list via `mcp__linear__list_projects`)
4. Task list (free input; if none, suggest based on sprint goal)

Execution order:
1. `mcp__linear__list_projects` — fetch project list
2. Generate issue list from user input (or infer from sprint goal)
3. `mcp__linear__create_issue` for each issue (status: todo, distribute due dates)
4. `mcp__calendar__create_event` — add sprint kickoff event

Output format:

```
🚀 Sprint Created: [Sprint Name]
Duration: MM/DD ~ MM/DD

Issues Created (N):
✅ [FE-4] Issue title (due: MM/DD)
✅ [BE-3] Issue title (due: MM/DD)

📅 Calendar:
✅ Sprint Kickoff (MM/DD)
✅ Issue due dates registered
```
