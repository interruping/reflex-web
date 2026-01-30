# AI Builder Documentation

Reflex Build AI 플랫폼의 기능, 통합, 앱 라이프사이클 관련 문서입니다.

```
├── apis.md                              # 외부 REST/GraphQL API와 연동하는 방법
├── app_lifecycle/
│   ├── copy_app.md                      # Reflex Build에서 앱을 복제하는 기능
│   ├── deploy_app.md                    # Reflex Build에서 Reflex Cloud로 앱 배포
│   ├── download_app.md                  # Reflex Build 프로젝트를 로컬로 다운로드
│   ├── fork_app.md                      # 기존 앱을 포크하여 자신만의 버전으로 생성
│   ├── general.md                       # 앱 이름, ID, 삭제 등 일반 설정 관리
│   └── share_app.md                     # 배포 없이 앱을 공유 링크로 공유하는 기능
├── features/
│   ├── automated_testing.md             # AI가 자동으로 앱의 버그와 문제를 테스트
│   ├── connect_to_github.md             # GitHub 연동으로 진행 상황 저장 및 버전 관리
│   ├── customization.md                 # 앱의 색상, 타이포그래피, 테마 스타일 커스터마이징
│   ├── editor_modes.md                  # 에디터 모드와 AI 변경사항 비교를 위한 Diff 모드
│   ├── file_tree.md                     # 프로젝트 파일과 폴더를 관리하는 파일 트리 기능
│   ├── ide.md                           # Monaco Editor 기반 브라우저 내 IDE 기능
│   ├── image_as_prompt.md               # 이미지를 프롬프트로 사용하여 앱 생성
│   ├── installing_external_packages.md  # 외부 Python 패키지 설치 방법
│   ├── integration_shortcut.md          # 데이터베이스, OpenAI 등 외부 서비스 연동 바로가기
│   ├── knowledge.md                     # AI Builder가 참조할 컨텍스트와 규칙 추가
│   ├── restore_checkpoint.md            # 이전 상태로 앱을 롤백하는 체크포인트 복원 기능
│   └── secrets.md                       # API 키, 토큰 등 민감한 정보를 안전하게 저장
├── figma.md                             # Figma 통합 (Coming Soon)
├── files.md                             # AI Builder 지원 파일 형식 및 업로드 방법
├── images.md                            # 이미지 업로드 및 앱 내 이미지 사용 방법
├── integrations/
│   ├── mcp_installation.md              # MCP 서버 설치 및 AI 도구(Claude, Windsurf 등) 연동
│   ├── mcp_overview.md                  # Model Context Protocol(MCP) 통합 개요
│   └── overview.md                      # AI Builder 통합 페이지 렌더링
├── overview/
│   ├── best_practices.md                # AI Builder 효과적 사용을 위한 모범 사례 가이드
│   ├── templates.md                     # Reflex Build의 인증된 템플릿 사용 방법
│   ├── tutorial.md                      # AI Builder로 첫 번째 대시보드 앱 만들기 튜토리얼
│   └── what_is_reflex_build.md          # Reflex Build AI 플랫폼 소개 및 주요 기능
├── python_libraries.md                  # AI Builder에서 Python 라이브러리 직접 사용 방법
├── urls.md                              # URL로 디자인 복사 또는 콘텐츠 스크래핑 방법
└── webhooks.md                          # 외부 서비스로 데이터를 전송하는 웹훅 사용법
```
