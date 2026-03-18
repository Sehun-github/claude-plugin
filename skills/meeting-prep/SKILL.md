---
name: meeting-prep
description: Auto-prepare materials for the next meeting — current progress, issues, and agenda draft. Triggers on meeting prep, meeting materials, or pre-meeting briefing requests.
---

Automatically prepare materials for the next meeting.

Execution order:
1. `mcp__calendar__list_events` — today + tomorrow's events
2. Select events containing "meeting" or "standup" (ask user if multiple)
3. `mcp__linear__list_issues` — fetch in_progress + in_review issues
4. Highlight issues due before meeting time

Output format:

```
📋 Meeting Prep
Meeting: [Event Title]
When: MM/DD HH:MM
──────────────────────

📊 Current Progress
  In Progress (N):
  • [ID] Title [Assignee]

  Needs Review (N):
  • [ID] Title [Assignee]

  Completed This Week (N):
  • [ID] Title

⚠️  Issues
  • Overdue issues
  • Unassigned issues
  • Blocking issues (if any)

💬 Agenda Draft
  1. Share in-progress issue status
  2. Discuss items needing review
  3. Decide next action items
```
