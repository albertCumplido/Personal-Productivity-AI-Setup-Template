# Personal Productivity Workspace - Agent Configuration

**Project**: [YOUR_NAME]'s Productivity System
**Owner**: [YOUR_NAME] ([YOUR_ROLE])
**Version**: 1.0

> **For current project context:**
> See `CLAUDE.md` in project root — Contains who you're assisting, company context, workflows

---

## Project Overview

### What This Workspace Does

Personal productivity system for a knowledge worker managing multiple workstreams:
- **Analysis & Decision-Making**: Data from tools → Insights → Recommendations
- **Project/Task Tracking**: Quarterly initiatives in `initiatives/YYYY-qN/`
- **Research & Learning**: Process meeting transcripts, external research
- **Report Generation**: Weekly updates, quarterly reviews
- **Stakeholder Communication**: Audience-appropriate messaging

---

## Available Specialized Agents

### 1. insights-analyst (`agents/insights-analyst.md`)

**Use for**:
- Analyzing metrics and data from project management tools
- Generating insights about team performance
- Root cause analysis of bottlenecks and process issues
- Researching best practices
- Proposing evidence-based improvements

**Typical Tasks**:
- "Analyze team X's cycle time trend for this quarter"
- "Research best practices for reducing project deviation"
- "Propose improvement for work aging issue"

---

### 2. communications-specialist (`agents/communications-specialist.md`)

**Use for**:
- Generating weekly updates for managers/leadership
- Drafting improvement proposals
- Writing announcements and documentation
- Applying style guides by audience

**Typical Tasks**:
- "Generate this week's update for my managers"
- "Draft proposal for new process improvement"
- "Write announcement for team channel"

---

### 3. meeting-processor (`agents/meeting-processor.md`)

**Use for**:
- Processing meeting transcripts into structured summaries
- Extracting ALL action items (explicit + implicit) with owners
- Mapping discussions to active initiatives
- Generating searchable meeting documentation

**Typical Tasks**:
- "Process this meeting transcript"
- "Extract action items from team sync"
- "Generate summary for 1-on-1 meeting"

---

## Agent Routing Rules

### When User Asks About...

| Topic | Agent | Keywords |
|-------|-------|----------|
| Metrics & Analysis | insights-analyst | "analyze", "metrics", "trend", "research", "propose improvement" |
| Communications | communications-specialist | "generate update", "draft proposal", "write message", "weekly update" |
| Meeting Processing | meeting-processor | "process transcript", "meeting summary", "extract action items" |

### Multi-Agent Tasks

**Analysis → Communication**:
1. insights-analyst → Analyze data, generate insights
2. communications-specialist → Create polished update for stakeholders

**Meeting → Communication → Action**:
1. meeting-processor → Process transcript, extract actions
2. communications-specialist → Generate follow-up recap

---

## Development Workflow

### Before Starting Any Task

1. **Read context first**: Check `/CLAUDE.md` for who you're assisting
2. **Understand requirements**: Goal, audience, expected output
3. **Choose right agent**: Use routing rules above

### During Execution

1. **Apply existing patterns**: Use templates from `context-prompts/templates/`
2. **Maintain structure**: Save in initiative folders, follow naming conventions
3. **Quality standards**: Proofread, check style guide compliance

### After Completion

1. **Update tracking**: Update weeklyLog if significant work done
2. **Git workflow**: Clear commit messages (WHAT and WHY)

---

## Key Workflows

### Weekly Batching (NOT Daily Discrete Tasks)

Work patterns:
- **Monday**: Process previous week's transcripts, plan week focus
- **Mid-week**: Continue in-progress work (multi-day tasks)
- **Friday**: Consolidate outputs, weekly review

### Template-First Approach

Always check existing templates before creating new structure:
1. Search `context-prompts/templates/` first
2. Apply relevant style guide by audience
3. Iterative refinement (not create-from-scratch)

---

## Directory Structure

```
├── .claude/
│   ├── CLAUDE.md              # THIS FILE (agent config)
│   ├── agents/                # Specialized agents
│   │   ├── insights-analyst.md
│   │   ├── communications-specialist.md
│   │   └── meeting-processor.md
│   ├── commands/              # Slash commands
│   │   ├── log-session.md
│   │   └── weekly-review.md
│   └── context/
│       └── README.md          # Context module organization
│
├── context-prompts/
│   ├── templates/             # Reusable templates
│   └── style-guides/         # Audience-specific styles
│
├── initiatives/
│   └── YYYY-qN/              # Quarterly initiatives
│
├── CLAUDE.md                  # Project context (read first!)
└── WORKFLOW-RULES.md          # Anti-duplication rules
```

---

## Critical Don'ts

- **Don't create new templates** without checking `context-prompts/templates/` first
- **Don't save plans to `.claude/plans/`** → Use initiative folders instead
- **Don't assume daily discrete tasks** → Work continues across days
- **Don't leave obsolete files** → Delete old versions when creating v2, v3

---

**Last Updated**: [DATE]
**Version**: 1.0
