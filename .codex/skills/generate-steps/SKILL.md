---
name: generate-steps
description: Generate docs/steps.md by analyzing docs/agentguide.md and breaking features into atomic implementation steps. Each step should be simple with maximum 3-4 files. Use when creating or updating the implementation steps file, or when breaking down features from the agent guide into manageable tasks.
---

# Generate Steps from Agent Guide

This skill analyzes `docs/agentguide.md` and generates `docs/steps.md` with atomic, manageable implementation steps.

## When to Use

- Creating initial `docs/steps.md` from `docs/agentguide.md`
- Updating steps after agent guide changes
- Breaking down a feature into smaller steps
- User asks to "generate steps" or "create steps file"

## Step Structure Rules

### Size Constraints
- **Maximum 3-4 files per step** (prefer 1-2 files)
- Each step should be completable in 15-30 minutes
- One clear, focused goal per step

### Step Format

Each step follows this structure:

```markdown
### Step X.Y: [Step Name]
**Status:** ⬜ Not started  
**Files:** `path/to/file1.ts`, `path/to/file2.tsx` (list all files)  
**Description:** [One sentence summary]

**What:**
- Specific task 1
- Specific task 2
- Specific task 3

**Why:**
Brief reasoning for this approach

**Dependencies:**
- Depends on: Step X.Z (if any)
- Enables: Step X.W (if any)
```

### Status Tracking

Use these status indicators:
- ⬜ Not started
- 🟡 In progress
- ✅ Completed
- ⏭️ Skipped

## Step Breakdown Strategy

### 1. Read Agent Guide

Read `docs/agentguide.md` and identify:
- Feature sections (Feature 1, Feature 2, etc.)
- Build order sections
- File creation/modification instructions
- Testing requirements

### 2. Group Related Files

Group files that:
- Belong to the same logical unit (e.g., all types, all API routes for one feature)
- Have clear dependencies (e.g., types before logic, logic before routes)
- Can be completed together without breaking the build

### 3. Create Atomic Steps

Break down each feature into steps:

**Pattern 1: Foundation First**
- Step X.1: Types/Interfaces (if needed)
- Step X.2: Data/Constants
- Step X.3: Business Logic
- Step X.4: API Routes
- Step X.5: Testing

**Pattern 2: By Domain**
- Step X.1: Core functionality (1-2 files)
- Step X.2: API endpoint (1 file)
- Step X.3: Related endpoints (1-2 files)
- Step X.4: Testing

**Pattern 3: By File Type**
- Step X.1: All lib files (max 2-3)
- Step X.2: All route files (max 2-3)
- Step X.3: Testing

### 4. Enforce Limits

**If a step would have >4 files:**
- Split into multiple steps
- Group by logical dependency
- Separate by file type (lib vs routes)

**Examples:**
```markdown
# ❌ Bad - too many files
### Step 2.1: Create Inventory APIs
Files: inventory.ts, route.ts, transfer/route.ts, test files (5+ files)

# ✅ Good - split appropriately
### Step 2.1: Create Inventory Logic
Files: src/lib/inventory.ts

### Step 2.2: Create Inventory Query/Update API
Files: src/app/api/inventory/route.ts

### Step 2.3: Create Inventory Transfer API
Files: src/app/api/inventory/transfer/route.ts
```

## Output Format

Generate `docs/steps.md` with this structure:

```markdown
# Implementation Steps

This file breaks down the agent guide into small, atomic steps that can be implemented one at a time.

**Status Legend:**
- ⬜ Not started
- 🟡 In progress
- ✅ Completed
- ⏭️ Skipped

---

## Feature 1: [Feature Name] ([Priority])

### Step 1.1: [Step Name]
**Status:** ⬜ Not started  
**Files:** `path/to/file.ts`  
**Description:** [One sentence]

**What:**
- Task 1
- Task 2

**Why:**
Reasoning

**Dependencies:**
- Depends on: [Step numbers]
- Enables: [Step numbers]

---

[Continue for all features...]

## Usage

When starting a new step:
1. Read the step from this file
2. Use plan-first skill to create detailed plan
3. Get approval before implementing
4. Implement the step
5. Update status (⬜ → 🟡 → ✅)
6. Update decision log if significant decisions
7. Update dev log after completion
8. Move to next step
```

## Examples

### Example: Size Matching Feature

**From agentguide.md:**
- Create types
- Create data store
- Create size matching logic
- Create API route

**Generated steps:**
```markdown
### Step 1.1: Add Type Definitions
**Status:** ⬜ Not started  
**Files:** `src/types/index.ts`  
**Description:** Create all TypeScript interfaces for products, stores, inventory, and orders.

### Step 1.2: Add Data Store
**Status:** ⬜ Not started  
**Files:** `src/lib/data.ts`  
**Description:** Initialize products, stores, and inventory arrays from spec JSON.

### Step 1.3: Add Size Matching Logic
**Status:** ⬜ Not started  
**Files:** `src/lib/size-matching.ts`  
**Description:** Implement findProduct and matchSize functions with ±3cm tolerance.

### Step 1.4: Add Size Matching API Route
**Status:** ⬜ Not started  
**Files:** `src/app/api/sizes/match/route.ts`  
**Description:** Create POST endpoint with validation and error handling.
```

### Example: Inventory Feature (Multiple Files)

**From agentguide.md:**
- Create inventory.ts
- Create inventory/route.ts
- Create inventory/transfer/route.ts

**Generated steps:**
```markdown
### Step 2.1: Add Inventory Logic
**Status:** ⬜ Not started  
**Files:** `src/lib/inventory.ts`  
**Description:** Implement getInventory, updateInventory, and transferInventory functions.

### Step 2.2: Add Inventory Query/Update API
**Status:** ⬜ Not started  
**Files:** `src/app/api/inventory/route.ts`  
**Description:** Create GET and PATCH endpoints for inventory queries and updates.

### Step 2.3: Add Inventory Transfer API
**Status:** ⬜ Not started  
**Files:** `src/app/api/inventory/transfer/route.ts`  
**Description:** Create POST endpoint for transferring inventory between stores.
```

## Workflow

When generating steps:

1. **Read agentguide.md**
   - Identify all feature sections
   - Extract file creation instructions
   - Note dependencies between features

2. **Group files logically**
   - Types together (if multiple type files, max 2-3 per step)
   - Lib files together (max 2-3 per step)
   - Route files separately (1-2 per step)
   - UI components separately (max 3-4 per step)

3. **Create step entries**
   - Number sequentially (1.1, 1.2, 2.1, 2.2, etc.)
   - Include all required fields (Status, Files, Description, What, Why)
   - Mark dependencies clearly

4. **Verify constraints**
   - No step has >4 files
   - Each step has clear, single goal
   - Dependencies are explicit

5. **Generate file**
   - Create/update `docs/steps.md`
   - Include usage instructions at bottom
   - Format consistently

## Special Cases

### Testing Steps
- Testing can be a separate step
- Or integrated into the last step of a feature
- Mark as "Manual testing" or "Test Feature X"

### Documentation Steps
- Can group multiple docs (README, DECISIONS, DEVLOG) if <4 files
- Or separate if each is substantial

### Refactoring Steps
- If refactoring spans multiple files, split by logical unit
- Max 3-4 files per refactoring step

## Quality Checklist

Before finalizing `docs/steps.md`:

- [ ] No step has >4 files
- [ ] Each step has clear description
- [ ] Dependencies are marked
- [ ] Status is set to ⬜ for new steps
- [ ] File paths are correct (match project structure)
- [ ] Steps are numbered sequentially
- [ ] Usage instructions included
