---
name: weekly-plan
description: Auto-generate this week's plan — calendar events + Linear issues organized by day. Triggers on weekly plan, this week's schedule, or weekly briefing requests.
---

Fetch data in this order, then output a weekly plan:

1. `mcp__calendar__list_events` — this week's calendar events
2. `mcp__linear__list_issues` — all issues
3. Filter issues with due_date in this week
4. Sort events + issues by day of week

Output format:

```
📋 This Week's Plan (MM/DD ~ MM/DD)
══════════════════════════════

Monday (MM/DD)
  📅 Events: ...
  🎯 Due: [ID] Title

Tuesday (MM/DD)
  📅 Events: ...
  ...

──────────────────────
📊 This Week's Issues
  Total: N | In Progress: N | Done: N

💡 Focus Recommendations
  Top 3 high-priority issues with nearest deadlines
```

This week = Monday through Sunday of the current week.
