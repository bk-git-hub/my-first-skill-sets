---
name: git-commit-convention
description: Generate conventional commit messages with feature tracking. Use when creating commits, after completing work, or when the user asks to commit changes. Automatically references feature numbers from docs/plan.md or docs/agentguide.md.
---

# Git Commit Convention

Generate commit messages following conventional commit format with feature tracking.

## Commit Message Format

```
<type>(#<feature-number>): <description> *N

[optional body]
```

**Review number format:** `*N` - Optional, include when fixing issues from `docs/codex-review.md`. Uses `*N` to distinguish from feature numbers `#N`.

## Commit Types

| Type       | Use For                                          |
| ---------- | ------------------------------------------------ |
| `feat`     | New feature or functionality                     |
| `fix`      | Bug fixes or error corrections                   |
| `refactor` | Code restructuring (no behavior change)          |
| `docs`     | Documentation changes                            |
| `style`    | Formatting, whitespace, styling (no code change) |
| `test`     | Adding or updating tests                         |
| `chore`    | Build process, dependencies, tooling             |
| `perf`     | Performance improvements                         |
| `ci`       | CI/CD configuration changes                      |
| `build`    | Build system or external dependencies            |

## Feature Number Detection

Before creating commits:

1. Check if `docs/plan.md` or `docs/agentguide.md` exists
2. If exists, read the file and extract feature numbers
3. Match the current changes to the relevant feature number
4. Include `#<number>` in the commit message

## Review Number Detection (Optional)

When fixing issues from code reviews:

1. Check if `docs/codex-review.md` exists
2. If exists, read the file to identify which review(s) the changes address
3. Include `*N` in the commit message when fixing review issues
4. Multiple reviews: `*1, *2` or just the primary review number
5. **Format distinction**: Use `*N` for reviews, `#N` for features

### Feature Extraction Examples

From `docs/plan.md`:

```markdown
### 기능 1: 사용자 인증 [MUST]
### 기능 2: 데이터 대시보드 [SHOULD]
```

From `docs/agentguide.md`:

```markdown
### 1. User Authentication
### 2. Data Dashboard
```

Match changes to feature context and use that number.

## Commit Message Rules

### Description Guidelines

- Use imperative mood: "add" not "added" or "adds"
- Keep under 72 characters
- No period at the end
- Be specific about what changed

### Body Guidelines (optional)

- Explain **why** the change was made
- Include context that isn't obvious from code
- Reference issues or tickets if relevant
- Separate from description with blank line

## Examples

### With Feature Number

```bash
feat(#1): add JWT-based authentication flow

Implement login and registration endpoints with token generation.
Password hashing uses bcrypt with 10 salt rounds.
```

```bash
fix(#2): correct date formatting in timezone conversion *1

Dashboard was showing incorrect dates for users in non-UTC zones.
Now consistently uses UTC timestamps across the application.
```

```bash
refactor(#1): extract auth utilities to separate module *2

Move JWT and bcrypt logic from route handlers to /lib/auth.ts
for better testability and reuse.
```

### With Review Number (Fixing Review Issues)

```bash
fix(#1): add input validation for measurements *1

Addresses HIGH severity issue from *1.
Add validation for chest, waist, hip measurements.
```

```bash
refactor(#2): improve error messages in inventory API *1 *2

Fixes MEDIUM severity issues from multiple reviews.
Error messages now include specific field names and validation rules.
```

### Without Feature Number (if no plan exists)

```bash
feat: add user authentication flow

Implement JWT-based login and registration with password hashing.
```

```bash
docs: add setup instructions to README

Include prerequisites, installation steps, and dev server commands.
```

## Pre-Commit Checklist (MANDATORY)

**CRITICAL:** Before committing changes, follow this checklist:

1. **Verify atomic commits**: Ensure this commit contains only ONE logical change
   - ❌ **WRONG**: Mixing implementation + refactoring in one commit
   - ❌ **WRONG**: Multiple unrelated features in one commit
   - ✅ **CORRECT**: One feature implementation per commit
   - ✅ **CORRECT**: One refactoring change per commit
   - ✅ **CORRECT**: One bug fix per commit
   - ✅ **CORRECT**: Documentation-only commits (no build needed)

2. **Check file changes**: Review `git status` to ensure only related files are staged
   - If multiple logical changes exist, split into separate commits
   - Each commit should tell a single, complete story

## Optional Build Verification

**Builds are OPTIONAL and only run when explicitly requested by the user.**

### When to Build

- **Only build when user explicitly asks**: "build", "test build", "verify build", "check build"
- **Never build automatically** unless user requests it
- User may request build after multiple commits or at specific checkpoints

### Build Process (When Requested)

When user explicitly requests a build:

1. **Run build**: Execute `pnpm run build` (or `npm run build`)
2. **If build fails**: Report errors to user, do not commit broken code
3. **If build passes**: Inform user, proceed with commit if pending

### Examples

```bash
# Commit without build (default)
git add src/lib/orders.ts
git commit -m "feat(#3): add orders logic"
# No build - user didn't ask

# User requests build
User: "build and commit"
→ Run: pnpm run build
→ If passes: git commit -m "..."
→ If fails: Report errors, don't commit
```

## Atomic Commit Rule

**MANDATORY:** Each commit must represent ONE logical change.

### Examples of Atomic Commits

✅ **Good - Single logical change:**

```bash
feat(#10): add pickup order creation page
# Only includes: page.tsx + form components
```

✅ **Good - Separate refactoring:**

```bash
refactor(#10): split OrderCreationForm into container/presentational pattern
# Only includes: component splitting (no new features)
```

✅ **Good - Separate organization:**

```bash
refactor: organize components into domain folders
# Only includes: moving files to /orders/ and /inventory/
```

❌ **Bad - Mixed changes:**

```bash
feat(#10): add order page and refactor components
# Includes: new feature + refactoring (TWO logical changes)
```

### How to Split Non-Atomic Commits

If you have multiple logical changes:

1. **Reset staging area**: `git reset HEAD .`
2. **Stage first logical change**: `git add [files-for-change-1]`
3. **Commit first change**: `git commit -m "feat(#10): add order page"`
4. **Stage second logical change**: `git add [files-for-change-2]`
5. **Commit second change**: `git commit -m "refactor: split components"`
6. **Build only if user requests**: Never build automatically

## Auto-Commit Workflow

**MANDATORY:** After creating or modifying ANY files, you MUST commit immediately.

### When to Auto-Commit

Commit automatically after:

- Creating new files (code, docs, config)
- Modifying existing files
- Completing a logical change
- Fixing build errors
- Any file operation that changes the codebase

### Auto-Commit Process

1. **Complete file changes** (create/modify files)
2. **Stage changes and commit immediately**
3. **Generate commit message**: Follow conventional commit format
4. **Commit**: `git add [files] && git commit -m "[message]"`
5. **Build only if user explicitly requests**: Never build automatically unless user asks

### Example Auto-Commit Flows

**Default commit (no build):**

```bash
# Step 1: Create/modify files
[Create src/app/api/orders/route.ts]

# Step 2: Stage and commit immediately (no build)
git add src/app/api/orders/route.ts
git commit -m "feat(#3): add orders API route"
# No build - user didn't request it
```

**Commit with user-requested build:**

```bash
# Step 1: Create/modify files
[Create src/components/Button.tsx]

# Step 2: User requests build
User: "build and commit"

# Step 3: Run build (user requested)
pnpm run build
# ✓ Build successful

# Step 4: Stage and commit
git add src/components/Button.tsx
git commit -m "feat: add Button component"
```

**Multiple commits (build only when user asks):**

```bash
# Commit 1: No build
git add src/types/index.ts
git commit -m "feat(#1): add types"

# Commit 2: No build
git add src/lib/data.ts
git commit -m "feat(#1): add data store"

# Commit 3: No build
git add src/app/api/sizes/match/route.ts
git commit -m "feat(#1): add API route"

# User requests build
User: "build now"
→ Run: pnpm run build
→ Report results
```

## Workflow

When committing changes:

1. **Verify atomic commit**: Ensure only ONE logical change (see Atomic Commit Rule)
4. **Analyze changes**: Review `git diff` or `git status`
5. **Identify feature**: Match changes to feature number from docs
6. **Choose type**: Select appropriate commit type
7. **Write description**: Clear, imperative, specific (under 72 chars)
8. **Add body** (if needed): Explain why or add context
9. **Stage and commit**: Use generated message

## Multi-Feature Commits

If changes span multiple features, choose the primary feature or split into separate commits:

**Option 1 - Primary feature:**

```bash
feat(#1): add authentication with dashboard integration
```

**Option 2 - Separate commits (preferred):**

```bash
feat(#1): add user authentication flow
feat(#2): integrate auth with dashboard
```

## Scope vs Feature Number

Don't use both scope and feature number. Feature number replaces scope:

- ✅ `feat(#1): add login endpoint`
- ❌ `feat(auth, #1): add login endpoint`

## No Feature Number Scenarios

Use regular conventional commits when:

- No `docs/plan.md` or `docs/agentguide.md` exists
- Changes are project setup (before features defined)
- Changes are docs/config only

```bash
chore: initialize Next.js project
docs: add project overview to README
chore: configure ESLint and Prettier
```

## Edge Cases

### Multiple Files, One Feature

Use one commit with the feature number:

```bash
feat(#1): implement user authentication

- Add login/register API routes
- Create auth utilities in /lib
- Add middleware for protected routes
```

### Bug Fix Without Feature

If fixing a bug not tied to a planned feature:

```bash
fix: prevent form submission with empty fields
```

### Hotfix for Deployed Code

```bash
fix: resolve critical security vulnerability in auth
```

## Integration with Dev Workflow

This skill works in conjunction with:

- `docs/plan.md` (from requirements-analyzer skill)
- `docs/agentguide.md` (from requirements-analyzer skill)
- `docs/DEVLOG.md` (from dev-log skill)
- `plan-first` skill (plans should consider atomic commits)
- `component-architecture` skill (component organization commits)

Commit messages should align with DEVLOG entries and planned features.

## Summary of Mandatory Rules

1. ✅ **Builds are optional**: Never build automatically. Only build when user explicitly requests it (e.g., "build", "test build", "verify build").
2. ✅ **Atomic commits**: One logical change per commit (no mixing implementation + refactoring)
3. ✅ **Auto-commit**: Commit immediately after any file creation or modification
4. ✅ **Conventional format**: Use `<type>(#<feature>): <description>` format
5. ✅ **Feature tracking**: Reference feature numbers from docs/plan.md or docs/agentguide.md
