---
name: decision-log
description: Document architectural and technical decisions in docs/DECISIONS.md for evaluation and transparency. Use when making significant technical choices, selecting technologies, choosing implementation approaches, or when trade-offs are involved. Shows judges what decisions were made and why.
---

# Decision Log

Automatically document all significant decisions made during development in `docs/DECISIONS.md`. This provides transparency for evaluators and judges about what choices were made and the reasoning behind them.

## When to Log Decisions

Document decisions when:
- Choosing between multiple technical approaches
- Selecting libraries or frameworks
- Making architectural choices
- Deciding on data structures or algorithms
- Making trade-offs (performance vs simplicity, etc.)
- Choosing not to implement something
- Deviating from common patterns

## Decision Entry Format

Each decision follows this structure:

```markdown
## Decision [Number]: [Short Title]

**Date:** YYYY-MM-DD  
**Time:** [HH:MM]  
**Status:** Accepted | Rejected | Superseded  
**Context:** [Related Feature #N] or [General]

### Problem
Brief description of what needs to be decided.

### Options Considered
1. **Option A**: [Description]
   - Pros: [List advantages]
   - Cons: [List disadvantages]

2. **Option B**: [Description]
   - Pros: [List advantages]
   - Cons: [List disadvantages]

### Decision
Chosen: **Option [X]**

### Rationale
Why this option was selected. Include:
- Key factors that influenced the decision
- What trade-offs were accepted
- Why other options were not chosen

### Consequences
- What this enables
- What this prevents or limits
- Any technical debt incurred

---
```

## File Structure

### Initial Header (create once)

```markdown
# Technical Decisions

This document records all significant technical and architectural decisions made during development, including the reasoning and alternatives considered.

**Purpose:** Provide transparency for evaluators about AI-assisted decision-making and technical choices.

---
```

### Entry Ordering

- **Prepend** new decisions to the top (after header)
- Most recent decisions appear first
- Number sequentially (Decision 1, Decision 2, etc.)

## Decision Categories

Tag decisions by context when relevant:

| Context | When to Use |
|---------|-------------|
| `[Feature #N]` | Decision specific to a numbered feature |
| `[General]` | Project-wide architectural decisions |
| `[Performance]` | Optimization decisions |
| `[Security]` | Security-related choices |
| `[UX]` | User experience decisions |

## Example Entries

### Example 1: Technology Selection

```markdown
## Decision 1: Use Server Components for Data Fetching

**Date:** 2026-02-07  
**Time:** [14:30]  
**Status:** Accepted  
**Context:** [General]

### Problem
Need to decide between client-side data fetching (useEffect + fetch) vs Server Components for displaying user data.

### Options Considered
1. **Client-side with useEffect**
   - Pros: Familiar pattern, works with existing knowledge
   - Cons: Slower initial load, more client-side JavaScript, loading states needed

2. **Server Components**
   - Pros: Faster initial render, less JavaScript, automatic streaming
   - Cons: Less familiar, requires understanding RSC boundaries

### Decision
Chosen: **Server Components**

### Rationale
Next.js 16 defaults to Server Components and this project uses App Router. Server Components provide better performance with less code. Since most data is static or can be fetched on the server, this avoids unnecessary client JavaScript. Client Components are only used when interactivity is needed (forms, buttons).

### Consequences
- Faster page loads and better Core Web Vitals
- Need to carefully manage 'use client' boundaries
- Cannot use hooks like useState directly in data-fetching components
- Reduced bundle size
```

### Example 2: Implementation Approach

```markdown
## Decision 2: Use Map for User Lookup Instead of Array.find()

**Date:** 2026-02-07  
**Time:** [15:45]  
**Status:** Accepted  
**Context:** [Feature #1]

### Problem
Need to look up users by ID frequently in the authentication flow. Initial implementation used Array.find() but this is O(n).

### Options Considered
1. **Array.find()**
   - Pros: Simple, straightforward
   - Cons: O(n) complexity, slow with many users

2. **Map with ID as key**
   - Pros: O(1) lookup, scales better
   - Cons: Requires maintaining separate data structure

### Decision
Chosen: **Map with ID as key**

### Rationale
Expected user count is 1000+ and authentication checks happen on every request. O(1) lookup is essential for performance. The code complexity increase is minimal (just using Map instead of Array).

### Consequences
- Faster authentication checks
- Need to convert between Map and Array when needed
- Slightly more memory usage (negligible)
```

### Example 3: Decided NOT to Implement

```markdown
## Decision 3: Skip Real-time Notifications

**Date:** 2026-02-07  
**Time:** [16:20]  
**Status:** Accepted  
**Context:** [Feature #3]

### Problem
Should the dashboard include real-time WebSocket notifications for data updates?

### Options Considered
1. **WebSocket with Socket.io**
   - Pros: Real-time updates, better UX
   - Cons: Complex infrastructure, deployment complications

2. **Polling with setInterval**
   - Pros: Simpler, works everywhere
   - Cons: Not truly real-time, more server requests

3. **No real-time updates**
   - Pros: Simple, easier to test
   - Cons: User must manually refresh

### Decision
Chosen: **No real-time updates**

### Rationale
Time constraint (4 hours) makes WebSocket implementation risky. The problem statement doesn't explicitly require real-time updates. Polling adds complexity without significant benefit. Users can manually refresh the page, which is acceptable for this use case.

### Consequences
- Simpler codebase
- Easier deployment
- Slightly worse UX (manual refresh needed)
- Can be added later if needed
```

## Automation Workflow

When making any significant decision:

### 1. Identify Decision Point
Recognize when multiple approaches exist or trade-offs are involved

### 2. Generate Entry
Create a new decision entry following the format above

### 3. Get Current Date and Time
- Run `date +"%Y-%m-%d"` to get current date (format: YYYY-MM-DD)
- Run `date +"%H:%M"` to get current time (format: HH:MM in 24-hour format)
- Use these actual values in the decision entry

### 4. Update File
- Read current `docs/DECISIONS.md`
- Prepend new entry after header
- Increment decision number
- Include Date and Time fields with actual values from date command
- Save file

### 5. Date and Time Format
- **Date format:** `YYYY-MM-DD` (e.g., `2026-02-07`) - use `date +"%Y-%m-%d"`
- **Time format:** `[HH:MM]` in 24-hour format (e.g., `[14:30]`, `[22:47]`) - use `date +"%H:%M"`
- **Always use actual time** - run the date command to get current system time
- Wrap time in square brackets: `[HH:MM]`

### 6. Keep It Concise
- 100-300 words per entry
- Focus on key points
- No unnecessary detail
- Clear and scannable

## Integration with Other Documents

Decision log complements:
- `docs/plan.md` - Shows WHAT will be built
- `docs/agentguide.md` - Shows HOW to build it
- `docs/DECISIONS.md` - Shows WHY choices were made
- `docs/DEVLOG.md` - Shows WHEN things were done

## Quality Standards

Good decision entries should:
- Clearly state the problem
- List realistic alternatives (not strawmen)
- Explain the actual reasoning
- Acknowledge trade-offs honestly
- Be useful to evaluators/judges

Avoid:
- Justifying obvious choices
- Fake alternatives that were never considered
- Overly verbose explanations
- Hiding trade-offs or limitations

## Status Field Guide

| Status | Meaning |
|--------|---------|
| `Accepted` | Decision is current and in effect |
| `Rejected` | Decision was considered but not chosen |
| `Superseded` | Decision was replaced by a later decision (reference it) |

## For Judges and Evaluators

This decision log demonstrates:
- Technical reasoning ability
- Awareness of trade-offs
- Systematic decision-making
- Understanding of constraints
- Honest evaluation of options

Each entry shows that AI assistance was guided by clear reasoning rather than arbitrary choices.

## Tips

### Document as You Go
Don't wait until the end to write decision entries. Log them when decisions are made.

### Be Honest
Include real trade-offs and limitations. Judges appreciate transparency.

### Focus on Non-Obvious Decisions
Don't document "used TypeScript" (obvious from requirements). Document "used Map instead of Array" (shows algorithmic thinking).

### Link to Features
Reference feature numbers from `docs/plan.md` when decisions relate to specific features.
