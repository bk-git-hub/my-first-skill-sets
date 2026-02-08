# Update Review Skill

**Author:** bk-git-hub  
**Email:** bkprivate99@gmail.com

## What It Does

`docs/codex-review.md`에서 코드 리뷰 이슈의 해결 상태를 추적합니다. 리뷰 이슈가 해결됨에 따라 액션 상태(대기 중 → 수정됨/건너뜀/진행 중)를 업데이트합니다.

Tracks the resolution status of code review issues in `docs/codex-review.md`. Updates action states (Pending → Fixed/Skipped/In Progress) as review issues are addressed.

## Why It's Useful

- **책임감**: 어떤 리뷰 이슈가 수정되었는지 vs 건너뛰었는지 보여줍니다
- **진행 상황 추적**: 피드백 해결에 대한 체계적인 접근 방식을 보여줍니다
- **투명성**: 의도적으로 수정하지 않은 것과 그 이유를 명확히 합니다
- **통합**: git 커밋과 함께 작동하여 상태를 자동으로 업데이트합니다

- **Accountability**: Shows which review issues were fixed vs skipped
- **Progress Tracking**: Demonstrates systematic approach to addressing feedback
- **Transparency**: Makes it clear what was intentionally not fixed and why
- **Integration**: Works with git commits to auto-update status

## Example Output

리뷰 추적 테이블은 파일, 이슈 설명, 심각도, 현재 상태(📋 대기 중, 🟡 진행 중, ✅ 수정됨, ⏭️ 건너뜀)를 보여줍니다.

A review tracking table showing file, issue description, severity, and current status (📋 Pending, 🟡 In Progress, ✅ Fixed, ⏭️ Skipped).

```markdown
## *1 — Feature 1: Size Matching API

| File | Issue | Severity | Action |
|------|-------|----------|--------|
| src/lib/size-matching.ts | Missing input validation | HIGH | ✅ Fixed |
| src/app/api/sizes/match/route.ts | Error message not user-friendly | MEDIUM | ⏭️ Skipped |
```

---

*For detailed implementation instructions, see `SKILL.md`*
