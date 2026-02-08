# Decision Log Skill

**Author:** bk-git-hub  
**Email:** bkprivate99@gmail.com

## What It Does

`docs/DECISIONS.md`에 모든 중요한 기술 및 아키텍처 결정사항을 문서화합니다. 고려된 대안, 근거 및 결과를 포함합니다.

Documents all significant technical and architectural decisions in `docs/DECISIONS.md`, including alternatives considered, rationale, and consequences.

## Why It's Useful

- **투명성**: 기술 선택의 근거를 보여줍니다
- **평가**: 체계적인 의사결정 과정을 보여줍니다
- **지식 베이스**: 향후 개발자가 결정이 내려진 이유를 이해하는 데 도움이 됩니다
- **트레이드오프**: 제한사항과 트레이드오프를 정직하게 인정합니다

- **Transparency**: Shows the reasoning behind technical choices
- **Evaluation**: Demonstrates systematic decision-making process
- **Knowledge Base**: Helps future developers understand why decisions were made
- **Trade-offs**: Acknowledges limitations and trade-offs honestly

## Example Output

각 결정 항목은 문제, 고려된 옵션(장단점 포함), 선택한 결정, 근거, 결과를 보여줍니다.

Each decision entry shows problem, options considered (with pros/cons), decision chosen, rationale, and consequences.

```markdown
## Decision 1: Use Server Components for Data Fetching

**Date:** 2026-02-07 | **Status:** Accepted | **Context:** [General]

### Problem
Choose between client-side fetching vs Server Components.

### Options Considered
1. **Client-side with useEffect**
   - Pros: Familiar pattern
   - Cons: Slower initial load, more JavaScript

2. **Server Components**
   - Pros: Faster render, less JavaScript
   - Cons: Less familiar, requires RSC understanding

### Decision
Chosen: **Server Components**

### Rationale
Next.js 16 defaults to Server Components. Better performance with less code...

### Consequences
- Faster page loads
- Need to manage 'use client' boundaries carefully
```

---

*For detailed implementation instructions, see `SKILL.md`*
