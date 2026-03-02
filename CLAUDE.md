# Personal Productivity Workspace - Context File

## Who You're Assisting

**[YOUR_NAME]** - [YOUR_ROLE] at [YOUR_ORGANIZATION]
- **Accountability**: [Your main area of responsibility]
- **Focus**: [Key focus areas]
- **Role**: [Brief description of what you do day-to-day]

---

## Context Modules (Load on Demand)

**Core context** (always-relevant):
- `@context-prompts/[your-company-context].md` - Company overview, team structure
- `@context-prompts/[your-team-context].md` - Team specifics, challenges

**Templates** (load when producing outputs):
- `@context-prompts/templates/update-template.md` - Progress updates
- `@context-prompts/templates/proposal-template.md` - Improvement proposals

**Style guides** (load by audience):
- `@context-prompts/style-guides/[audience-name].md` - Per-audience communication style

---

## Integrations

- **MCP Atlassian**: Jira/Confluence access (if configured)
  - First action: Call `getAccessibleAtlassianResources` to retrieve cloudId
- **MCP Search**: Web search for research and best practices
- **Google Workspace**: Sheets, Docs (if configured)

---

## Quick Reference Workflows

### Weekly Focus (Monday AM)
Scan `initiatives/YYYY-qN/` for active work. Identify top 3 priorities.

### Process Meeting Transcript
Apply `@context-prompts/Meeting-Summary-Prompt.md` structure. Extract ALL action items with owners.

### Weekly Review (Friday PM)
Use `/weekly-review` command to aggregate week's work, review Ideas Inbox, generate next week preview.

### Session Logging (After Work)
Use `/log-session` command to update `weeklyLog_mmdd.md` with decisions and context.

### Draft Updates/Proposals
- Updates: `@context-prompts/templates/update-template.md`
- Proposals: `@context-prompts/templates/proposal-template.md`
- Apply audience-specific style guide

---

## Don'ts

- **Don't create new templates** without checking `context-prompts/templates/` first
- **Don't assume daily discrete tasks** — work continues across days
- **Don't leave obsolete files** — delete old versions when creating v2/v3
- **ALWAYS save plans in initiative folders**, NOT `.claude/plans/`

---

## Current Quarter Focus

**Active Quarter**: Auto-detect by scanning `initiatives/YYYY-qN/` folders
**Exclude**: `10_PreviousWeeklyPlans/`, `Meeting notes/` (supporting folders)
**How to identify**: Check recent file activity (last 7-14 days), read README.md in each folder

---

**Last Updated**: [DATE]
**Version**: 1.0
