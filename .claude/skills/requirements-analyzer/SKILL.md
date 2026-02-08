---
name: requirements-analyzer
description: Systematic analysis of incomplete requirements for technical assessments and real-world projects. Use when given problem descriptions, feature requests, or project briefs that need clarification. Triggers include "analyze this requirement", "what's missing from this spec", "help me plan this project", "review this problem statement", or any scenario involving requirement analysis and project planning.
---

# Requirements Analyzer

## Overview

Analyze a problem statement and produce a single English development guide optimized for AI agents:

1. `docs/agentguide.md` — Agent-optimized development instructions (English, minimal tokens, aligned with workflow skills)

## Analysis Framework

```
Problem Statement
↓
[1. Functional Requirements] → What must it do?
[2. Edge Cases & Constraints] → What can go wrong?
[3. Technical Decisions] → What technologies/patterns?
[4. Implementation Plan] → Build order & dependencies
[5. Project Structure] → File/folder layout (domain-based)
↓
agentguide.md
```

## Phase 1: Functional Requirements Extraction

For EVERY feature, extract:

1. **Inputs**: Format? Required/optional? Validation rules?
2. **Outputs**: Response format? Success/error states?
3. **Actions**: CRUD? Business logic? Transformations?

```
❌ Vague: "Users should be able to log in"

✅ Specific:
- Endpoint: POST /api/auth/login
- Input: {email: string, password: string}
- Output: {token: string, user: {id, name, email}}
- Actions: Validate → Check hash → Generate JWT → Return
- Edge cases: Invalid format (400), Not found (401), Wrong password (401)
```

## Phase 2: Edge Cases Checklist

Scan for every feature:

**Input Validation:**

- [ ] Empty/null, Invalid types, Max length, Special chars

**Boundary Conditions:**

- [ ] Zero/negative, Empty arrays, Out of range

**State Issues:**

- [ ] Not found (404), Already exists (409), Race conditions

**UX:**

- [ ] Loading states, Error messages, Success feedback

## Phase 3: Technical Decisions

For each decision, document:

- What options exist
- What was chosen and why
- What trade-off was accepted

Default non-functional assumptions for timed tests:

- Response time: < 1 second
- Data volume: < 10,000 records
- No deployment required unless specified
- Security: Input validation + basic handling (not production-grade)

## Phase 4: Implementation Plan

Derive build order from dependencies, not from time allocation.

```
Feature A (no dependencies) → build first
Feature B (depends on A) → build second
Feature C (independent) → can build in parallel with B
Polish (depends on all features) → build last
```

Prioritize:

- **MUST**: System broken without this
- **SHOULD**: Important but not blocking
- **COULD**: Nice to have
- **WON'T**: Explicitly out of scope

Build vertically: Feature 1 end-to-end → Feature 2 → Feature 3.
Never: All APIs → All UI → Connect.

## Phase 5: Project Structure

Define the complete file/folder layout based on analyzed features. **CRITICAL**: Follow domain-based component organization.

```
/app
  /page.tsx
  /api/[resource]/route.ts
/components
  /ui/                    ← generic reusable components only
  /[domain]/              ← domain-specific components (e.g., /orders/, /inventory/)
    [Component].tsx
    [Component]Container.tsx
    use[Component].ts (if needed)
/lib
  /[feature-logic].ts     ← pure functions, no React
/types
  /index.ts
/docs
```

**Component Organization Rules:**
- Domain-specific components → `/components/[domain]/` (e.g., `/components/orders/OrderForm.tsx`)
- Generic reusable components → `/components/ui/` (e.g., `/components/ui/Button.tsx`)
- Never place components in root `/components/` folder
- Group related components by business domain

Every folder and file must be justified by a feature requirement. Do not create speculative folders.

---

## Output: `docs/agentguide.md`

Language: **English**
Audience: AI agent only (human will not read this)
Purpose: Compressed development instructions aligned with workflow skills (plan-first, git-commit-convention, component-architecture)

**IMPORTANT**: 
- Number all features starting from 1. These numbers will be used in git commits (format: `feat(#N): description`)
- Follow workflow skills: build-before-commit, atomic commits, domain-based component organization
- Components must be ≤ 150 lines (split if needed using plan-first workflow)
- Components must be in domain folders (`/components/[domain]/`) or `/ui/` for generic

Writing rules for agentguide.md:

- Use flat lists and short imperative sentences
- Each instruction must be actionable in one step
- Group by build order, not by category
- Include file paths for every task
- Include exact type definitions the agent will need
- Include exact function signatures for core logic
- Specify component domain folder for each component
- Remind about build-before-commit and atomic commits

```markdown
# Agent Development Guide

## Types

[All TypeScript interfaces needed, written out in full]

## Build Order

### Feature 1: [Feature Name]

Create /lib/[feature].ts:
- function [name]([params]): [return type]
- handle: [edge case 1], [edge case 2]
- use Map for O(1) lookup by [key]

Create /app/api/[resource]/route.ts:
- POST handler (Next.js 16: async params if dynamic)
- validate input: [fields]
- call [lib function]
- return: NextResponse.json({ data: [type] }) or { error: string }
- status codes: 200, 400, 404

Create /components/[domain]/[Component]Container.tsx:
- server component (or client if needs state)
- fetch data via [method] (use Promise.all for parallel fetching)
- pass to presentational component
- must be ≤ 150 lines

Create /components/[domain]/[Component].tsx:
- presentational component
- client component if needs [hook/event]
- props: [type]
- renders: [UI description]
- must be ≤ 150 lines

[After each logical change:]
- run: pnpm run build (verify no errors)
- commit: feat(#1): [description] (atomic commit, one logical change)

### Feature 2: [Feature Name]

[Same pattern, use Feature 2 number in commits]

### Feature 3: [Feature Name]

[Continue numbering sequentially]

### Polish

Create /app/changelog/page.tsx:
- reads CHANGELOG.md
- renders styled list

Update README.md:
- setup instructions (pnpm install)
- run commands (pnpm dev, pnpm build)
- project structure
- API endpoints list
```

---

## After Creating File

Tell the user:

```
✅ Requirements analysis complete.

Created:
- docs/agentguide.md (English, for AI agent, aligned with workflow skills)

Requirements found:
- [X] functional requirements (numbered 1-N)
- [Y] edge cases identified
- [Z] assumptions documented

Feature numbers: Use these in git commits with format: type(#N): description
Example: feat(#1): implement user authentication

Workflow integration:
- Build before commit (mandatory)
- Atomic commits (one logical change per commit)
- Domain-based component organization (/components/[domain]/)
- Component line limit: 150 lines (split if needed)

Next: Feed agentguide.md to Cursor Composer to start development.
```

## Pro Tips

### Read Problem 3 Times

First: Gist → Second: Details → Third: What's missing?

### Ask "What Would Break This?"

For each feature, list 3 ways input could break it.

### Document Assumptions

If requirement is unclear: State assumption + rationale explicitly in agentguide.md under "Assumptions" section.

### Prioritize Ruthlessly

Build only MUST + top SHOULDs. Everything else goes in Out of Scope.

### Build Vertically

✅ Feature 1 end-to-end → Feature 2 → Feature 3
❌ All APIs → All UI → Connect
