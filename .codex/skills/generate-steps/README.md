# Generate Steps Skill

**Author:** bk-git-hub  
**Email:** bkprivate99@gmail.com

## What It Does

`docs/agentguide.md`를 분석하고 기능을 원자적이고 관리 가능한 구현 단계(단계당 최대 3-4개 파일)로 분해하여 `docs/steps.md`를 자동으로 생성합니다.

Analyzes `docs/agentguide.md` and automatically generates `docs/steps.md` by breaking features into atomic, manageable implementation steps (max 3-4 files per step).

## Why It's Useful

- **계획**: 작업 분해에 대한 체계적인 접근 방식을 보여줍니다
- **관리 가능성**: 단계가 작고 완료 가능하도록 보장합니다(각 15-30분)
- **의존성**: 어떤 단계가 다른 단계에 의존하는지 식별합니다
- **진행 상황 추적**: 단계별 구현 추적을 가능하게 합니다

- **Planning**: Shows systematic approach to breaking down work
- **Manageability**: Ensures steps are small and completable (15-30 min each)
- **Dependencies**: Identifies which steps depend on others
- **Progress Tracking**: Enables step-by-step implementation tracking

## Example Output

구조화된 분해는 작은 원자적 단계, 단계 간 명확한 의존성, 각 단계에 대한 파일 할당, 기초부터 완료까지의 논리적 진행을 보여줍니다.

A structured breakdown showing small atomic steps, clear dependencies between steps, file assignments for each step, and logical progression from foundation to completion.

```markdown
## Feature 1: Size Matching

### Step 1.1: Add Type Definitions
**Status:** ✅ Completed
**Files:** `src/types/index.ts`
**Dependencies:** None

### Step 1.2: Add Size Matching Logic
**Status:** ✅ Completed
**Files:** `src/lib/size-matching.ts`
**Dependencies:** Step 1.1

### Step 1.3: Add Size Matching API Route
**Status:** ✅ Completed
**Files:** `src/app/api/sizes/match/route.ts`
**Dependencies:** Step 1.2
```

---

*For detailed implementation instructions, see `SKILL.md`*
