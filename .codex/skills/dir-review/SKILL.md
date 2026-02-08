---
name: dir-review
description: Review code files in a specified directory, analyze code changes, and generate structured code reviews in docs/codex-review.md. Use when user types /dir-review, asks to review a directory, or specifies a directory path for code review.
---

# Directory Review Generator

Review all code files in a specified directory, analyze the code, and generate structured code reviews in `docs/codex-review.md` for planning and implementing fixes. This skill demonstrates understanding of Codex skills, directory-based code review workflows, and automated quality assurance.

## Workflow

1. **Identify directory**

   **User specifies directory path** (e.g., "review src/lib/orders", "/dir-review src/lib/orders")
   - Extract directory path from user input
   - Resolve relative paths to project root
   - Validate directory exists

3. **List code files**

   For the specified directory:
   - List all `.ts`, `.tsx`, `.js`, `.jsx` files recursively
   - Include subdirectories
   - Skip non-code files (`.md`, `.json`, `.config`, etc.)
   - Skip `node_modules`, `.next`, `.git` directories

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
   - **Consistency**: Follows project conventions, consistent patterns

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
   - If directory doesn't match any feature, use directory name as section title (e.g., "*N — Directory: src/lib/orders")

7. **Write to docs/codex-review.md**
   - If file exists, append new review sections after existing reviews
   - If file doesn't exist, create it with header `# Codex Code Review`
   - Each review gets a unique number using `*N` format (e.g., `*1`, `*2`)
   - Group issues by feature from `docs/steps.md` or by directory name

8. **Commit the review**
   - After writing to `docs/codex-review.md`, commit the changes immediately
   - **Extract directory path**: Use the directory path that was reviewed (e.g., `src/lib/orders`)
   - **Get review number**: Use the review number `*N` that was just created
   - **Commit message format**: `docs: add [directory] review *N` where `[directory]` is the reviewed directory path
   - **Example**: If reviewing `src/lib/orders` and creating review *7: `docs: add src/lib/orders review *7`
   - **Example**: If reviewing `src/app/api/students` and creating review *8: `docs: add src/app/api/students review *8`
   - Stage only `docs/codex-review.md` and commit: `git add docs/codex-review.md && git commit -m "docs: add [directory] review *N"`

## Severity Levels

- **CRITICAL**: Security issues, data loss risks, crashes
- **HIGH**: Logic errors, incorrect behavior, major performance issues
- **MEDIUM**: Code quality issues, maintainability concerns, minor bugs
- **LOW**: Style improvements, minor optimizations, suggestions

## Usage Examples

- `/dir-review src/lib/orders` - Review all files in src/lib/orders
- `/dir-review src/components/inventory` - Review inventory components
- `/dir-review src/app/api/orders` - Review orders API routes
- `review src/lib` - Review entire lib directory

## Quality Standards

Reviews should be:
- **Actionable**: Clear recommendations with specific fixes
- **Specific**: Point to exact line numbers and code snippets
- **Prioritized**: Critical → High → Medium → Low
- **Constructive**: Focus on improvements
- **Comprehensive**: Cover all code quality aspects

## Directory Handling

- **Recursive**: Reviews all subdirectories by default
- **File filtering**: Only `.ts`, `.tsx`, `.js`, `.jsx` files
- **Exclusions**: Automatically skips `node_modules`, `.next`, `.git`, `dist`, `build`
- **Path resolution**: Resolves relative paths to project root
