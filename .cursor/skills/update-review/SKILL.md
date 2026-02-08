---
name: update-review
description: Update action states in docs/codex-review.md after fixing or skipping review issues. Use when user fixes a review issue, skips an issue, marks an issue as in progress, or asks to update review status.
---

# Update Review Status

Update action states in `docs/codex-review.md` after addressing review issues. This skill tracks which review issues have been fixed, skipped, or are in progress.

## When to Use

- User fixes a review issue and commits the change
- User decides to skip an issue
- User starts working on an issue (mark as in progress)
- User asks to update review status
- After committing fixes that address review issues

## Action States

- `📋 Pending` - Not yet addressed (default)
- `🟡 In Progress` - Currently being fixed
- `✅ Fixed` - Issue resolved (update after commit)
- `⏭️ Skipped` - Intentionally not fixing

## Workflow

### 1. Identify What to Update

**Option A: User specifies**
- User says: "mark *1, src/lib/size-matching.ts as fixed"
- User says: "skip the HIGH severity issue in *2"
- User says: "update review status for my last commit"

**Option B: Auto-detect from commit**
- Read recent commit message
- If commit includes `*N`, find matching issues
- Match files changed in commit to review issues
- Update corresponding action states

**Option C: File-based matching**
- User fixes a file that has review issues
- Match file path to review table entries
- Update all issues for that file

### 2. Read docs/codex-review.md

- Read the entire file
- Parse review sections (`*1`, `*2`, etc.)
- Parse table rows to find matching issues
- Identify file path, issue description, severity

### 3. Match Issues

Match criteria (in order of priority):
1. **Exact match**: Review number + File path + Issue description
2. **File + Review**: Review number + File path (if only one issue for that file)
3. **File only**: File path (if unique across all reviews)
4. **Commit message**: Extract review number from `*N` in commit message

### 4. Update Action State

Update the Action column in the table:

```markdown
## *1 — Feature 1: Size Matching API
| File | Issue | Severity | Action |
|------|-------|----------|--------|
| src/lib/size-matching.ts | Missing input validation | HIGH | ✅ Fixed |
| src/app/api/sizes/match/route.ts | Error message not user-friendly | MEDIUM | 📋 Pending |
```

**Update rules:**
- Change `📋 Pending` → `✅ Fixed` when issue is resolved
- Change `📋 Pending` → `⏭️ Skipped` when intentionally not fixing
- Change `📋 Pending` → `🟡 In Progress` when starting work
- Change `🟡 In Progress` → `✅ Fixed` when completed

### 5. Write Updated File

- Preserve all formatting and structure
- Only update Action column values
- Keep all other columns unchanged
- Maintain table alignment

## Examples

### Example 1: Mark Issue as Fixed

**User:** "I fixed the input validation issue in *1"

**Process:**
1. Read `docs/codex-review.md`
2. Find `*1` section
3. Find row with "Missing input validation" issue
4. Update Action: `📋 Pending` → `✅ Fixed`
5. Write updated file

**Result:**
```markdown
| src/lib/size-matching.ts | Missing input validation | HIGH | ✅ Fixed |
```

### Example 2: Auto-Update from Commit

**Commit message:** `fix(#1): add input validation *1`

**Process:**
1. Extract review number: `*1`
2. Read `docs/codex-review.md`
3. Find `*1` section
4. Match file changed: `src/lib/size-matching.ts`
5. Find matching issue(s) for that file
6. Update Action: `⬜ Pending` → `✅ Fixed`
7. Write updated file

### Example 3: Skip Issue

**User:** "Skip the MEDIUM severity issue in *2 for the API route"

**Process:**
1. Read `docs/codex-review.md`
2. Find `*2` section
3. Find MEDIUM severity issue for API route
4. Update Action: `📋 Pending` → `⏭️ Skipped`
5. Write updated file

### Example 4: Mark as In Progress

**User:** "I'm working on the CRITICAL issue in *1"

**Process:**
1. Read `docs/codex-review.md`
2. Find `*1` section
3. Find CRITICAL severity issue
4. Update Action: `📋 Pending` → `🟡 In Progress`
5. Write updated file

## Integration with Git Commits

This skill works with `git-commit-convention` skill:

1. User commits fix with `*N` in commit message
2. `update-review` skill detects the commit
3. Automatically updates corresponding review issues
4. Marks issues as `✅ Fixed`

## Workflow Integration

The review workflow is:

1. **Generate review**: `/steps-review` or `/dir-review` creates `docs/codex-review.md`
2. **Plan fixes**: Use `plan-first` skill to create implementation plan
3. **User decides**: Choose what to fix and what to skip
4. **Apply changes**: Implement fixes based on plan
5. **Commit**: Use `git-commit-convention` with `*N` format
6. **Update review**: `update-review` skill marks issues as `✅ Fixed` or `⏭️ Skipped`

## File Format Preservation

**CRITICAL:** When updating, preserve:
- Table structure and alignment
- All existing columns (File, Issue, Severity)
- Review section headers
- Markdown formatting
- Empty lines between sections

**Only change:** Action column values

## Error Handling

- **Review not found**: Report error, don't modify file
- **Issue not found**: Report error, suggest similar issues
- **Multiple matches**: Ask user to specify which issue
- **File doesn't exist**: Create file with header `# Codex Code Review`

## Usage Examples

- "Mark *1 issues as fixed"
- "Skip the HIGH severity issue in *2"
- "Update review status for my last commit"
- "I fixed src/lib/size-matching.ts, update the review"
- "Mark *1 as in progress"
