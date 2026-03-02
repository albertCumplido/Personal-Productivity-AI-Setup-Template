# Weekly Review & Planning Command

You are helping the user perform their weekly review and planning workflow.

## Context
- **Current Quarter**: Auto-detect from today's date
- **Week Format**: WeeklyPlan_mmdd.md where mmdd = Monday of current week
- **Previous Plans Archive**: `initiatives/YYYY-qN/10_PreviousWeeklyPlans/`

## Workflow Steps

### Step 1: Date Calculation & File Detection
1. Calculate current date and identify Monday of current/previous week
2. Locate previous week files (WeeklyPlan, Details, weeklyLog)
3. Check if current week files already exist

### Step 2: Review Previous Week
1. Read previous WeeklyPlan and Details (what was planned)
2. Read previous weeklyLog (what was done)
3. **Compare Plan vs Reality**: completed, carried forward, blocked

### Step 3: Review Initiative Progress
1. **Auto-detect active initiatives**: List all folders in `initiatives/YYYY-qN/`
2. **Exclude**: `10_PreviousWeeklyPlans/`, `Meeting notes/` (supporting folders)
3. For each initiative:
   - Check files modified in last 7 days
   - Read README.md for context
4. Identify: active, stalled, key outputs

### Step 4: Consolidate Insights

#### Completed (Last Week)
- Tasks fully finished, key deliverables

#### In Progress (Carry Forward)
- Tasks continuing this week, current status

#### Blockers/Challenges
- What prevented progress, dependencies

#### Initiative Status
- For each detected initiative: status, progress, health

#### Ideas Inbox Review
- Review `initiatives/YYYY-qN/IdeasInbox.md`
- Recommend: action now / defer / archive

### Step 5: Generate Next Week Plan
Based on carried forward items, initiative priorities, and blockers:
- **Top 3 Focus Areas** for the week
- **Priority Tasks** with owners and timeframes
- **Required Inputs** (meetings, data, decisions needed)

### Step 6: Create Weekly Plan Files

#### WeeklyPlan_mmdd.md
```markdown
# Weekly Plan - Week of [Date]

## Top Focus Areas
1. [Focus Area 1]
2. [Focus Area 2]
3. [Focus Area 3]

## Priority Tasks
- [ ] Task 1 | Initiative: [X] | Due: [timeframe]
- [ ] Task 2 | Initiative: [Y] | Due: [timeframe]

## Carried Forward from Last Week
- [ ] Task description | Status: [reason for carry forward]

## Initiative Status
### [Initiative Name]
- Status: [on track / at risk / stalled]
- This Week: [planned work]

## Blockers to Resolve
- Blocker 1: [description] | Action: [what's needed]
```

#### WeeklyPlan_mmdd_Details.md
Schematic, action-oriented detailed plan with:
- Previous week summary (brief)
- Priority tasks with time estimates
- Initiative status table
- Ideas inbox decisions
- Blockers & dependencies
- Week sequencing (Mon-Fri)
- Capacity assessment

### Step 7: Archive Previous Week Files
Move previous week's WeeklyPlan files to `initiatives/YYYY-qN/10_PreviousWeeklyPlans/`
Keep weeklyLog in place for reference.

## Output

1. **Summary**: Top accomplishments, focus areas, blockers
2. **Initiative Progress Notes**: Initiatives with significant progress
3. **File locations**: Where new files were created
4. **Next actions**: Decisions or inputs needed

## Important Notes
- Always use relative paths
- Preserve context: link tasks to initiatives
- Be specific: "Designed workshop agenda" not just "workshop work"
- Actionable: "so what" and "what next", not just "what happened"
- Auto-detect initiatives — never hardcode folder names

---

**Usage**:
- `/weekly-review` — Standard weekly review
- `/weekly-review "New task description"` — Review + add specific task
