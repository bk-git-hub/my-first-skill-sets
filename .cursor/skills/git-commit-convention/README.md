# Git Commit Convention Skill

**Author:** bk-git-hub  
**Email:** bkprivate99@gmail.com

## What It Does

기능 추적이 포함된 컨벤셔널 커밋 메시지를 생성합니다. 계획 문서에서 기능 번호를 자동으로 참조하고, 이슈를 수정할 때 선택적으로 리뷰 번호를 포함합니다.

Generates conventional commit messages with automatic feature tracking. References feature numbers from planning docs and optionally includes review numbers when fixing issues.

## Why It's Useful

- **일관성**: 모든 커밋이 동일한 형식을 따릅니다
- **추적 가능성**: 커밋을 특정 기능 및 리뷰에 연결합니다
- **히스토리**: 명확하고 검색 가능한 git 히스토리를 생성합니다
- **통합**: 다른 스킬과 함께 작동하여 문서를 유지 관리합니다

- **Consistency**: All commits follow the same format
- **Traceability**: Links commits to specific features and reviews
- **History**: Creates a clear, searchable git history
- **Integration**: Works with other skills to maintain documentation

## Commit Format

커밋 메시지는 타입, 기능 번호, 설명, 선택적 리뷰 번호를 포함합니다.

Commit messages include type, feature number, description, and optional review number.

```
<type>(#<feature-number>): <description> *N

[optional body explaining why]
```

**Types:** `feat`, `fix`, `refactor`, `docs`, `style`, `test`, `chore`, `perf`, `ci`, `build`

## Example Output

깔끔하고 일관된 커밋 메시지와 자동 기능 추적을 보여줍니다.

Clean, consistent commit messages with automatic feature tracking.

```
feat(#1): add JWT-based authentication flow
fix(#2): correct date formatting in timezone conversion *1
refactor(#1): extract auth utilities to separate module *2
```

- `#1`, `#2` = Feature numbers from planning docs
- `*1`, `*2` = Review numbers when fixing issues

## Key Rules

1. **원자적 커밋**: 커밋당 하나의 논리적 변경사항
2. **자동 커밋**: 파일 변경 후 즉시 커밋
3. **빌드 선택사항**: 사용자가 명시적으로 요청할 때만 빌드
4. **기능 추적**: 기능 번호를 자동으로 참조

1. **Atomic commits**: One logical change per commit
2. **Auto-commit**: Commits immediately after file changes
3. **Build optional**: Only builds when user explicitly requests
4. **Feature tracking**: Automatically references feature numbers

---

*For detailed implementation instructions, see `SKILL.md`*
