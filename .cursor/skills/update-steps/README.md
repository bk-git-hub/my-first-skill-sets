# Update Steps Skill

**Author:** bk-git-hub  
**Email:** bkprivate99@gmail.com

## What It Does

구현 진행 상황을 추적하기 위해 `docs/steps.md`를 유지 관리합니다. 프로젝트 작업이 진행됨에 따라 단계 상태(시작 안 함 → 진행 중 → 완료)를 업데이트합니다.

Maintains `docs/steps.md` to track implementation progress. Updates step status (Not Started → In Progress → Completed) as work progresses through the project.

## Why It's Useful

- **진행 상황 가시성**: 어떤 단계가 완료되었는지 vs 대기 중인지 보여줍니다
- **체계적인 접근**: 단계별로 체계적인 구현을 보여줍니다
- **계획**: 기능이 관리 가능한 작업으로 세분화되었음을 보여줍니다
- **책임감**: 완료된 것 vs 건너뛴 것을 추적합니다

- **Progress Visibility**: Shows exactly which steps are done vs pending
- **Systematic Approach**: Demonstrates methodical, step-by-step implementation
- **Planning**: Shows features were broken down into manageable tasks
- **Accountability**: Tracks what was completed vs skipped

## Example Output

구조화된 구현 단계 분해는 단계 번호, 상태, 관련 파일, 설명, 의존성을 포함합니다.

A structured breakdown of implementation steps with step number, status, files involved, description, and dependencies.

```markdown
### Step 3.1: Add Orders Logic
**Status:** ✅ Completed
**Files:** `src/lib/orders.ts`
**Description:** Implement order management functions.

**Dependencies:**
- Depends on: Step 2.1 (inventory functions)
- Enables: Step 3.2, Step 3.3
```

---

*For detailed implementation instructions, see `SKILL.md`*
