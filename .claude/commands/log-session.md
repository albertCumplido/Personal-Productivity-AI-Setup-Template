# Log Session Command

You are helping the user capture what they worked on during this session in their weekly log.

## Context
- **Current Quarter**: Auto-detect from today's date
- **weeklyLog Location**: `initiatives/YYYY-qN/weeklyLog_mmdd.md` where mmdd = Monday of current week

## Workflow

### Step 1: Analyze Recent Session Activity
1. **Calculate current date and day of week**
2. **Identify current week's Monday** (format: mmdd)
3. **Check git activity** (last 2 hours):
   - Run `git log --since="2 hours ago" --name-status --oneline`
   - Run `git status` to see uncommitted changes
4. **Map files to initiatives**:
   - Scan modified files and identify which `initiatives/YYYY-qN/` folders they belong to

### Step 2: Generate Proposed Entry
Based on the analysis, create a proposed entry:

```markdown
## [Day] [Month] [Date]
- **[Initiative]**: [Concise description of work done]
  - Decision: [Key decision made, if significant]
  - Challenge: [Blocker/issue encountered, if any]
  - Reference: [Files modified or issue keys mentioned]
```

**Guidelines**:
- **Initiative**: Use folder name from `initiatives/YYYY-qN/`
- **Description**: Focus on "what" was accomplished, not just "files edited"
- **Decision**: Only include if there was a significant choice/direction change
- **Challenge**: Only include if there was a blocker or issue worth noting
- **Reference**: List 2-3 most relevant files (relative paths)

### Step 3: Present Proposal to User
Display the proposed entry and ask for review:
1. **Approve as-is** — proceed to write
2. **Modify** — provide corrections
3. **Add context** — provide additional info
4. **Skip** — cancel (no entry written)

### Step 4: Handle User Response
- If approved: write entry to weeklyLog
- If modifications provided: update and confirm
- If additional context: append and confirm
- If skip: acknowledge and exit

### Step 5: Write to weeklyLog
1. **Locate or create** `initiatives/YYYY-qN/weeklyLog_mmdd.md`
2. **Check if today's section exists**: append or create new day section
3. **Append the approved entry**
4. **Confirm to user**

## Important Notes
- Focus on substance over format — capture decisions and context
- Be concise: 2-4 lines per session
- Preserve user's voice when they add context
- Don't invent information — ask if unclear
- Multiple entries per day are fine

## Examples

### Single Initiative
```markdown
## Mon Jan 15
- **Project-Alpha**: Validated API integration for metrics extraction, confirmed data format
  - Decision: Use REST API instead of GraphQL for simpler implementation
  - Reference: initiatives/2026-q1/Project-Alpha/implementation-notes.md
```

### Multiple Initiatives
```markdown
## Tue Jan 16
- **Project-Alpha**: Completed dashboard design sections 1-3
  - Challenge: Need clearer scoring framework for prioritization
  - Reference: initiatives/2026-q1/Project-Alpha/dashboard-design.md
- **Process-Improvement**: Researched team training examples
  - Reference: initiatives/2026-q1/Process-Improvement/training-materials/
```

---

**Goal**: Maintain continuity across work sessions with minimal overhead. Propose smart defaults, respect corrections.
