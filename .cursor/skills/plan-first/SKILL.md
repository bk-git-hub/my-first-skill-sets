---
name: plan-first
description: ALWAYS show implementation plan before creating, modifying, or writing ANY files (code, documentation, config, etc.). Use when starting new features, implementing requirements, creating documentation, modifying existing files, or when the user wants to review the approach before execution. Presents plan for approval, then proceeds with implementation only after confirmation.
---

# Plan-First Workflow

**MANDATORY RULE:** ALWAYS show a detailed implementation plan before creating, modifying, or writing ANY files. This includes code files, documentation files (MD), configuration files, scripts, and any other file operations. This allows you to review the approach, suggest changes, and approve the plan before Cursor proceeds.

## When to Apply

**This workflow is MANDATORY for:**
- Creating ANY new files (code, documentation, config, scripts, etc.)
- Modifying ANY existing files
- Writing code (TypeScript, JavaScript, Python, etc.)
- Creating documentation files (MD, TXT, etc.)
- Creating configuration files (JSON, YAML, etc.)
- Implementing new features
- Making significant changes
- Starting from requirements or specs
- Any multi-file or multi-step work
- When you want control over the approach

**Examples that REQUIRE a plan:**
- Creating `docs/WORKFLOW_REVIEW.md` → Show plan first
- Creating `src/components/Button.tsx` → Show plan first
- Modifying `package.json` → Show plan first
- Creating `scripts/test.js` → Show plan first
- Writing any code → Show plan first

## Plan Structure

**IMPORTANT:** Plans should focus on ONE step from `docs/steps.md`. Keep plans simple and focused.

Present plans using this concise format:

```markdown
## 🎯 Implementation Plan: [Step Name]

**Step:** [Step number] | **Files:** [1-3 files] | **Complexity:** Low | Medium | High

### Overview
[1 sentence summary - what this step accomplishes]

### Implementation

**File:** `path/to/file.ts`  
**Action:** Create | Modify | Delete

**What:**
- Change 1
- Change 2
- Change 3

**Why:**
Brief reasoning (1-2 sentences)

### Dependencies
- Depends on: [Step numbers if any]
- Enables: [Step numbers if any]

---

**Proceed?** (yes/no/modify)
```

**Keep plans simple:**
- Focus on ONE step from `docs/steps.md`
- 1-3 files maximum per step
- Skip "Key Decisions" unless truly significant
- Skip "Testing" section (assume standard verification)
- One sentence overview, not paragraphs

## Workflow Steps

### Phase 1: Analyze Request

When given a feature or requirement:

1. **Read context files**
   - **First check**: `docs/steps.md` (for current step details)
   - `docs/plan.md` or `docs/agentguide.md` (for feature context and details)
   - Relevant existing code
   - Related components

2. **Identify current step**
   - Find the next step marked as ⬜ (Not started) in `docs/steps.md`
   - Each step should be small (1-3 files max)
   - Focus on ONE step at a time

3. **Identify scope**
   - Which files need changes (from step description)
   - What new files are needed
   - What dependencies exist (check previous completed steps)

4. **Assess complexity**
   - Low: 1 file, straightforward logic (most steps should be Low)
   - Medium: 2-3 files, some complexity
   - High: 4+ files (consider splitting into smaller steps)

### Phase 2: Create Plan

Generate the implementation plan following the structure above.

**Plan Requirements:**
- ✅ Specific file paths
- ✅ Clear actions for each step
- ✅ Reasoning for key decisions
- ✅ Dependencies between steps
- ✅ Acknowledged trade-offs

**Avoid:**
- ❌ Vague descriptions
- ❌ Missing file paths
- ❌ Skipping rationale
- ❌ Ignoring alternatives

### Phase 3: Present Plan

Display the plan and explicitly ask:
```
**Proceed with this plan?** (yes/no/modify)
```

**CRITICAL: Wait for user response before creating, modifying, or writing ANY files.**

### Phase 4: Handle Response

Based on user input:

#### If "yes" or "proceed" or "looks good"
→ Execute the plan step by step

#### If "no" or "stop"
→ Ask what concerns exist, revise plan

#### If "modify" or specific feedback
→ Update plan based on feedback
→ Present revised plan
→ Ask for approval again

#### If user suggests changes
→ Incorporate suggestions
→ Present updated plan
→ Ask for approval

### Phase 5: Execute

Once approved:

1. **Update step status in steps.md**
   - Change status from ⬜ to 🟡 (In progress)
   - This tracks which step you're working on

2. **Implement the step**
   - Follow the plan sequentially
   - Check dependencies before starting
   - Keep it focused on the single step

3. **After implementation:**
   - **Run build** (if route.ts or tsx files changed): Execute `pnpm run build` to verify no errors
   - **Commit atomically**: One logical change per commit (see git-commit-convention skill)
   - **Update step status**: Change status from 🟡 to ✅ (Completed) in `docs/steps.md`

4. **Log decisions** (if significant)
   - Use decision-log skill for major choices
   - Document in `docs/DECISIONS.md`

5. **Update dev log** (after step completion)
   - Use dev-log skill
   - Document in `docs/DEVLOG.md`

6. **Verify completion**
   - Step is marked ✅ in `docs/steps.md`
   - Build passes (if applicable)
   - Commits are atomic
   - Matches the approved plan

7. **Move to next step**
   - Check `docs/steps.md` for next ⬜ step
   - Repeat process for next step

## Example Interaction

### User Request
```
Implement feature #1: user authentication
```

### Agent Response (Plan-First)

```markdown
## 🎯 Implementation Plan: Add Orders Logic

**Step:** 3.1 | **Files:** `src/lib/orders.ts` | **Complexity:** Medium

### Overview
Implement order management functions: generateOrderId, createPickupOrder, getOrder, getOrders, and updateOrderStatus.

### Implementation

**File:** `src/lib/orders.ts`  
**Action:** Create

**What:**
- generateOrderId(): format ORD-{timestamp}-{4-digit-random}
- createPickupOrder(): validate input, check inventory, deduct stock, create order
- getOrder() and getOrders(): query functions with filters
- updateOrderStatus(): validate transitions, restore inventory on cancel

**Why:**
Centralize order business logic. Pure functions for testability. Integrates with inventory management.

### Dependencies
- Depends on: Step 2.1 (inventory functions)
- Enables: Step 3.2, Step 3.3, Step 3.4

---

**Proceed?** (yes/no/modify)
```

### User: "yes"

### Agent Action
```
✅ Plan approved. Starting implementation...

Step 1: Creating authentication utilities...
[Creates /lib/auth.ts]

Step 2: Creating login API route...
[Creates /app/api/auth/login/route.ts]

[Continues through all steps...]

✅ Implementation complete. All 5 steps finished.
```

## Plan Complexity Guidelines

### Low Complexity (1-2 files)
- Brief plan (5-10 lines per step)
- Focus on what, less on why
- Quick approval expected

### Medium Complexity (3-5 files)
- Detailed plan (structure above)
- Include key decisions
- Show dependencies

### High Complexity (6+ files)
- Very detailed plan
- Include alternatives considered
- Highlight risks
- May suggest splitting into phases

## Special Cases

### Multiple Features
If user asks for multiple features:

```markdown
## 🎯 Implementation Plan: Multiple Steps

You requested multiple steps. Let's work on them one at a time.

**Current status from docs/steps.md:**
- Step 3.1: ⬜ Not started
- Step 3.2: ⬜ Not started
- Step 3.3: ⬜ Not started

**Recommended approach:** Implement one step at a time.

### Proposed sequence:
1. Step 3.1: Add Orders Logic (foundation)
2. Step 3.2: Add Pickup Order Creation API (depends on 3.1)
3. Step 3.3: Add Order Query API (depends on 3.1)

Should I show the detailed plan for Step 3.1 first?
```

**Always focus on ONE step at a time** - this keeps plans simple and manageable.

### Unclear Requirements
If requirements are vague:

```markdown
## ⚠️ Need Clarification

**Request:** "Add user management"

**Unclear aspects:**
1. Should this include CRUD operations? (Create, Read, Update, Delete)
2. Should users be able to edit their own profile only, or admin features too?
3. What user fields are needed? (name, email, avatar, role, etc.)

Please clarify so I can create an accurate implementation plan.
```

## Integration with Other Skills

Plan-first workflow triggers:
1. **Plan shown** → User approves
2. **Implementation** → Execute plan
   - **Build before commit**: Run `pnpm run build` after each logical change
   - **Atomic commits**: One logical change per commit (git-commit-convention skill)
   - **Auto-commit**: Commit immediately after file creation/modification
3. **Decision log** → Document major decisions (decision-log skill)
4. **Dev log** → Record what was done (dev-log skill)
5. **Commit** → Use feature number, build first, atomic commits (git-commit-convention skill)
6. **Component organization** → Place components in domain folders (component-architecture skill)

## Integration with Other Documents

This workflow integrates with:
- `docs/steps.md` - **Primary reference** - Shows current step and progress
- `docs/plan.md` or `docs/agentguide.md` - Shows feature context and details
- `docs/DECISIONS.md` - Shows WHY choices were made
- `docs/DEVLOG.md` - Shows WHEN things were done

**Workflow:**
1. Check `docs/steps.md` for next step
2. Read step details from `docs/steps.md`
3. Read feature context from `docs/agentguide.md` if needed
4. Create plan for that ONE step
5. Implement step
6. Update `docs/steps.md` status (⬜ → 🟡 → ✅)
7. Update `docs/DECISIONS.md` if significant decisions
8. Update `docs/DEVLOG.md` after completion
9. Move to next step

## Benefits for Evaluation

This workflow shows judges:
- Systematic thinking before coding
- Understanding of dependencies
- Awareness of trade-offs
- Ability to evaluate alternatives
- Controlled AI assistance (human oversight)

## Tips

### For Quick Changes
If user explicitly says "just do it" or "no need for plan", you can skip the plan ONLY for:
- Single file changes (and user explicitly waived the plan)
- Trivial updates (and user explicitly waived the plan)
- Bug fixes under 10 lines (and user explicitly waived the plan)

**Default behavior:** ALWAYS show a plan unless the user explicitly waives it.

### For Learning
Plans help you understand:
- What files will be affected
- Why certain approaches are chosen
- What trade-offs exist
- How pieces fit together

### Iteration
Plans can be revised. Don't hesitate to ask for modifications if something seems wrong.
