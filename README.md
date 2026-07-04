# Daily Kickoff

> Morning briefing skill that aggregates Jira, Gmail, Slack, Pigment, and Calendar into a single AI-driven daily note.

A [Cortex Code Desktop](https://docs.snowflake.com/en/user-guide/cortex-code/cortex-code) skill for Michael Lemke's RevOps workflows at Snowflake.

## What It Does

Runs a structured morning kickoff routine by pulling open Jira tasks from the REVOPS board, scanning Gmail for urgent emails, checking Slack DMs and mentions, and reviewing Pigment quota status. It then synthesizes everything into a structured markdown daily-kickoff note written directly to the Obsidian vault.

## Business Value

| Metric | Impact |
|--------|--------|
| Time saved | 20-30 min/day |
| Systems integrated | Jira, Gmail, Slack, Pigment, Obsidian |
| Manual steps eliminated | Tab-switching across 5 apps, manual note creation, priority triage |

Replaces a fragmented morning routine across five separate tools with a single AI-driven briefing that surfaces what matters most before the first meeting.

## How It Works

1. **Jira pull** — Queries the REVOPS board for all open tasks assigned to Michael, sorted by priority and due date
2. **Gmail scan** — Checks for urgent or flagged emails received since yesterday EOD
3. **Slack check** — Surfaces unread DMs and @mentions across key channels
4. **Pigment status** — Reviews current quota attainment and any flag changes
5. **Obsidian note** — Writes a structured daily-kickoff markdown note to the vault with all findings

## Prerequisites

- Cortex Code Desktop (CoCo)
- `atlassian-snow` MCP server (Jira access)
- `gmail-nova` MCP server (Gmail access)
- `slack-snow` MCP server (Slack access)
- Obsidian vault configured at expected path
- JIRA_API_TOKEN stored in Cortex secret store

## Usage

Invoke by typing the skill name in CoCo:

```
daily-kickoff
```

Or trigger with natural language:
> "start my day" / "morning kickoff" / "daily standup prep"

## Technologies

- **Snowflake Cortex Code Desktop** — AI-powered IDE and skill runtime
- **atlassian-snow MCP** — Jira REVOPS board task retrieval
- **gmail-nova MCP** — Gmail urgent email scanning
- **slack-snow MCP** — Slack DMs and mention surfacing
- **Obsidian** — Markdown vault for daily note persistence

## Value Realization

This skill is part of a broader **AI-driven RevOps automation system** that eliminates manual work across the Snowflake Sales Engineering and RevOps teams. The daily-kickoff skill directly implements the "Operator Over Tinkerer" principle — it solves the real bottleneck of morning context-switching, not just the tech challenge of API integrations.
