---
name: dev-log
description: Automatically document all development work and code modifications in docs/DEVLOG.md with a format optimized for rendering in Next.js pages. Use this skill after completing any development task, bug fix, feature implementation, or code refactoring.
license: MIT
---

This skill automatically updates `docs/DEVLOG.md` with structured development log entries that are easy to parse and render in Next.js page components. Each entry includes metadata, categorization, and consistent formatting for optimal display.

## When to Use This Skill

Use this skill automatically after:
- Implementing new features or functionality
- Fixing bugs or errors
- Refactoring code
- Making configuration changes
- Updating dependencies
- Resolving build/compilation issues
- Any significant code modifications

## Documentation Structure

Each entry in `docs/DEVLOG.md` follows this structure for easy page rendering:

```markdown
## [Date] - [Title]

**Type:** `feature` | `bugfix` | `refactor` | `config` | `dependency` | `build`  
**Status:** `completed` | `in-progress` | `blocked`  
**Impact:** `high` | `medium` | `low`

### Summary
Brief 1-2 sentence overview of what was accomplished.

### Changes
- **File 1**: Description of changes
- **File 2**: Description of changes

### Details
Detailed explanation of implementation, decisions made, and reasoning.

### Code Highlights
```language
// Key code snippets with comments
```

### Next Steps
- [ ] Follow-up task 1
- [ ] Follow-up task 2

---
```

This format provides:
- **Metadata**: Type, status, and impact for filtering and display
- **Scannable sections**: Easy to navigate and render as components
- **Checkbox syntax**: For tracking follow-up tasks
- **Consistent formatting**: Works well with markdown parsers for Next.js

## Implementation Guidelines

When updating `docs/DEVLOG.md`:

### 1. Entry Metadata
Always include these fields at the top of each entry:
- **Type**: Categorize as feature, bugfix, refactor, config, dependency, or build
- **Status**: Mark as completed, in-progress, or blocked
- **Impact**: Rate as high, medium, or low based on scope

### 2. Date and Time Format
Use ISO date format with time: `YYYY-MM-DD [HH:MM]` (e.g., `2026-02-07 [15:30]`)

**CRITICAL:** Always get actual current date and time by running date commands:
- Run `date +"%Y-%m-%d"` to get current date (format: YYYY-MM-DD)
- Run `date +"%H:%M"` to get current time (format: HH:MM in 24-hour format)
- Use these actual values in the dev log entry
- Wrap time in square brackets: `[HH:MM]`
- **Never guess or approximate timestamps** - always use actual system time

### 3. Descriptive Titles
- Keep titles under 60 characters
- Use action verbs (Implement, Fix, Refactor, Add, Update)
- Be specific: "Add user authentication flow" not "Update code"

### 4. Summary Section
- Write 1-2 sentences maximum
- Focus on the "what" and "why"
- No technical jargon unless necessary

### 5. Changes Section
- Use bullet points with **bold file paths** or component names
- Keep descriptions concise
- Group related changes together

### 6. Details Section
- Explain technical decisions
- Mention alternatives considered
- Note any trade-offs made
- Include context for future developers

### 7. Code Highlights
- Only include key/significant code snippets
- Use proper language tags for syntax highlighting
- Add comments to explain non-obvious code
- Keep snippets under 20 lines

### 8. Next Steps
- Use checkbox syntax: `- [ ]` for tasks
- Be specific and actionable
- Include estimated complexity if known

## File Location and Organization

### Primary Location
All development log entries are appended to:
```
docs/DEVLOG.md
```

### File Structure
The DEVLOG.md file should have:

1. **Header** (at the top, only created once):
```markdown
# Development Log

This document tracks all development work, changes, and decisions made during the project lifecycle.

**Legend:**
- 🎯 Feature | 🐛 Bugfix | ♻️ Refactor | ⚙️ Config | 📦 Dependency | 🔨 Build

---
```

2. **Entries** (newest first):
Each new entry is added below the header, with the most recent at the top

3. **Separator**:
Use `---` between entries for clear visual separation

### Entry Ordering
- **Prepend** new entries to the top (after the header)
- Keep most recent work visible first
- Maintain chronological order (newest → oldest)

## Example Entry

```markdown
## 2026-02-07 - Implement User Authentication Flow

**Type:** `feature`  
**Status:** `completed`  
**Impact:** `high`

### Summary
Implemented complete user authentication system with JWT tokens, including login, registration, and protected route middleware.

### Changes
- **`/app/api/auth/login/route.ts`**: Created login endpoint with JWT token generation
- **`/app/api/auth/register/route.ts`**: Added user registration with password hashing
- **`/lib/auth.ts`**: Implemented JWT utilities and password hashing functions
- **`/middleware.ts`**: Added authentication middleware for protected routes
- **`package.json`**: Added bcryptjs and jsonwebtoken dependencies

### Details
Chose JWT over session-based auth for better scalability and Next.js App Router compatibility. Tokens are stored in httpOnly cookies for security. Password hashing uses bcrypt with 10 salt rounds. Middleware checks token validity on all `/dashboard/*` routes.

Considered NextAuth.js but decided on custom implementation for learning purposes and to avoid external dependencies in this phase.

### Code Highlights

```typescript
// /lib/auth.ts
import bcrypt from 'bcryptjs'
import jwt from 'jsonwebtoken'

export async function hashPassword(password: string): Promise<string> {
  return bcrypt.hash(password, 10)
}

export function generateToken(userId: string): string {
  return jwt.sign({ userId }, process.env.JWT_SECRET!, { expiresIn: '7d' })
}
```

### Next Steps
- [ ] Add password reset functionality
- [ ] Implement email verification
- [ ] Add rate limiting to auth endpoints
- [ ] Write unit tests for auth utilities

---
```

## Automation Instructions

After completing ANY development work:

### 1. Gather Information
- Review all files modified during the session
- Identify the main objective accomplished
- Categorize the work (feature, bugfix, refactor, etc.)
- Assess the impact level (high, medium, low)

### 2. Get Current Date and Time (MANDATORY)
**CRITICAL:** Before creating the entry, get actual current date and time:
- Run `date +"%Y-%m-%d"` to get current date (format: YYYY-MM-DD)
- Run `date +"%H:%M"` to get current time (format: HH:MM in 24-hour format)
- Use these actual values in the dev log entry
- Wrap time in square brackets: `[HH:MM]`
- **Never guess or approximate timestamps** - always use actual system time

### 3. Create Entry
- Generate a new entry following the structure above
- **Important**: Prepend the entry to the top of `docs/DEVLOG.md` (after the header)
- Use actual date/time from step 2
- Include all required metadata fields

### 4. Update File
- If `docs/DEVLOG.md` doesn't exist, create it with the header first
- If it exists, read the current content
- Insert the new entry after the header and legend with actual date/time
- Keep existing entries below (maintain chronological order)

### 5. Be Comprehensive Yet Concise
- Include all relevant details
- Focus on decisions and reasoning
- Keep sections scannable
- Use clear, active language
- Aim for 200-500 words per entry (excluding code snippets)

### 6. Verify Entry Quality
- All metadata fields are present
- Summary is clear and brief
- Changes list all modified files
- Code highlights are relevant and commented
- Next steps are actionable

## Content Guidelines

### DO:
- ✅ Use consistent date format (YYYY-MM-DD)
- ✅ Always run date commands to get actual timestamps
- ✅ Use actual system time, never guess or approximate
- ✅ Keep titles action-oriented and specific
- ✅ Include all required metadata
- ✅ Use emojis in the legend only (not in entries)
- ✅ Make summaries scannable (1-2 sentences)
- ✅ List all significant file changes
- ✅ Explain non-obvious technical decisions
- ✅ Use checkbox syntax for next steps
- ✅ Add horizontal rules (---) between entries

### DON'T:
- ❌ Use vague titles like "Update code" or "Fix issues"
- ❌ Skip metadata fields
- ❌ Include excessive technical jargon
- ❌ Add entries to the bottom (always prepend to top)
- ❌ Include entire file contents
- ❌ Write paragraphs longer than 5 sentences
- ❌ Forget to separate entries with ---

## Next.js Page Integration

The DEVLOG.md format is optimized for parsing and rendering in Next.js pages. Here's how to structure your page component:

### Reading and Parsing Strategy

```typescript
// /lib/devlog.ts
interface DevLogEntry {
  id: string
  date: string
  title: string
  type: 'feature' | 'bugfix' | 'refactor' | 'config' | 'dependency' | 'build'
  status: 'completed' | 'in-progress' | 'blocked'
  impact: 'high' | 'medium' | 'low'
  summary: string
  changes: string[]
  details: string
  codeHighlights?: string
  nextSteps: string[]
}

export function parseDevLog(markdown: string): DevLogEntry[] {
  // Split by horizontal rules to separate entries
  const entries = markdown.split('---').slice(1) // Skip header
  
  return entries.map((entry, index) => {
    // Parse each section using regex or markdown parser
    // Extract metadata, summary, changes, etc.
    return parsedEntry
  })
}
```

### Example Page Component

```typescript
// /app/devlog/page.tsx
import fs from 'fs/promises'
import path from 'path'
import { parseDevLog } from '@/lib/devlog'
import { DevLogEntry } from '@/components/features/DevLog'

export default async function DevLogPage() {
  const filePath = path.join(process.cwd(), 'docs', 'DEVLOG.md')
  const content = await fs.readFile(filePath, 'utf-8')
  const entries = parseDevLog(content)
  
  return (
    <div className="container mx-auto py-8">
      <h1 className="text-4xl font-bold mb-8">Development Log</h1>
      {entries.map((entry) => (
        <DevLogEntry key={entry.id} entry={entry} />
      ))}
    </div>
  )
}
```

### Component Structure Suggestion

```typescript
// /components/features/DevLog/DevLogEntry.tsx
export function DevLogEntry({ entry }: { entry: DevLogEntry }) {
  return (
    <article className="mb-12 border-l-4 border-blue-500 pl-6">
      <header>
        <time className="text-sm text-gray-500">{entry.date}</time>
        <h2 className="text-2xl font-bold mt-1">{entry.title}</h2>
        <div className="flex gap-2 mt-2">
          <Badge variant={getBadgeVariant(entry.type)}>{entry.type}</Badge>
          <Badge variant={getStatusVariant(entry.status)}>{entry.status}</Badge>
          <Badge variant={getImpactVariant(entry.impact)}>{entry.impact}</Badge>
        </div>
      </header>
      
      <p className="mt-4 text-gray-700">{entry.summary}</p>
      
      <section className="mt-4">
        <h3 className="font-semibold">Changes</h3>
        <ul className="list-disc list-inside">
          {entry.changes.map((change, i) => (
            <li key={i}>{change}</li>
          ))}
        </ul>
      </section>
      
      {/* Render other sections... */}
    </article>
  )
}
```

### Filtering and Search Features

The consistent metadata format enables:
- Filter by type: `entries.filter(e => e.type === 'feature')`
- Filter by status: `entries.filter(e => e.status === 'completed')`
- Filter by impact: `entries.filter(e => e.impact === 'high')`
- Search by date: `entries.filter(e => e.date >= '2026-01-01')`
- Full-text search: Search within summary, details, and changes

## Type Reference

Use these standard types for consistent categorization:

| Type | Icon | Use For |
|------|------|---------|
| `feature` | 🎯 | New functionality, capabilities, or user-facing additions |
| `bugfix` | 🐛 | Error corrections, issue resolutions, bug fixes |
| `refactor` | ♻️ | Code restructuring, optimization, cleanup (no behavior change) |
| `config` | ⚙️ | Configuration changes, environment updates, settings |
| `dependency` | 📦 | Package updates, library additions/removals |
| `build` | 🔨 | Build process, compilation, deployment changes |

## Status Reference

| Status | Meaning |
|--------|---------|
| `completed` | Work is finished and verified |
| `in-progress` | Work is ongoing (use for partial updates) |
| `blocked` | Work is paused due to dependencies or issues |

## Impact Reference

| Impact | Criteria |
|--------|----------|
| `high` | Affects core functionality, multiple features, or architecture |
| `medium` | Affects specific features or modules |
| `low` | Minor changes, small fixes, or isolated updates |

## Integration with Workflow

This skill should be triggered automatically at the end of development sessions. The DEVLOG serves as:
- **Development journal**: Track progress and decisions over time
- **Knowledge base**: Reference for understanding why changes were made
- **Onboarding material**: Help new developers understand project evolution
- **Debugging aid**: Trace when and why specific changes were introduced
- **Project transparency**: Show stakeholders what's being built

### When to Create Entries

**Always create an entry after:**
- Completing a feature (even if small)
- Fixing a bug or resolving an error
- Refactoring code structure
- Updating dependencies or configuration
- Making build or deployment changes
- Implementing any user story or ticket

**Don't create entries for:**
- Trivial typo fixes (unless in critical documentation)
- Whitespace-only changes
- Temporary debugging code that was removed
- Failed experiments that were reverted

Remember: The DEVLOG is a living document that grows with your project. Keep entries concise, scannable, and useful for both current and future developers.