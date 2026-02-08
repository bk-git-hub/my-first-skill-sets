# Plan-First Workflow Skill

**Author:** bk-git-hub  
**Email:** bkprivate99@gmail.com

## What It Does

파일을 생성하거나 수정하기 전에 항상 상세한 구현 계획을 보여주는 필수 워크플로우를 강제합니다. 구현이 진행되기 전에 사용자가 계획을 승인해야 합니다.

Enforces a mandatory workflow where a detailed implementation plan is ALWAYS shown before creating or modifying ANY files. User must approve the plan before implementation proceeds.

## Why It's Useful

- **제어**: AI 생성 코드에 대한 인간의 감독을 보장합니다
- **품질**: 구현 전에 문제를 발견합니다
- **투명성**: 계획 프로세스를 보여줍니다
- **체계적**: 개발에 대한 체계적인 접근 방식을 보여줍니다

- **Control**: Ensures human oversight of AI-generated code
- **Quality**: Catches issues before implementation
- **Transparency**: Shows the planning process
- **Systematic**: Demonstrates methodical approach to development

## Example Workflow

코드가 작성되기 전에 파일 경로, 기술 선택에 대한 근거, 단계 간 의존성, 실행 전 사용자 승인이 포함된 명확한 구현 계획이 표시됩니다.

Before any code is written, a clear implementation plan is shown with file paths, reasoning for technical choices, dependencies between steps, and user approval before execution.

**User:** "Implement user authentication"

**Agent shows plan:**
```markdown
## 🎯 Implementation Plan: Add Authentication

**Step:** 1.1 | **Files:** 3 | **Complexity:** Medium

### Overview
Implement JWT-based authentication with login and registration endpoints.

### Implementation
**File:** `src/lib/auth.ts` - Create auth utilities
**File:** `src/app/api/auth/login/route.ts` - Create login endpoint
**File:** `src/app/api/auth/register/route.ts` - Create register endpoint

**Why:**
Centralize auth logic for reusability. JWT for stateless authentication.

**Dependencies:**
- Enables: Step 1.2 (protected routes)

**Proceed?** (yes/no/modify)
```

**User approves → Implementation proceeds**

---

*For detailed implementation instructions, see `SKILL.md`*
