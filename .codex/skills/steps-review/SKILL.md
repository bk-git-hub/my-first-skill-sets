---
name: steps-review
description: Review docs/steps.md to identify changed files, analyze code changes, and generate structured code reviews in docs/codex-review.md. Use when user types /steps-review, asks for code review based on steps.md, when reviewing steps.md changes, when planning fixes, or when user specifies step numbers or individual files. For directory-based reviews, use dir-review skill instead.
---

# Steps Review Generator

Analyze `docs/steps.md` to identify changed files, review the code, and generate structured code reviews in `docs/codex-review.md` for planning and implementing fixes. This skill demonstrates understanding of Codex skills, step-based workflows, and automated code review processes.

## Workflow

1. **Identify scope**

   **Option A: Review specific steps**
   - User specifies step numbers (e.g., "review step 3.1", "review steps 3.1, 3.2")
   - Read `docs/steps.md` and parse step entries matching `### Step X.Y:`
   - Extract file paths from `**Files:**` line under each step
   - Handle multiple files separated by commas
   - Handle directory paths (e.g., `src/lib/orders/`) by listing all `.ts`, `.tsx` files

   **Option B: Review specific files**
   - User specifies individual file paths (e.g., "review src/lib/orders.ts")
   - Use paths directly
   - **Note:** For directory reviews, use `dir-review` skill instead

   **Option C: Review all completed steps**
   - Read `docs/steps.md`
   - Find all steps with `**Status:** ✅ Completed`
   - Extract all file paths, expand directories, deduplicate

   **Default:** Review all completed steps if no specification

3. **Parse file paths from steps.md**

   Parse step format:
   ```
   ### Step X.Y: [Name]
   **Status:** ✅ Completed | ⬜ Not started | 🟡 In progress
   **Files:** `path/to/file.ts` or `path/to/dir/`
   ```

   Handle formats:
   - Single file: `src/lib/data.ts` → Read that file
   - Multiple files: `Button.tsx, Input.tsx, Select.tsx` → Read all
   - Directory: `src/lib/orders/` → List all `.ts`, `.tsx` files recursively

4. **Read files**

   For each file:
   - Read file content
   - Understand structure and logic
   - Check imports and dependencies

5. **Analyze code**

   Check each file for:

   - **Type Safety**: Proper TypeScript types, no `any`, type guards
   - **Error Handling**: Proper error handling, meaningful messages
   - **Code Organization**: Single-purpose functions, ≤150 lines for components
   - **Performance**: O(1) lookups with Map/Set, efficient algorithms
   - **Best Practices**: Next.js 16 patterns (async params), React 19 patterns, proper 'use client'
   - **Edge Cases**: Handles null/undefined, validates inputs, empty arrays/objects

6. **Generate review**

   Create or update `docs/codex-review.md`:

   - **Determine review number**: Count existing reviews in file, add 1
   - **Group by feature**: Map files to features from `docs/steps.md` (Feature 1, Feature 2, etc.)
   - **Format**: Use table format with columns: File | Issue | Severity | Action
   - **Review number format**: Use `*N` to distinguish from feature numbers `#N`

   ```markdown
   # Codex Code Review

   ## *1 — Feature 1: Size Matching API
   | File | Issue | Severity | Action |
   |------|-------|----------|--------|
   | src/lib/size-matching.ts | Missing input validation for measurements | HIGH | 📋 Pending |
   | src/app/api/sizes/match/route.ts | Error message not user-friendly | MEDIUM | 📋 Pending |

   ## *2 — Feature 2: Inventory Management API
   | File | Issue | Severity | Action |
   |------|-------|----------|--------|
   | src/lib/inventory.ts | Potential race condition in transferInventory | CRITICAL | 📋 Pending |
   | src/app/api/inventory/route.ts | Missing error handling for edge cases | MEDIUM | 📋 Pending |
   ```

   **Action states:**
   - `📋 Pending` - Not yet addressed
   - `🟡 In Progress` - Currently being fixed
   - `✅ Fixed` - Issue resolved
   - `⏭️ Skipped` - Intentionally not fixing

   **Severity levels:** CRITICAL | HIGH | MEDIUM | LOW

   **Grouping logic:**
   - Read `docs/steps.md` to identify which feature each file belongs to
   - Group files by feature (Feature 1, Feature 2, Feature 3, Feature 4)
   - If file appears in multiple features, use the first feature it appears in
   - If file doesn't match any feature, create "Other" section

7. **Write to docs/codex-review.md**
   - If file exists, append new review sections after existing reviews
   - If file doesn't exist, create it with header `# Codex Code Review`
   - Each review gets a unique number using `*N` format (e.g., `*1`, `*2`)
   - Group issues by feature from `docs/steps.md`

8. **Commit the review**
   - After writing to `docs/codex-review.md`, commit the changes immediately
   - **Extract step numbers**: Identify which steps were reviewed (e.g., 3.1, 3.2, 3.3, 3.4)
   - **Format step range**: If consecutive steps, use range format (e.g., "3.1-3.4"). If non-consecutive, use comma-separated list (e.g., "3.1, 3.3, 3.5")
   - **Get review number**: Use the review number `*N` that was just created
   - **Commit message format**: `docs: add step X.Y-Z.W review *N` (for ranges) or `docs: add step X.Y, X.Z review *N` (for lists)
   - **Example**: If reviewing steps 3.1, 3.2, 3.3, 3.4 and creating review *7: `docs: add step 3.1-3.4 review *7`
   - **Example**: If reviewing steps 2.1, 2.3, 2.5 and creating review *8: `docs: add step 2.1, 2.3, 2.5 review *8`
   - Stage only `docs/codex-review.md` and commit: `git add docs/codex-review.md && git commit -m "docs: add step X.Y-Z.W review *N"`

## Severity Levels

- **CRITICAL**: Security issues, data loss risks, crashes
- **HIGH**: Logic errors, incorrect behavior, major performance issues
- **MEDIUM**: Code quality issues, maintainability concerns, minor bugs
- **LOW**: Style improvements, minor optimizations, suggestions

## Usage Examples

- "Review step 3.1"
- "Review steps 4.2, 4.3, 4.4"
- "Review src/lib/orders"
- "Review src/app/api/orders/pickup/route.ts"
- "Review all completed steps"
- "Generate code review"

## Quality Standards

Reviews should be:
- **Actionable**: Clear recommendations with specific fixes
- **Specific**: Point to exact line numbers and code snippets
- **Prioritized**: Critical → High → Medium → Low
- **Constructive**: Focus on improvements
- **Comprehensive**: Cover all code quality aspects
