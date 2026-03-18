# linear-calendar — Claude Code Plugin

Linear issue tracker + Calendar integration plugin for Claude Code.

Connect your Linear workspace and calendar to get AI-powered project management directly in Claude Code.

## Requirements

This plugin requires the following MCP servers:
- **linear** — Linear issue and project management
- **calendar** — Calendar event management
- **todo** — Todo list management

## Skills (Slash Commands)

| Command | Description |
|---------|-------------|
| `/linear-calendar:daily-standup` | Today's briefing: calendar events + Linear issues + todos |
| `/linear-calendar:weekly-plan` | This week's plan: events + deadlines organized by day |
| `/linear-calendar:sprint-create` | Input sprint goal → bulk create issues + calendar events |
| `/linear-calendar:overdue-check` | Detect overdue issues, classify by severity, offer reschedule |
| `/linear-calendar:meeting-prep` | Auto-prepare materials for next meeting |

## Agents

| Agent | Description |
|-------|-------------|
| `pm-agent` | Bottleneck detection, risk assessment, workload analysis |
| `conflict-detector` | Detect calendar + deadline conflicts and suggest redistribution |

**Example usage:**
```
Run the PM agent
Check this week's schedule conflicts with conflict-detector
```

## Hooks (Auto-triggers)

| Event | Action |
|-------|--------|
| After creating an issue | Prompt to check for deadline conflicts |
| After creating a calendar event | Confirmation message |
| Before deleting an issue | Warning about linked calendar event |

## Installation

```
/plugin install linear-calendar@claude-plugins-official
```

Or install from GitHub:
```
/plugin install github:Sehun-github/claude-linear-calendar-plugin
```

## Plugin Structure

```
linear-calendar-plugin/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   ├── daily-standup/SKILL.md
│   ├── weekly-plan/SKILL.md
│   ├── sprint-create/SKILL.md
│   ├── overdue-check/SKILL.md
│   └── meeting-prep/SKILL.md
├── agents/
│   ├── pm-agent.md
│   └── conflict-detector.md
├── hooks/
│   └── config.json
└── README.md
```
