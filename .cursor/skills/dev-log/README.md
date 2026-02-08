# Dev Log Skill

**Author:** bk-git-hub  
**Email:** bkprivate99@gmail.com

## What It Does

모든 코드 변경사항, 기능 구현, 버그 수정을 구조화된 형식으로 자동으로 문서화합니다. 일관된 형식으로 `docs/DEVLOG.md` 파일을 유지 관리합니다.

Automatically maintains a development log (`docs/DEVLOG.md`) that documents all code changes, feature implementations, and bug fixes in a structured, consistent format.

## Why It's Useful

- **투명성**: 정확히 무엇이 언제 구축되었는지 보여줍니다
- **추적 가능성**: 코드 변경사항을 특정 날짜와 결정사항에 연결합니다
- **진행 상황 추적**: 일관된 개발 활동을 보여줍니다
- **문서화**: 프로젝트 진화의 검색 가능한 기록을 생성합니다

- **Transparency**: Shows exactly what was built and when
- **Traceability**: Links code changes to specific dates and decisions
- **Progress Tracking**: Demonstrates consistent development activity
- **Documentation**: Creates a searchable history of project evolution

## Example Output

각 항목은 날짜, 제목, 타입(기능/버그수정/리팩토링), 상태, 영향도, 요약, 변경사항, 상세 설명, 코드 하이라이트, 다음 단계를 포함합니다.

Each entry includes date, title, type (feature/bugfix/refactor), status, impact level, summary, changes, details, code highlights, and next steps.

```markdown
## 2026-02-07 - Implement User Authentication Flow

**Type:** `feature` | **Status:** `completed` | **Impact:** `high`

### Summary
Implemented complete user authentication system with JWT tokens, including login, registration, and protected route middleware.

### Changes
- **`/app/api/auth/login/route.ts`**: Created login endpoint with JWT token generation
- **`/lib/auth.ts`**: Implemented JWT utilities and password hashing functions

### Details
Chose JWT over session-based auth for better scalability...
```

---

*For detailed implementation instructions, see `SKILL.md`*
