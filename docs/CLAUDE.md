# Reflex Documentation Guide

This file helps Claude Code navigate the documentation structure.

```
docs
├── advanced_onboarding/         # 코드 구조화, 설정, 아키텍처 동작 원리 ※
├── ai_builder/                  # AI Builder 플랫폼 기능, 통합, 라이프사이클 ※
├── api-reference/               # CLI, 이벤트, Var 시스템 등 API 참조 ※
├── api-routes
│   └── overview.md              # FastAPI/Starlette로 백엔드 API 확장하는 API Transformer
├── assets/                      # 정적 파일 관리 및 업로드/다운로드 ※
├── authentication
│   └── authentication_overview.md   # Reflex 앱 인증 구현 방법(Local Auth, Google Auth 등)
├── client_storage
│   └── overview.md              # 브라우저 로컬 스토리지로 세션 간 상태 유지 방법
├── components/                  # 조건부 렌더링, props, 반복 렌더링 ※
├── custom-components/           # 커스텀 컴포넌트 생성 및 배포 ※
├── database/                    # ORM, 쿼리, 테이블, 관계 정의 ※
├── enterprise/                  # AG Grid, Mantine, React Flow 등 엔터프라이즈 컴포넌트 ※
├── events/                      # 이벤트 핸들러, 체이닝, 백그라운드 이벤트 ※
├── getting_started/             # 설치, 기본 개념, 튜토리얼 ※
├── hosting/                     # Reflex Cloud 배포, 관리, 요금 ※
├── library/                     # UI 컴포넌트 라이브러리 (forms, layout, overlay 등) ※
├── pages/                       # 페이지 생성, 라우팅, 동적 라우트 ※
├── recipes/                     # UI 레시피 예제 (auth, layout, content) ※
├── state
│   └── overview.md              # State 클래스로 인터랙티브 앱 만들기(vars, event handlers)
├── state_structure/             # 상태 관리, 믹스인, 공유 상태 ※
├── styling/                     # CSS, Tailwind, 반응형, 테마 ※
├── ui
│   └── overview.md              # UI 컴포넌트의 기본 개념(children, props)
├── utility_methods/             # 예외 처리, 라이프스팬, 라우터 속성 ※
├── vars/                        # 변수 정의, 계산 변수, Var 연산 ※
└── wrapping-react/              # React 컴포넌트 래핑 방법 ※
```

※ 표시는 해당 폴더에 서브 CLAUDE.md가 있음을 의미합니다.

51 directories, 278 files
