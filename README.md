# Personal Productivity Workspace Template

A template for building an AI-powered personal productivity system using **Claude Code** (or similar AI coding assistants).

Designed for **managers, coaches, and knowledge workers** — not just developers.

## What This Is

A structured workspace that uses an AI coding assistant as your central productivity hub. Instead of jumping between tools, you work from a single environment that:
- Accumulates context across sessions (compound interest of context)
- Connects to your tools via MCP integrations (Jira, Confluence, search, etc.)
- Uses specialized AI agents for different types of work
- Maintains templates and style guides for consistent outputs

## Core Principles

1. **Context is King**: Your CLAUDE.md file is the "brain" — it holds accumulated context that makes every session richer than the last
2. **Editing > Creating**: AI generates drafts, you edit. Faster than starting from a blank page
3. **Weekly Batching**: Work spans multiple days. Track at the week level, not task-by-task
4. **Version Control as Gold**: Git commits = context preservation + full-text searchability
5. **Template-Driven Outputs**: Reuse templates for consistency across communications

## Who This Is For

- **Engineering Managers** managing multiple teams and initiatives
- **Agile Coaches / Scrum Masters** tracking improvements across teams
- **Product Managers** juggling discovery, delivery, and stakeholder comms
- **Team Leads** who need to analyze, communicate, and plan systematically
- **Anyone** managing multiple workstreams who wants a structured AI-assisted workflow

**Prerequisite**: Basic comfort with VS Code (or similar editor) and command line.

## Quick Start (30 minutes)

### 1. Install Claude Code
```bash
npm install -g @anthropic-ai/claude-code
```
Or follow the [official docs](https://docs.anthropic.com/en/docs/claude-code).

### 2. Clone and Personalize
```bash
git clone <this-repo> my-productivity-workspace
cd my-productivity-workspace
```

### 3. Customize CLAUDE.md
Edit `CLAUDE.md` in the root — this is your central context file:
- Replace `[YOUR_NAME]` with your name
- Replace `[YOUR_ROLE]` with your role
- Replace `[YOUR_TEAM]` with your team/organization
- Add your specific tools, processes, and context

### 4. Set Up MCP Integrations (Optional)
Configure Model Context Protocol servers for your tools:
- **Atlassian MCP**: Jira + Confluence access
- **Search MCP**: Web search capabilities
- See `.claude/settings.local.json.example` for configuration

### 5. Start Working
```bash
claude
```
Try: "Process this meeting transcript" or "Generate a weekly update for my team"

## Directory Structure

```
├── CLAUDE.md                      # Central context file — customize this first
├── WORKFLOW-RULES.md              # Anti-duplication rules for tracking
├── .claude/
│   ├── CLAUDE.md                  # Agent architecture config
│   ├── agents/                    # Specialized AI agents
│   │   ├── insights-analyst.md    # Metrics & data analysis
│   │   ├── communications-specialist.md  # Stakeholder comms
│   │   └── meeting-processor.md   # Meeting transcript processing
│   ├── commands/                  # Slash commands
│   │   ├── log-session.md         # /log-session — capture session work
│   │   └── weekly-review.md       # /weekly-review — weekly planning
│   └── context/
│       └── README.md              # How to organize modular context
├── context-prompts/
│   ├── templates/                 # Reusable output templates
│   │   ├── update-template.md     # Progress updates
│   │   └── proposal-template.md   # Improvement proposals
│   └── style-guides/
│       └── example-style-guide.md # Example audience-specific style guide
├── initiatives/
│   └── YYYY-qN/                   # Quarterly initiative tracking
│       ├── IdeasInbox.md          # Idea capture (reviewed weekly)
│       └── example-initiative/
│           └── README.md          # Example initiative structure
└── WORKFLOW-RULES.md              # When to update what
```

## Two Modes of Working

### 1. Exploratory Mode
Interact freely with the AI to solve a problem. No structure needed — just think and iterate.

### 2. Industrialization Mode
When a pattern repeats and has value, turn it into a repeatable process:
- A **template** for consistent outputs
- A **command** for recurring workflows
- An **agent** for specialized tasks

Start exploratory. Industrialize what works.

## Key Workflows

### Process a Meeting Transcript
Provide a transcript → get structured summary with action items, decisions, and initiative mapping.

### Generate Weekly Update
AI scans your initiative folders → generates audience-appropriate update with progress, blockers, and next steps.

### Weekly Review (Friday)
Run `/weekly-review` → review what was planned vs done, scan all initiatives, process ideas inbox, generate next week's plan.

### Session Logging
Run `/log-session` → AI analyzes your recent work and proposes a log entry for continuity across sessions.

## Customization Guide

### Adding Your Context
1. Edit `CLAUDE.md` with your company/team specifics
2. Add your own context docs to `context-prompts/`
3. Create style guides for your audiences in `context-prompts/style-guides/`

### Creating New Agents
Copy an existing agent from `.claude/agents/` and adapt:
- Change the role and mission
- Update the expertise areas
- Adjust the output standards

### Adding Integrations
Configure MCP servers in Claude Code settings for:
- Project management (Jira, Linear, Asana)
- Documentation (Confluence, Notion)
- Communication (Slack)
- Data sources (Google Sheets, databases)

## The Compound Interest of Context

The more you work within this system, the richer it becomes:
- Templates get refined with each use
- Context files accumulate institutional knowledge
- Agents learn from the patterns you establish
- Style guides ensure consistency as outputs grow

Every session builds on the previous one. You never start from zero.

## Inspiration

This approach was inspired by [Jorge Sancha's "Cursor is my new Google Docs"](https://jorgesancha.substack.com/p/cursor-is-my-new-google-docs), adapted for non-coding workflows using Claude Code + MCP integrations.

## Tools Compatible

While this template is designed for **Claude Code**, the principles apply to:
- **Cursor** (VS Code fork with AI)
- **GitHub Copilot CLI**
- **Windsurf**
- Any AI coding assistant with context file support

---

**License**: MIT — Use, adapt, and share freely.
