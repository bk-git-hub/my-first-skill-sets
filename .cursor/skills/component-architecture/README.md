# Component Architecture Skill

**Author:** bk-git-hub  
**Email:** bkprivate99@gmail.com

## What It Does

React 컴포넌트 아키텍처 규칙을 강제합니다: 150줄 제한, 도메인 기반 폴더 구성, 컨테이너/프레젠테이션 패턴 분리.

Enforces React component architecture rules: 150-line limit, domain-based folder organization, and container/presentational pattern separation.

## Why It's Useful

- **코드 품질**: 유지 관리하기 어려운 비대한 컴포넌트를 방지합니다
- **구성**: 컴포넌트가 도메인별로 논리적으로 그룹화되도록 보장합니다
- **유지보수성**: 관심사 분리(데이터 vs UI)를 강제합니다
- **확장성**: 프로젝트가 성장함에 따라 코드베이스를 관리 가능하게 유지합니다

- **Code Quality**: Prevents bloated, hard-to-maintain components
- **Organization**: Ensures components are logically grouped by domain
- **Maintainability**: Enforces separation of concerns (data vs UI)
- **Scalability**: Keeps codebase manageable as it grows

## Key Rules

1. **150줄 제한**: 150줄을 초과하는 컴포넌트는 분리해야 합니다
2. **도메인 폴더**: 비즈니스 도메인별로 구성된 컴포넌트 (`/orders/`, `/inventory/` 등)
3. **컨테이너/프레젠테이션**: 복잡한 컴포넌트를 데이터(컨테이너)와 UI(프레젠테이션) 부분으로 분리
4. **커스텀 훅**: 복잡한 로직을 재사용 가능한 훅으로 추출

1. **150-line limit**: Components exceeding 150 lines must be split
2. **Domain folders**: Components organized by business domain (`/orders/`, `/inventory/`, etc.)
3. **Container/Presentational**: Complex components split into data (container) and UI (presentational) parts
4. **Custom hooks**: Complex logic extracted to reusable hooks

## Example Structure

잘 구성된 컴포넌트 구조는 도메인별 컴포넌트와 일반 재사용 가능한 컴포넌트를 명확히 구분합니다.

Well-organized component structure with clear separation between domain-specific and generic reusable components.

```
/components/
  /orders/          ← Domain-specific components
  /inventory/
  /ui/              ← Generic reusable components
```

---

*For detailed implementation instructions, see `SKILL.md`*
