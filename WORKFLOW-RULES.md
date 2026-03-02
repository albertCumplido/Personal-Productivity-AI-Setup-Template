# Workflow Rules - Personal Productivity

## File Structure

### Weekly Level (Centralized)
- **WeeklyPlan_mmdd_Details.md**: What I'm doing THIS week (plan + progress)
- **weeklyLog_mmdd.md**: What I did each day (session log)
- **Frequency**: Weekly (start + end of week)

### Initiative Level (Distributed)
- **Implementation.md**: Full project state (technical, detailed)
  - Frequency: Ad-hoc (important milestones only)
  - Detail level: Very High
- **README.md**: Executive summary (overview, low detail)
  - Frequency: Rarely (start, end)
  - Detail level: Low

---

## Update Flow

### During the Week
1. Update `WeeklyPlan_mmdd_Details.md` as tasks are completed
2. Use `/log-session` to capture decisions in `weeklyLog_mmdd.md`

### When Completing an Important Milestone
1. Update the initiative's `Implementation.md`
2. Mark phase complete, add technical notes
3. **Trigger**: When completing a phase, not each individual task

### End of Week (Friday)
1. Run `/weekly-review`
2. Review "Initiatives Progress Notes" (initiatives with significant progress)
3. Decide whether to update Implementation.md based on progress

---

## Golden Rule: No Duplication

- **WeeklyPlan**: "This week I completed task X of initiative Y"
- **Implementation.md**: "Phase 4 completed - Dashboard live (6 queries implemented)"
- **DO NOT copy**: Individual checkboxes between both files

---

## When to Update Implementation.md

### YES, update when:
- Completing an important phase (e.g., Phase 3 of 6)
- Dashboard/product goes to production
- Significant technical change
- Milestone that closes multiple tasks

### NO, don't update for:
- Individual task completed
- Small commit
- Weekly progress update
- Minor documentation change

---

## Useful Commands

- `/weekly-review`: Weekly review + next week plan generation
- `/log-session`: Capture current session work

---

## Significant Progress (Alert Criteria)

An initiative has "significant progress" when:
- 3+ tasks completed this week
- OR important files created (README, Implementation, dashboards)
- OR status change (in-progress → completed/milestone)

When this happens, `/weekly-review` alerts to consider updating initiative files.

---

**Last Updated**: [DATE]
