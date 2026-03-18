---
name: overdue-check
description: Find and classify overdue Linear issues by severity level. Triggers on overdue issues, missed deadlines, or overdue check requests.
---

Find overdue issues and classify them by severity.

Execution order:
1. `mcp__linear__list_issues` — fetch all issues
2. Filter issues where due_date has passed (exclude status: done/cancelled)
3. Classify by severity:
   - 🔴 7+ days overdue
   - 🟠 3–6 days overdue
   - 🟡 1–2 days overdue

Output format:

```
⚠️  Overdue Issues (Today: MM/DD)
══════════════════════════════

🔴 Critical (7+ days)
  • [ID] Title — DD days overdue (assignee: name)

🟠 Warning (3–6 days)
  • [ID] Title — DD days overdue

🟡 Caution (1–2 days)
  • [ID] Title — DD days overdue

Total: N issues overdue
```

After listing, ask the user:
- "Extend the deadline?" → select issues → `mcp__linear__update_issue` to update due_date
- "Cancel these issues?" → `mcp__linear__update_issue` with status=cancelled
