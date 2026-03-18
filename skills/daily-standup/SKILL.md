---
name: daily-standup
description: Generate today's standup briefing — summarizes today's calendar events, Linear issues, todos, and deadline warnings in one view. Triggers on standup, today's tasks, or briefing requests.
---

Fetch data in this order, then output a briefing:

1. `mcp__calendar__list_events` — today's calendar events
2. `mcp__linear__list_issues` — all issues (filter by assignee if possible)
3. `mcp__todo__list_todos` — incomplete todos

Output format:

```
📅 Today's Schedule (Month Day)
──────────────────────
⏰ HH:MM  Event title

🔵 In-Progress Issues
──────────────────────
• [ID] Title

⭕ Today's Todos
──────────────────────
• Todo title (due: MM/DD)

⚠️  Heads Up
──────────────────────
• Any issues due today or calendar conflicts
```

Filter by today's date. Show "None" for empty sections.
