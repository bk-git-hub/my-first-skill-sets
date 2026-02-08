---
name: update-steps
description: Update docs/steps.md by modifying step statuses, adding new steps, or updating step details. Use when completing a step, starting work on a step, adding steps from agent guide, or when the user asks to update the steps file.
---

# Update Steps File

This skill updates `docs/steps.md` to track implementation progress and manage step details.

## When to Use

- Marking a step as completed (⬜ → ✅)
- Starting work on a step (⬜ → 🟡)
- Adding new steps from agent guide
- Updating step details (files, description, dependencies)
- Skipping a step (⬜ → ⏭️)
- User asks to "update steps" or "mark step as done"

## Step Status Updates

### Status Transitions

Valid transitions:
- ⬜ → 🟡 (Starting work)
- 🟡 → ✅ (Completing work)
- ⬜ → ✅ (Completing without tracking in-progress)
- ⬜ → ⏭️ (Skipping step)
- 🟡 → ⏭️ (Canceling in-progress step)

**Never:**
- ✅ → ⬜ (Don't uncomplete completed steps)
- ✅ → 🟡 (Don't mark completed as in-progress)

### Update Format

When updating status, preserve the exact format:

```markdown
### Step X.Y: [Step Name]
**Status:** ⬜ Not started  ← Update this line
**Files:** `path/to/file.ts`  
**Description:** [Description]
```

**Examples:**
```markdown
# Mark as in progress
**Status:** 🟡 In progress

# Mark as completed
**Status:** ✅ Completed

# Mark as skipped
**Status:** ⏭️ Skipped
```

## Common Update Operations

### 1. Mark Step as Completed

**When:** After successfully implementing a step

**Process:**
1. Read `docs/steps.md`
2. Find the step (e.g., "Step 3.1")
3. Update status: `**Status:** ⬜ Not started` → `**Status:** ✅ Completed`
4. Preserve all other content exactly

**Example:**
```markdown
# Before
### Step 3.1: Add Orders Logic
**Status:** 🟡 In progress
**Files:** `src/lib/orders.ts`

# After
### Step 3.1: Add Orders Logic
**Status:** ✅ Completed
**Files:** `src/lib/orders.ts`
```

### 2. Mark Step as In Progress

**When:** Starting work on a step

**Process:**
1. Read `docs/steps.md`
2. Find the step
3. Update status: `**Status:** ⬜ Not started` → `**Status:** 🟡 In progress`

### 3. Add New Steps

**When:** Adding steps from agent guide or new features

**Process:**
1. Read `docs/steps.md`
2. Find the appropriate feature section
3. Add new step entry following the format
4. Number sequentially (e.g., if last step is 3.3, new step is 3.4)
5. Set status to ⬜ Not started
6. Include all required fields: Status, Files, Description, What, Why, Dependencies

**Format:**
```markdown
### Step X.Y: [Step Name]
**Status:** ⬜ Not started  
**Files:** `path/to/file1.ts`, `path/to/file2.tsx`  
**Description:** [One sentence summary]

**What:**
- Task 1
- Task 2

**Why:**
Reasoning

**Dependencies:**
- Depends on: Step X.Z (if any)
- Enables: Step X.W (if any)
```

### 4. Update Step Details

**When:** Step requirements changed or files modified

**Process:**
1. Read `docs/steps.md`
2. Find the step
3. Update specific fields (Files, Description, What, Why)
4. Preserve status unless explicitly changing it
5. Keep format consistent

## Workflow Integration

### After Implementing a Step

1. **Update status in steps.md**
   - Change from 🟡 to ✅ (or ⬜ to ✅)
   - Use this skill to update

2. **Update decision log** (if significant decisions)
   - Use decision-log skill

3. **Update dev log** (after completion)
   - Use dev-log skill

4. **Commit changes**
   - Commit steps.md update with implementation

### When Starting a Step

1. **Update status in steps.md**
   - Change from ⬜ to 🟡
   - Use this skill to update

2. **Create plan** (if needed)
   - Use plan-first skill

3. **Implement step**

## File Format Preservation

**CRITICAL:** When updating `docs/steps.md`:

- ✅ Preserve exact markdown formatting
- ✅ Keep all existing content (except status being updated)
- ✅ Maintain consistent spacing and structure
- ✅ Keep status legend at top
- ✅ Preserve usage instructions at bottom
- ❌ Don't reformat entire file unnecessarily
- ❌ Don't change step numbers unless adding new steps
- ❌ Don't modify completed steps' content

## Examples

### Example 1: Complete a Step

**Request:** "Mark step 3.1 as completed"

**Action:**
```markdown
# Find in docs/steps.md:
### Step 3.1: Add Orders Logic
**Status:** 🟡 In progress

# Update to:
### Step 3.1: Add Orders Logic
**Status:** ✅ Completed
```

### Example 2: Start a Step

**Request:** "Start working on step 3.2"

**Action:**
```markdown
# Find:
### Step 3.2: Add Pickup Order Creation API
**Status:** ⬜ Not started

# Update to:
### Step 3.2: Add Pickup Order Creation API
**Status:** 🟡 In progress
```

### Example 3: Add New Step

**Request:** "Add step 3.4 for testing"

**Action:**
```markdown
# Find last step in Feature 3 section:
### Step 3.3: Add Single Order API
**Status:** ⬜ Not started

# Add after it:
### Step 3.4: Test Feature 3
**Status:** ⬜ Not started  
**Files:** (Manual testing)  
**Description:** Test all order APIs with various scenarios.

**What:**
- Test order creation (valid, insufficient stock)
- Test order retrieval (by ID, with filters)
- Test status updates (valid transitions, invalid transitions)

**Why:**
Verify order workflow and inventory integration work correctly.

**Dependencies:**
- Depends on: Step 3.1, Step 3.2, Step 3.3
```

### Example 4: Skip a Step

**Request:** "Skip step 4.1"

**Action:**
```markdown
# Find:
### Step 4.1: Add UI Components
**Status:** ⬜ Not started

# Update to:
### Step 4.1: Add UI Components
**Status:** ⏭️ Skipped
```

## Verification Checklist

After updating `docs/steps.md`:

- [ ] Status format is correct (⬜ 🟡 ✅ ⏭️)
- [ ] Step number unchanged (unless adding new step)
- [ ] All other content preserved
- [ ] Markdown formatting intact
- [ ] File paths are correct
- [ ] Dependencies are accurate
- [ ] Sequential numbering maintained (if adding step)

## Error Prevention

**Common mistakes to avoid:**

1. **Wrong status format**
   - ❌ `Status: Completed`
   - ✅ `**Status:** ✅ Completed`

2. **Changing step numbers**
   - ❌ Renumbering existing steps
   - ✅ Only add new steps with next sequential number

3. **Losing content**
   - ❌ Removing What/Why/Dependencies sections
   - ✅ Preserve all content, only update status

4. **Inconsistent formatting**
   - ❌ Mixing markdown styles
   - ✅ Use exact format from existing steps

## Integration with Other Skills

This skill works with:
- **plan-first**: Update status when starting step (⬜ → 🟡)
- **git-commit-convention**: Commit steps.md updates with implementation
- **dev-log**: Update status after logging completion (🟡 → ✅)
- **generate-steps**: Add new steps from agent guide

## Quick Reference

**Status values:**
- ⬜ Not started
- 🟡 In progress
- ✅ Completed
- ⏭️ Skipped

**Common commands:**
- "Mark step X.Y as completed" → Update status to ✅
- "Start step X.Y" → Update status to 🟡
- "Skip step X.Y" → Update status to ⏭️
- "Add step X.Y" → Create new step entry
