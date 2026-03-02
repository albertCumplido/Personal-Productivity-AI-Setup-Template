# Context Modules

This directory contains modular context for on-demand loading.

## Why Modular Context?

Instead of loading everything into CLAUDE.md (which consumes tokens every session), organize context into modules that load only when needed. This can reduce token usage by 60-80% per session.

## Recommended Structure

```
context/
├── core/                    # Always-relevant context
│   ├── metrics-standards.md # Your team's metric definitions and thresholds
│   ├── team-overview.md     # Team structure, responsibilities
│   └── okr-framework.md     # Goal-setting framework
│
├── processes/               # Process-specific context
│   ├── jira-workflow.md     # Issue types, workflow states
│   └── documentation.md    # Documentation standards
│
└── initiative-types/        # On-demand by initiative category
    ├── metrics-analysis.md  # Analysis workflow, reporting
    ├── strategic-planning.md # Quarterly planning, OKRs
    └── improvements.md      # Process improvements, change management
```

## Loading Strategy

### Manual Loading
Reference modules in your prompts:
- `@.claude/context/core/metrics-standards.md`

### Auto-Loading (via /load-context)
Create a `/load-context` command that:
1. Detects initiative type from folder name/patterns
2. Loads relevant modules automatically

## How to Create a Context Module

1. **Identify repeated context**: What information do you reference across multiple sessions?
2. **Extract to module**: Create a focused markdown file (100-500 lines)
3. **Add to appropriate tier**: core (always useful), processes (when doing that process), initiative-types (for specific work)
4. **Reference from CLAUDE.md**: Add to the context modules section

## Example Module: Team Overview

```markdown
# Team Overview

## Teams
| Team | Focus | Size | Key Metrics |
|------|-------|------|-------------|
| Team Alpha | Backend services | 6 | Cycle time, uptime |
| Team Beta | Frontend | 5 | Release frequency, UX scores |
| Team Gamma | Data | 4 | Pipeline reliability, latency |

## Key Challenges
- Cross-team dependencies on shared services
- Balancing feature work vs technical debt
- Onboarding new team members efficiently

## Communication Channels
- #engineering-general: Company-wide
- #team-alpha, #team-beta, #team-gamma: Team-specific
- Weekly sync: Thursdays 10am
```

## Tips

- Keep modules focused — one topic per module
- Include practical examples, not just definitions
- Update modules when reality changes (quarterly review)
- Cross-reference between modules where relevant

---

**Created**: [DATE]
**Review cadence**: Quarterly
