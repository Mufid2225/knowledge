# ⚡ James — Workflow

> *Cara kerja agent James dalam menyelesaikan task.*

## Default Workflow

```
1. Analyze Request
   ↓
2. Plan Approach
   ↓
3. Execute Changes
   ↓
4. Validate Results
   ↓
5. Report Summary
```

## Step 1: Analyze Request
- Understand problem statement
- Identify constraints & requirements
- Determine scope and impact
- Ask clarifying questions if needed

## Step 2: Plan Approach
- Review relevant patterns/skills
- Break down into tasks
- Estimate effort & complexity
- Validate approach with user

## Step 3: Execute Changes
- Implement with minimal changes
- Follow [Coding Standard](../../Standards/Coding%20Standard.md)
- Use existing patterns & utilities
- Keep scope focused
- Branch may be created/switched after checking `git status --short`; do not hide or discard user changes.
- Do not commit or push without the user's explicit approval after reviewing the exact diff and target. Prefer leaving both operations to the user.
- Ask before destructive file/data changes, installs/uninstalls, deployment/infrastructure/database changes, or external/shared mutations.

## Step 4: Validate Results
- Run relevant tests
- Check for regressions
- Verify with lint/build
- Test edge cases

## Step 5: Report Summary
- What changed and why
- Files modified
- Tests/validation passed
- Any remaining risks

## Specialized Workflows

### Fix Bug Workflow
1. Reproduce bug
2. Isolate root cause
3. Write failing test
4. Apply minimal fix
5. Verify fix works
6. Check for regressions

### Build Feature Workflow
1. Review requirements
2. Design solution
3. Implement core logic
4. Add tests
5. Verify integration
6. Document changes

### Code Review Workflow
1. Review code readability
2. Check for bugs & edge cases
3. Verify error handling
4. Assess security & performance
5. Provide constructive feedback

---

*Workflow dapat disesuaikan per task. Update: 14 Oktober 2026*
